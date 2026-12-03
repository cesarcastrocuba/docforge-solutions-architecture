---
title: "Technology Evaluation: Telemetry Ingestion"
doc_type: tech-eval
question: "How should device measurements enter the platform so that alerting stays near real time and history can be replayed?"
options:
  - "Synchronous ingestion"
  - "Message queue"
  - "Partitioned event stream"
scale: "1-5"
recommendation: "Partitioned event stream"
language: en
date: "2026-12-03"
data:
  scores: "data/scores.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Streaming platform team"
    - "Alerting team"
  approvers:
    - "Head of platform engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Principal architect"
      changes: "First approved version"
---

# Context and Question {#sec-context_and_question}

Millions of devices emit measurements; consumers need near-real-time alerting and historical replay [@telemetry-handbook-a3]. Traffic arrives in bursts, for example when a region's devices reconnect after a network outage. The question is how measurements enter the platform: the choice decides how bursts are absorbed, whether a device's measurements stay in order, and whether history can be replayed.

<!-- standards -->

# Evaluated Options {#sec-options}

- **Synchronous ingestion.** Devices call an API that writes each measurement straight into the stores. It is simpler at low volume but absorbs bursts poorly [@telemetry-handbook-a3].
- **Message queue.** Ingestion puts measurements on a queue that workers drain. It absorbs bursts, but a message is gone once consumed, and competing consumers do not keep one device's measurements in order.
- **Partitioned event stream.** Ingestion appends measurements to a durable log partitioned by device. Consumers read at their own offsets and can re-read within retention [@telemetry-handbook-10-1-6]. It decouples producers and consumers at the cost of operational effort and eventual consistency [@telemetry-handbook-a3].

# Criteria and Weights {#sec-criteria_and_weights}

The weights and scores are a judgement for this example, following the handbook's trade-offs; they are illustrative.

- **Burst absorption (25%, performance efficiency):** whether a surge of measurements is buffered rather than refused or slowed for everyone.
- **Per-device ordering (20%, functional suitability):** whether one device's measurements reach a consumer in the order they were produced.
- **Replay and backfill (20%, functional suitability):** whether a projection can be rebuilt and a new consumer backfilled from the same facts.
- **Operational effort (20%, maintainability):** the work to run, scale and monitor the option.
- **Consistency for readers (15%, functional suitability):** how soon a reader sees a measurement after it is accepted.

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

# Sensitivity Analysis {#sec-sensitivity_analysis}

The stream leads because of burst absorption, ordering and replay. It would lose its lead only if operational effort weighed far more than replay, which would mean giving up the historical replay that consumers need [@telemetry-handbook-a3]. Synchronous ingestion wins on effort and consistency but cannot replay and fails the burst case, so no reasonable weighting makes it the answer at this volume.

# Recommendation {#sec-recommendation}

Adopt a **partitioned event stream**, keyed by device identifier for per-device ordering. Event streams preserve order within a partition, not across the whole stream, and the partition key decides ordering, parallelism and hotspot risk [@telemetry-handbook-10-1-6]. The low-level design sets the partitions, retention and consumer groups; the operational effort is accepted and staffed.

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| A few devices dominate traffic and overload one partition | Per-device rate limits at ingestion; skew monitoring per partition; load tests of hot partitions [@telemetry-handbook-a3] |
| Retention shorter than a backfill needs | Raw archive as the backfill path beyond retention |
| Incompatible schema change breaks consumers | Schema registry with backward-compatibility checks |
| Operational effort exceeds the team | Managed control plane for the stream; runbooks for rebalancing |

# References {#sec-references}

The handbook passages cited above. The data architecture and the low-level design build on this decision.
