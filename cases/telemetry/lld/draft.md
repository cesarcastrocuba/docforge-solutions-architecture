# Low-Level Design: Alerting Processor

*Detailed design of the alerting consumer of the streaming telemetry platform*

2026-12-10
<a id="sec-introduction"></a>

# Introduction

The alerting processor turns the measurement stream into device state and alerts. This document records how it is built and how it behaves under replay, poison messages and hot partitions.

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

This document designs the alerting processor: the consumer that reads device measurements from the measurement stream, keeps each device's state and raises alerts in near real time. It is written for the engineers who build and run it.

<a id="sec-scope"></a>

## Scope

In scope are the processor's components, its use of the stream, its state, replay and error handling. Ingestion, the history loader and the stores' own design are out of scope; the data architecture describes them. So is a device that falls silent: this processor acts on measurements and cannot see one that never came. The device registry records each device's last contact, and the Fleet domain raises that alert.

<a id="sec-references"></a>

## References

The technology evaluation that chose partitioned event streams, the data architecture, and the handbook passages cited below.

<a id="sec-stakeholders"></a>

# Design Stakeholders and Concerns

| Stakeholder | Concern |
| :--- | :--- |
| Operators | Alerts arrive within the lag objective and are not duplicated |
| Alerting team | The processor can be replayed to rebuild state after a defect |
| Streaming platform team | The processor keeps up with its partitions and does not stall them |
| Security engineering | No customer identity reaches the processor |

<a id="sec-context"></a>

# Context

Millions of devices emit measurements, and operators need near-real-time alerting [1]. Measurements arrive on the measurement stream, partitioned by device identifier, so one device's measurements are in order within its partition [2]. A gateway sends for many sensors under one device identifier. From January 2027 its measurements are partitioned by gateway and sensor instead ([Changing a gateway's key](#sec-gateway_key)). The processor runs as one consumer group: each partition is read by exactly one instance at a time.

<a id="sec-composition"></a>

# Composition

[Figure 1](#fig-lld-composition) shows the processor's components. The partition consumer reads measurements, checks their schema version and commits offsets; the sequence check drops stale and duplicated measurements; the rule evaluator applies the alert rules to the device's state; the poison handler sends what cannot be processed to the dead-letter stream; the notifier sends the notifications that the evaluator's write has left in the hot store.

<a id="fig-lld-composition"></a>

![Inside the alerting processor, the partition consumer reads measurements from the measurement stream and passes them to the sequence check, which passes current measurements to the rule evaluator; the evaluator reads alert rules, reads and writes device state and alerts in the hot store; the notifier reads pending notifications from the hot store and sends them to the notification service; the partition consumer sends measurements it cannot process to the poison handler, which writes them to the dead-letter stream.](draft_files/diagram-1.svg)

Figure 1. Component diagram: Alerting processor

<a id="sec-logical_structure"></a>

# Logical Structure

The processor is one deployable built from five modules. Only the partition consumer knows about the stream; the sequence check and the rule evaluator are pure functions of the measurement and the stored state, which is what makes replay deterministic.

| Decision | Rejected | Why |
| :--- | :--- | :--- |
| State in the hot store, read for each measurement | State inside the instance, with a change log | An instance can stop or lose its partitions with nothing to rebuild; the price is a write per measurement, and the hot store limits live scaling |
| Notification as part of the state row | A call to the notification service after the write | The call could be lost between the two; the sequence check would then hide the loss |
| One state row per sensor | One row per gateway | Sensors of one gateway will be read on several partitions at once, and one row would have several writers |
| Rebuild into a new projection | Reset of the live state | The old state stays readable, and the two can be compared |

<a id="sec-interfaces"></a>

# Interfaces

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Measurement stream | In | Measurement schema, registered with backward compatibility; key is the device identifier; for a gateway, gateway and sensor from January 2027 |
| Alert rules | In | Versioned rule set, reloaded when a new version is published |
| Hot store | Out | One row per device, and behind a gateway one per sensor, with its state, open alerts and pending notifications; alert history rows per device, sensor and time |
| Notification service | Out | Alert identifier and transition as idempotency key; a repeated key is dropped |
| Dead-letter stream | Out | The original measurement, the partition and offset, and the failure reason |

<a id="sec-information"></a>

# Information

State is kept per **series**: a device that measures for itself is one series, and each sensor behind a gateway is one. The row key is the device identifier plus the sensor identifier, which is empty for a single device. A row holds the last sequence number applied to that series, the values the rules need, and the open alerts. A gateway numbers all its measurements in one sequence. The part that belongs to one sensor still increases, so the check works per sensor. The longest rule looks back 60 minutes [3], so a replay starts an hour before the time it has to rebuild. Every measurement carries its device identifier, its schema version and a device sequence number; the processor compares sequence numbers to reject stale updates [2].

<a id="sec-interaction"></a>

# Interaction

[Figure 2](#fig-lld-interaction) shows a replay. The operator creates an empty projection and starts a replay consumer group at a point in time. The group reads the measurements again and rebuilds state and alerts in the new projection, while the live group keeps writing the current one (see [Replay procedure](#sec-replay_procedure)). Replay rebuilds projections only if handlers are deterministic and side effects are protected [2], so notifications are not sent again during a replay.

<a id="fig-lld-interaction"></a>

![The operator creates an empty projection and starts a replay group at a time; the replay group reads measurements from the stream and writes state and alerts to the new projection without notifying, until it reaches the live group's offsets; the operator then compares the new projection with the live one and switches the live group to it.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: Rebuild into a new projection

<a id="sec-state_dynamics"></a>

# State Dynamics

A device's alert moves from **clear** to **raised** when a rule fires, to **acknowledged** when an operator takes it, and back to **clear** when the rule stops firing. During a replay the same transitions run, but raising an alert does not notify anyone.

<a id="sec-algorithms"></a>

# Algorithms

For each measurement: if its schema version is unknown, send it to the dead-letter stream; if its sequence number is not greater than the stored one, drop it; otherwise apply each rule to the new values and the stored state, and write the new state, any alert changes and any notification they need in one write. The offset is committed after the batch. Because the write and the offset commit are separate, a crash between them replays the measurement, and the sequence check makes that harmless.

```text
on batch(measurements from one partition):
  for m in measurements, in offset order:
    if not schema_registry.accepts(m.schema_version):
      dead_letter(m, "unknown schema"); continue
    series = (m.device_id, m.sensor_id)         # sensor_id empty for a single device
    state = hot_store.read(projection, series)
    if state exists and m.sequence <= state.last_sequence:
      continue                                  # duplicate or stale
    new_state, alert_changes = rules.evaluate(m, state)   # pure function
    pending = notifications(alert_changes) if mode == live else none
    hot_store.write_row(projection, series,
                        new_state, alert_changes, pending)
  commit(last offset of batch)

notifier, live projection only:
  for n in pending notifications:
    send(n, idempotency_key = n.alert_id + n.transition)
    mark n as sent
```

Writes for one series are a single-row write in the hot store, so its state, open alerts and pending notifications change together. The notification has to be in that row. If the processor called the notification service after the write and stopped in between, the sequence check would drop the measurement on the next read and the notification would never be sent. The batch commits its offset only after every write succeeded.

<a id="sec-replay_procedure"></a>

## Replay procedure

The sequence check that makes redelivery harmless would also make a plain replay do nothing, because every replayed measurement is older than the stored state. A rebuild therefore writes to a new projection:

1. Create an empty projection version in the hot store, for example `state_v42`.
2. Start a replay consumer group in replay mode, notifications off, reading the partitions from one hour before the chosen time into `state_v42`. In this mode an instance keeps state in memory and writes each series' row once per minute of measurement time.
3. When the replay group reaches the live group's offsets, compare the two projections for a sample of devices; differences are the defect's effect, and are reviewed.
4. Copy the operators' acknowledgments of open alerts, which are not in the stream, from the old projection.
5. Stop the live group, let the replay group reach its last offsets, and restart the live group on `state_v42` from there. The pause is seconds long. Delete the old version after a week.

A gateway's change of key needs one more rule. A replay that starts before the change reads all partitions up to the switch records of [Changing a gateway's key](#sec-gateway_key) first, and goes on only when every partition has reached that point. Otherwise it could apply a sensor's new measurements before the older ones on the old partition.

One instance replays about 8,000 measurements a second. A day of one partition is 67.5 million measurements and takes about 2 hours 20 minutes, as the proof of concept measured [3]. With one instance per partition, a rebuild of the whole platform takes the same time for each day of history: about 16.5 hours for the stream's 7 days.

<a id="sec-gateway_key"></a>

## Changing a gateway's key

Keying by gateway and sensor spreads one gateway over many partitions (postmortem action AI-03). It also means that several instances work for the same gateway at the same moment. Two things can go wrong. If they shared one row, the fastest partition would raise the last sequence number, and the check would drop valid measurements from the slower ones. And a sensor's first measurement on its new partition could be read before its last ones on the old partition. The change therefore has two steps, a week apart.

**Step 1, state per sensor.** The key of the stream stays as it is, so one instance still reads the whole gateway and is the only writer. When it next reads a measurement of that gateway, it splits the gateway's row: one row for each sensor, with that sensor's values, open alerts and pending notifications. Every new row takes the gateway's last sequence number, because all measurements up to that number have been applied. The old row is marked as split in the last write, so a crash in the middle repeats the split with the same result.

**Step 2, the new key, one gateway at a time.** [Figure 3](#fig-gateway-key) shows it. Ingestion holds the gateway, which keeps measuring into its buffer. A switch record, the last entry under the old key, tells the processor that nothing older is left. Only then does ingestion accept the gateway again, under the new key.

<a id="fig-gateway-key"></a>

![Ingestion tells the gateway to retry later and appends a switch record to the old partition; the processor reads the old partition up to the switch record and reports the gateway as drained; ingestion accepts the gateway again and appends its buffered measurements under the new key, gateway and sensor.](draft_files/diagram-3.svg)

Figure 3. Sequence diagram: A gateway moves to its new key

The hold lasts as long as the old partition's lag, about 30 seconds in normal running. If the processor has not answered after two minutes, ingestion releases the gateway under the old key and the operator tries again later. Alerts of that gateway are late by the length of the hold, so its customer is told, and the large gateways move outside the customer's busy hours. The ingestion instances confirm the hold before the switch record is written, so none of them can append an older measurement after it.

<a id="sec-resources"></a>

# Resources

[Figure 4](#fig-lld-deployment) shows the processor on Google Cloud in europe-west1 (Belgium), as an illustration. Devices reach ingestion through the load balancer; the stream runs on a managed Kafka service, so the team does not operate brokers; ingestion and both processors run on GKE; the hot store is Bigtable, the analytical store BigQuery and the raw archive Cloud Storage, which the history loader both writes and reads back for backfill. Cloud Monitoring collects consumer lag per partition.

<a id="fig-lld-deployment"></a>

![Devices reach ingestion on GKE through Cloud Load Balancing; ingestion appends to the measurement stream on a managed Kafka service; the alerting processor on GKE reads it and writes Bigtable; the history loader on GKE reads it, writes BigQuery and exchanges files with Cloud Storage for archive and backfill; Cloud Monitoring collects consumer lag.](draft_files/diagram-4.svg)

Figure 4. Deployment on Google Cloud (illustration)

The partition count sets the parallelism ceiling [2]: with 256 partitions (illustrative), at most 256 instances read at once, and adding instances beyond that adds nothing. In live mode the hot store sets a lower ceiling: at one write per measurement, its 600,000 writes a second are used up by about 75 instances at full speed. At about 200,000 measurements per second (illustrative), each partition carries under 1,000 per second when keys spread evenly.

| Resource | Sizing | Basis |
| :--- | :--- | :--- |
| Instances | 32 in normal running, each reading 8 partitions; up to 75 to drain a backlog; 256 for a replay | One instance handles about 8,000 measurements a second in the load test |
| Hot store | 600,000 single-row writes a second, three times normal | One write per measurement when live; about 340,000 a second for a full replay with one write per device and minute, beside the live 200,000 |
| Memory per instance | Rule set and a small cache of recent device state | State is read from the hot store, not held between batches |

The sizing figures are illustrative [3]. Keys do not always spread evenly: in the hot-partition incident one gateway key carried 1,200 sensors and a day of resent data. Three changes follow from its postmortem. Ingestion limits each identifier to 200 measurements a second. Above that it answers "retry later"; the gateway keeps the measurements in its buffer, which holds 24 hours, so a limited gateway is late and loses nothing. Instances are added on the lag of the worst partition, not on the average. From January 2027, gateway measurements are keyed by gateway and sensor, so one gateway spreads across partitions while each sensor stays in order ([Changing a gateway's key](#sec-gateway_key)).

The limit has a price. The largest gateways send 120 measurements a second, which leaves 80 to catch up with: after an hour offline, such a gateway needs an hour and a half. Its own alerts are late for that time, and nobody else's are. Once a gateway is spread over partitions, its limit can be raised, and the hot-partition test (AI-04) decides by how much.

<a id="sec-error_handling"></a>

# Error Handling

- **Poison message:** a measurement that fails to parse or to evaluate goes to the dead-letter stream with its partition, offset and reason, and the partition moves on. Poison messages are part of the verification [1].
- **Hot store unavailable:** the consumer stops committing offsets and retries with backoff; the backlog waits in the stream, within retention.
- **Lag over the objective:** an alert fires on consumer lag per partition, so a hot partition shows up before operators notice late alerts.
- **Rule set fails to load:** the processor keeps the last good rule set and alerts the alerting team; a rule set is never half-applied.
- **Instance crash or rebalance:** its partitions move to other instances, which resume from the last committed offset; the sequence check absorbs the measurements read twice.
- **Notification service down:** pending notifications wait in the hot store and are sent when the service returns; the customer applications show the alerts in the meantime.

| Failure | Detected by | Effect on alerts | Recovery |
| :--- | :--- | :--- | :--- |
| Poison message | Dead-letter rate | None for other devices | Fix schema or producer; replay dead letters if needed |
| Hot store down | Write errors | Delayed, not lost | Automatic once the store returns |
| Hot partition | Per-partition lag | Late for one partition | More instances, so each reads fewer partitions; rate limit per identifier; re-keying |
| Crash between write and notification | Age of pending notifications | Seconds of delay | The notifier sends it; a repeated key is dropped |
| Instance crash | Rebalance event | Seconds of delay on its partitions | Automatic |
| A gateway's change of key does not finish | No answer after two minutes | That gateway's alerts are late by the hold | Ingestion releases it under the old key; try again |

<a id="sec-configuration"></a>

# Configuration

| Setting | Value | Note |
| :--- | :--- | :--- |
| Consumer group | One for the processor | Each partition read by one instance |
| Partitions read | 256 (illustrative) | Fixed by the stream; the ceiling on instances |
| Lag alert | Above 30 s end to end, the objective for 99% of measurements (illustrative) | Per partition |
| Notifications during replay | Off | Side effects protected |
| Batch size | Up to 500 measurements or 100 ms | Bounds the work repeated after a crash |
| Hot store retry | Exponential backoff from 100 ms to 30 s | Offsets are not committed while retrying |
| Instances | 32 normal, up to 75 live, 256 in a replay | Scaled on the lag of the worst partition |
| Rate limit per identifier | 200 measurements a second | At ingestion; the largest gateways send 120 |
| Longest hold for a change of key | Two minutes | At ingestion, per gateway |
| Projection version | Named in configuration | Switched after a verified rebuild |

<a id="sec-test_approach"></a>

# Test Approach

The tests follow the handbook's verification list: load-test hot partitions, backpressure, reprocessing, poison messages, schema compatibility and end-to-end lag SLOs [1]. The replay test rebuilds a projection to the same state [2]. The traceability table names each test.

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 7.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| R-01 | Measurements of one device, and behind a gateway of one sensor, are processed in the order they were produced. | Partition consumer; device state store | IT-ORDER-01: interleaved measurements from two devices, each device's alerts in its own order |
| R-02 | A replay rebuilds the alert state to the same result as the original run. | Rule evaluator; sequence check | IT-REPLAY-01: replay one day of a partition, compare state with the original |
| R-03 | A stale or duplicated measurement does not change device state. | Sequence check | UT-SEQ-01: older sequence number ignored |
| R-04 | A measurement that cannot be processed does not stop its partition. | Poison handler; dead-letter stream | IT-POISON-01: malformed measurement goes to dead letter, partition keeps moving |
| R-05 | End-to-end alert lag stays within its service level objective under hot partitions. | Partition consumer; lag monitor | LT-HOT-01: one gateway key at 4000 measurements a second on one partition, lag measured per partition |
| R-06 | A schema change that is not backward compatible is refused before it reaches the processor. | Schema check | CT-SCHEMA-01: incompatible schema registration rejected |
| R-07 | A replay sends no notification. | Notification switch; replay mode | IT-REPLAY-02: replay a day with raised alerts, count notifications sent: zero |
| R-08 | A raised alert is notified even if the processor stops at any point, and the customer gets it once. | Pending notification in the device row; notifier; idempotency key | IT-NOTIFY-01: stop the processor after the write and before the send, count notifications received: one |
| R-09 | When a gateway changes its partition key, no measurement is lost, dropped as stale or applied out of order. | State row per sensor; switch record; hold at ingestion | IT-KEY-01: move a gateway of 1,200 sensors under load, with one new partition slowed down; compare state and alerts with a run that did not move |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch10-integration-architecture.qmd
3. DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.
