# Technology Evaluation: Telemetry Ingestion

2026-12-03
<a id="sec-context_and_question"></a>

# Context and Question

Millions of devices emit measurements; consumers need near-real-time alerting and historical replay [1]. Traffic arrives in bursts, for example when a region's devices reconnect after a network outage. The question is how measurements enter the platform: the choice decides how bursts are absorbed, whether a device's measurements stay in order, and whether history can be replayed.

The evaluation is written for the CTO, who decides, and for the data platform team, who will run the result. It compares architectural styles, not products; the low-level design places the chosen style on one cloud as an illustration. The current platform is the first option: it is synchronous ingestion into a relational database, and last winter's reconnect burst stopped its alerts for two hours [2].

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

- **Synchronous ingestion.** Devices call an API that writes each measurement straight into the stores. It is simpler at low volume but absorbs bursts poorly [1].
- **Message queue.** Ingestion puts measurements on a queue that workers drain. It absorbs bursts, but a message is gone once consumed, and competing consumers do not keep one device's measurements in order.
- **Partitioned event stream.** Ingestion appends measurements to a durable log partitioned by device. Consumers read at their own offsets and can re-read within retention [3]. It decouples producers and consumers at the cost of operational effort and eventual consistency [1].

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

The weights and scores are a judgement for this example, following the handbook's trade-offs; they are illustrative.

- **Burst absorption (25%, performance efficiency):** whether a surge of measurements is buffered rather than refused or slowed for everyone.
- **Per-device ordering (20%, functional suitability):** whether one device's measurements reach a consumer in the order they were produced.
- **Replay and backfill (20%, functional suitability):** whether a projection can be rebuilt and a new consumer backfilled from the same facts.
- **Operational effort (20%, maintainability):** the work to run, scale and monitor the option.
- **Consistency for readers (15%, functional suitability):** how soon a reader sees a measurement after it is accepted.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Synchronous ingestion | Message queue | Partitioned event stream |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Burst absorption | Performance Efficiency | 25% | 1 | 4 | 5 |
| Per-device ordering | Functional Suitability | 20% | 4 | 2 | 5 |
| Replay and backfill | Functional Suitability | 20% | 1 | 1 | 5 |
| Operational effort | Maintainability | 20% | 5 | 4 | 2 |
| Consistency for readers | Functional Suitability | 15% | 5 | 3 | 3 |
| **Weighted Total** |  |  | 3.00 | 2.85 | **4.10** |
| **Rank** |  |  | 2 | 3 | **1** |

<a id="sec-score_rationale"></a>

## Why each option scored as it did

| Criterion | Synchronous ingestion | Message queue | Partitioned event stream |
| :--- | :--- | :--- | :--- |
| Burst absorption | 1: a burst is refused, and device retries make it worse, as last winter showed | 4: the queue buffers the burst; workers drain it | 5: the log buffers the burst for days; consumers catch up |
| Per-device ordering | 4: one request at a time per device, unless a device retries | 2: competing consumers process a device's messages in any order | 5: one partition per device key keeps order |
| Replay and backfill | 1: nothing to replay | 1: a message is gone once consumed | 5: consumers re-read within retention; the archive covers the rest |
| Operational effort | 5: the team runs it today | 4: a managed queue, little to run | 2: partitions, rebalancing, consumer lag and retention to watch |
| Consistency for readers | 5: written before the device gets its answer | 3: seconds behind | 3: seconds behind |

<a id="sec-evidence"></a>

## Evidence

The scores rest on a two-week proof of concept that replayed one day of recorded traffic at three times its rate into a queue and into a stream [2]:

| Test | Message queue | Partitioned event stream |
| :--- | :--- | :--- |
| Reconnect burst of 600,000 measurements in one minute | Absorbed; drained in 4 minutes | Absorbed; drained in 3 minutes |
| Order of one device's measurements at the consumer | Out of order for about 2% of devices | In order |
| Rebuild of the alert state from one day of history | Not possible | 25 minutes for one day |
| Engineer time to operate during the two weeks | About half a day | About three days, mostly partition tuning |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

The stream leads because of burst absorption, ordering and replay. It would lose its lead only if operational effort weighed far more than replay, which would mean giving up the historical replay that consumers need [1]. Synchronous ingestion wins on effort and consistency but cannot replay and fails the burst case, so no reasonable weighting makes it the answer at this volume.

| Weighting | Synchronous | Queue | Stream |
| :--- | ---: | ---: | ---: |
| Base weights | 3.00 | 2.85 | 4.10 |
| Equal weights | 3.20 | 2.80 | 4.00 |
| Operational effort doubled to 40% | 3.45 | 3.15 | 3.60 |
| Replay given no weight at all | 3.55 | 3.30 | 3.85 |
| Operational effort at 60% | 4.02 | 3.42 | 3.04 |

The stream stays first unless operational effort carries about 60% of the weight, which would mean choosing what is easiest to run over whether alerts arrive during a burst. Even with replay given no weight, burst absorption and ordering keep the stream ahead.

<a id="sec-recommendation"></a>

# Recommendation

Adopt a **partitioned event stream**, keyed by device identifier for per-device ordering. Event streams preserve order within a partition, not across the whole stream, and the partition key decides ordering, parallelism and hotspot risk [3]. The low-level design sets the partitions, retention and consumer groups; the operational effort is accepted and staffed.

<a id="sec-risks"></a>

# Risks and Mitigations

| Risk | Mitigation |
| :--- | :--- |
| A few devices dominate traffic and overload one partition | Per-device rate limits at ingestion; skew monitoring per partition; load tests of hot partitions [1] |
| Retention shorter than a backfill needs | Raw archive as the backfill path beyond retention |
| Incompatible schema change breaks consumers | Schema registry with backward-compatibility checks |
| Operational effort exceeds the team | Managed control plane for the stream; runbooks for rebalancing |
| Eventual consistency surprises readers | Alerts carry the measurement's time; the customer applications show it |
| The team lacks stream experience | Training before build; the proof of concept's engineers join the platform team's on-call |

<a id="sec-decision"></a>

# Decision and Next Steps

The CTO is asked to approve the partitioned event stream. Next: the low-level design fixes the partition count, retention and consumer groups; the data architecture sets ownership and retention per data set; the platform team adds one engineer for the first year of operation, which the operational-effort score assumes [2]. The evaluation is reopened if a managed service appears that gives the stream's ordering and replay with the queue's operational effort.

<a id="sec-references"></a>

# References

The handbook passages cited above. The data architecture and the low-level design build on this decision.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch10-integration-architecture.qmd
