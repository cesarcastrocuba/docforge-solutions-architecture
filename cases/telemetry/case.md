---
title: Streaming telemetry platform
summary: A fleet of devices streams measurements into partitioned, durable streams that feed near-real-time alerts and a replayable history, and a hot-partition incident tests the design.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.3"
---
# Streaming telemetry platform

Millions of devices emit measurements. Operators need alerts in near real time;
analysts and engineers need the history, and the ability to replay it when a
projection must be rebuilt or a new consumer backfilled.

## The problem

For sizing, the case assumes 2 million devices sending one measurement every ten
seconds, about 200,000 measurements a second (illustrative). Traffic arrives in
bursts, for example when a region's devices reconnect after a network outage.
Synchronous ingestion would refuse or slow everyone during a burst. A message
queue absorbs bursts, but a message is gone once consumed and competing consumers
lose a device's order. Alerting needs fresh state per device; analysis needs years
of history; and the two must not slow each other down.

## What the design must meet

The handbook's needs, weighted in the technology evaluation (the weights are a
judgement for the example).

| Criterion | Weight | Why it matters |
| --- | --- | --- |
| Burst absorption | 25 % | A surge is buffered, not refused |
| Per-device ordering | 20 % | Alert rules compare a measurement with the one before |
| Replay and backfill | 20 % | Projections can be rebuilt and new consumers fed history |
| Operational effort | 20 % | The team has to run what it chooses |
| Consistency for readers | 15 % | Readers see a measurement soon after it is written |

## The solution, step by step

1. **Write every measurement to a partitioned event stream.** Ingestion checks
   each measurement against the device registry and its schema version, then
   appends it to a durable stream partitioned by device identifier, which keeps
   each device's measurements in order.
2. **Read it twice, at different speeds.** Two consumer groups read the stream
   independently: the alerting processor keeps device state and alerts in a hot
   store, and the history loader feeds the analytical store and a raw archive.
3. **Make replay safe.** Every measurement carries a device sequence number, and
   the alerting processor's rules are pure functions of the measurement and the
   stored state, so re-reading a partition rebuilds the same state. Notifications
   are not sent again during a replay.
4. **Bound retention and keep a way back.** The stream keeps 7 days; older
   history comes from the raw archive (2 years), the backfill path. The
   analytical store keeps 5 years and the hot store 90 days of alerts
   (illustrative periods).
5. **Agree on schemas, not code.** Every schema is registered with backward
   compatibility; an incompatible change is a new topic. A measurement that fails
   validation goes to a dead-letter stream with its reason.

## Trade-offs accepted

- Event streams keep order within a partition, not across the stream, and the
  partition key decides ordering, parallelism and hotspot risk.
- The stream is the hardest option to operate; the effort is accepted and
  staffed, with a managed control plane.
- The device's customer link stays only in the device registry; the analytical
  store sees a pseudonymous device identifier.

## The risk that happened

The technology evaluation named partition skew from a few noisy devices as its
first risk, and the postmortem shows it happening. After a firmware update,
gateways that send for many sensors under one device identifier resent their
buffered measurements at once. All that traffic landed on a few partitions, and
alerts for one customer site arrived late for about an hour and a half. Nothing
was lost: the stream held the backlog in order, and a replay confirmed the
rebuilt state. The lag alert watched the consumer group's average, so it never
fired; lag is now alerted per partition, ingestion limits each identifier, and a
hot-partition load test joins the release checks. The incident is invented for
the example.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 2: containers | Ingestion, the stream, the two consumers and their stores | Stakeholder deck |
| C4 level 3: components | Inside the alerting processor | Low-level design |
| Data flow | Ingestion, stream, consumer groups, stores and archive | Data architecture |
| Runtime | Replay of one partition | Low-level design |
| Deployment | Placement on Google Cloud (illustration) | Low-level design |

## Tech stack of the design

The handbook leaves products open; the low-level design places the platform on
Google Cloud, region europe-west1, as one illustration.

| Concern | Role | On Google Cloud (illustration) |
| --- | --- | --- |
| Entry | Load balancing in front of ingestion | Cloud Load Balancing |
| Compute | Ingestion, the stream, the alerting processor, the history loader | GKE |
| Hot store | Device state and alerts | Bigtable |
| Analytical store | History for analysts | BigQuery |
| Raw archive | Backfill beyond stream retention | Cloud Storage |
| Monitoring | Consumer lag, per partition | Cloud Monitoring |

## Documents

| Document | What it answers |
| --- | --- |
| Data architecture | Which data the platform holds, who owns it, how it flows and how long it is kept |
| Technology evaluation | Why partitioned streams rather than synchronous ingestion or a queue |
| Low-level design | How the alerting processor consumes, replays and survives poison messages |
| Postmortem | What a hot partition did to alert lag, and what changed afterwards |
| Stakeholder deck | The case in nine slides, full and condensed |

## Source

Derived from Appendix A.3 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.0.3, with section 10.1.6 that it cites, under CC BY-SA 4.0. Every figure that the
handbook does not give is listed in `assumptions.yaml` and marked illustrative.
