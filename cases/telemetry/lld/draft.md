# Low-Level Design: Alerting Processor

*Detailed design of the alerting consumer of the streaming telemetry platform*

2026-12-03
<a id="sec-introduction"></a>

# Introduction

The alerting processor turns the measurement stream into device state and alerts. This document records how it is built and how it behaves under replay, poison messages and hot partitions.

This document follows IEEE Std 1016-2009. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-purpose"></a>

## Purpose

This document designs the alerting processor: the consumer that reads device measurements from the measurement stream, keeps each device's state and raises alerts in near real time. It is written for the engineers who build and run it.

<a id="sec-scope"></a>

## Scope

In scope are the processor's components, its use of the stream, its state, replay and error handling. Ingestion, the history loader and the stores' own design are out of scope; the data architecture describes them.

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

Millions of devices emit measurements, and operators need near-real-time alerting [1]. Measurements arrive on the measurement stream, partitioned by device identifier, so one device's measurements are in order within its partition [2]. The processor runs as one consumer group: each partition is read by exactly one instance at a time.

<a id="sec-composition"></a>

# Composition

[Figure 1](#fig-lld-composition) shows the processor's components. The partition consumer reads measurements and commits offsets; the sequence check drops stale and duplicated measurements; the rule evaluator applies the alert rules to the device's state; the poison handler sends what cannot be processed to the dead-letter stream.

<a id="fig-lld-composition"></a>

![Inside the alerting processor, the partition consumer reads measurements from the measurement stream and passes them to the sequence check, which passes current measurements to the rule evaluator; the evaluator reads alert rules, reads and writes device state and alerts in the hot store; the partition consumer sends measurements it cannot process to the poison handler, which writes them to the dead-letter stream.](draft_files/diagram-1.svg)

Figure 1. Component diagram: Alerting processor

<a id="sec-logical_structure"></a>

# Logical Structure

The processor is one deployable built from four modules. Only the partition consumer knows about the stream; the sequence check and the rule evaluator are pure functions of the measurement and the device state, which is what makes replay deterministic.

<a id="sec-interfaces"></a>

# Interfaces

| Interface | Direction | Contract |
| :--- | :--- | :--- |
| Measurement stream | In | Measurement schema, registered with backward compatibility; key is the device identifier |
| Alert rules | In | Versioned rule set, reloaded when a new version is published |
| Hot store | Out | Device state row per device; alert rows per device and time |
| Dead-letter stream | Out | The original measurement, the partition and offset, and the failure reason |

<a id="sec-information"></a>

# Information

The device state holds the last sequence number applied, the values the rules need, and the open alerts. Every measurement carries its device identifier, its schema version and a device sequence number; the processor compares sequence numbers to reject stale updates [2].

<a id="sec-interaction"></a>

# Interaction

[Figure 2](#fig-lld-interaction) shows a replay. The operator starts a replay consumer group at a point in time, writing to a new projection version; the processor reads the measurements again, the sequence check lets through only those newer than the state rebuilt so far, and the rule evaluator rebuilds state and alerts (see the replay procedure under Algorithms). Replay rebuilds projections only if handlers are deterministic and side effects are protected [2], so notifications are not sent again during a replay.

<a id="fig-lld-interaction"></a>

![The operator resets the partition offset to a time; the partition consumer reads measurements again from the stream and, after the sequence check, passes only those newer than the stored state to the rule evaluator, which rewrites device state and alerts without notifying; the consumer commits the new offset and the operator compares the rebuilt state with the original.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: Replay of one partition

<a id="sec-state_dynamics"></a>

# State Dynamics

A device's alert moves from **clear** to **raised** when a rule fires, to **acknowledged** when an operator takes it, and back to **clear** when the rule stops firing. During a replay the same transitions run, but raising an alert does not notify anyone.

<a id="sec-algorithms"></a>

# Algorithms

For each measurement: if its sequence number is not greater than the stored one, drop it; otherwise apply each rule to the new values and the stored state, write the new state and any alert changes in one write, then commit the offset. Because the write and the offset commit are separate, a crash between them replays the measurement, and the sequence check makes that harmless.

```text
on batch(measurements from one partition):
  for m in measurements, in offset order:
    state = hot_store.read(projection, m.device_id)
    if state exists and m.sequence <= state.last_sequence:
      continue                                  # duplicate or stale
    if not schema_registry.accepts(m.schema_version):
      dead_letter(m, "unknown schema"); continue
    new_state, alert_changes = rules.evaluate(m, state)   # pure function
    hot_store.write(projection, m.device_id, new_state, alert_changes)
    if mode == live:
      notify(alert_changes where raised)
  commit(last offset of batch)
```

Writes for one device are a single-row write in the hot store, so a device's state and its open alerts change together. The batch commits its offset only after every write succeeded.

<a id="sec-replay_procedure"></a>

## Replay procedure

The sequence check that makes redelivery harmless would also make a plain replay do nothing, because every replayed measurement is older than the stored state. A rebuild therefore writes to a new projection:

1. Create an empty projection version in the hot store, for example `state_v42`.
2. Start a replay consumer group in replay mode, notifications off, reading the partitions from the chosen time into `state_v42`.
3. When the replay group reaches the live group's offsets, compare the two projections for a sample of devices; differences are the defect's effect, and are reviewed.
4. Switch the live group to `state_v42` and delete the old version after a week.

A replay of one day of one partition took about 25 minutes in the proof of concept [3]; a full rebuild from the stream's 7 days runs all partitions in parallel.

<a id="sec-resources"></a>

# Resources

[Figure 3](#fig-lld-deployment) shows the processor on Google Cloud in europe-west1 (Belgium), as an illustration. Devices reach ingestion through the load balancer; the stream and both processors run on GKE; the hot store is Bigtable, the analytical store BigQuery and the raw archive Cloud Storage, which the history loader both writes and reads back for backfill. Cloud Monitoring collects consumer lag per partition.

<a id="fig-lld-deployment"></a>

![Devices reach ingestion on GKE through Cloud Load Balancing; ingestion appends to the measurement stream on GKE; the alerting processor on GKE reads it and writes Bigtable; the history loader on GKE reads it, writes BigQuery and exchanges files with Cloud Storage for archive and backfill; Cloud Monitoring collects consumer lag.](draft_files/diagram-3.svg)

Figure 3. Deployment on Google Cloud (illustration)

The partition count sets the parallelism ceiling [2]: with 256 partitions (illustrative), at most 256 instances read at once, and adding instances beyond that adds nothing. At about 200,000 measurements per second (illustrative), each partition carries under 1,000 per second when keys spread evenly.

| Resource | Sizing | Basis |
| :--- | :--- | :--- |
| Instances | 32 in normal running, each reading 8 partitions; up to 256 to drain a backlog | One instance handles about 8,000 measurements a second in the load test |
| Hot store | Sized for about 200,000 single-row writes a second, with headroom for a drain at three times that | One write per measurement |
| Memory per instance | Rule set and a small cache of recent device state | State is read from the hot store, not held between batches |

The sizing figures are illustrative [3]. Keys do not always spread evenly: the hot-partition incident showed a gateway key carrying thousands of sensors. Two changes follow from its postmortem: ingestion limits each identifier's rate, and gateway measurements will be keyed by gateway and sensor, so one gateway spreads across partitions while each sensor stays in order.

<a id="sec-error_handling"></a>

# Error Handling

- **Poison message:** a measurement that fails to parse or to evaluate goes to the dead-letter stream with its partition, offset and reason, and the partition moves on. Poison messages are part of the verification [1].
- **Hot store unavailable:** the consumer stops committing offsets and retries with backoff; the backlog waits in the stream, within retention.
- **Lag over the objective:** an alert fires on consumer lag per partition, so a hot partition shows up before operators notice late alerts.
- **Rule set fails to load:** the processor keeps the last good rule set and alerts the alerting team; a rule set is never half-applied.
- **Instance crash or rebalance:** its partitions move to other instances, which resume from the last committed offset; the sequence check absorbs the measurements read twice.
- **Notification service down:** raised alerts are written to the hot store and queued for notification; the customer applications show them even before the notification is sent.

| Failure | Detected by | Effect on alerts | Recovery |
| :--- | :--- | :--- | :--- |
| Poison message | Dead-letter rate | None for other devices | Fix schema or producer; replay dead letters if needed |
| Hot store down | Write errors | Delayed, not lost | Automatic once the store returns |
| Hot partition | Per-partition lag | Late for one partition | Rate limit per identifier; re-keying |
| Instance crash | Rebalance event | Seconds of delay on its partitions | Automatic |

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
| Instances | 32 normal, up to 256 | Scaled on per-partition lag |
| Projection version | Named in configuration | Switched after a verified rebuild |

<a id="sec-test_approach"></a>

# Test Approach

The tests follow the handbook's verification list: load-test hot partitions, backpressure, reprocessing, poison messages, schema compatibility and end-to-end lag SLOs [1]. The replay test rebuilds a projection to the same state [2]. The traceability table names each test.

<a id="sec-traceability"></a>

# Traceability

<a id="tbl-lld-traceability"></a>**Table 6.** Requirements traceability matrix

| ID | Requirement | Design element | Test |
| :--- | :--- | :--- | :--- |
| R-01 | Measurements of one device are processed in the order the device produced them. | Partition consumer; device state store | IT-ORDER-01: interleaved measurements from two devices, each device's alerts in its own order |
| R-02 | A replay rebuilds the alert state to the same result as the original run. | Rule evaluator; sequence check | IT-REPLAY-01: replay one day of a partition, compare state with the original |
| R-03 | A stale or duplicated measurement does not change device state. | Sequence check | UT-SEQ-01: older sequence number ignored |
| R-04 | A measurement that cannot be processed does not stop its partition. | Poison handler; dead-letter stream | IT-POISON-01: malformed measurement goes to dead letter, partition keeps moving |
| R-05 | End-to-end alert lag stays within its service level objective under hot partitions. | Partition consumer; lag monitor | LT-HOT-01: a few devices far above their normal rate, lag measured per partition |
| R-06 | A schema change that is not backward compatible is refused before it reaches the processor. | Schema check | CT-SCHEMA-01: incompatible schema registration rejected |
| R-07 | A replay sends no notification. | Notification switch; replay mode | IT-REPLAY-02: replay a day with raised alerts, count notifications sent: zero |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch10-integration-architecture.qmd
3. DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.
