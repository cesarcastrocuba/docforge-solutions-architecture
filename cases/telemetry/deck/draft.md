# Alerts in seconds, history on demand, from millions of devices

*Streaming telemetry platform: the stream decision, the design and a hot-partition incident*

Platform architecture · 2026-12-03
# Alerts in seconds, history on demand, from millions of devices

<sub>ARCHITECTURE REVIEW · TELEMETRY</sub>

The stream decision, the design and what a hot partition taught us

<details>
<summary>Speaker notes</summary>

Three parts: why a partitioned stream, how the platform uses it, and the incident that tested the partition key.

</details>

## Why a partitioned stream

Bursts, ordering and replay decide it

<sub>INGESTION DECISION</sub>

## A partitioned stream absorbs bursts and keeps history replayable

| Criterion | Synchronous ingestion | Message queue | Partitioned stream |
|:--- |:--- |:--- |:--- |
| Bursts | Absorbed poorly | Buffered | Buffered |
| Per-device order | Kept | Lost across consumers | Kept per partition |
| Replay and backfill | No | No | Yes, within retention |
| Operational effort | Low | Medium | High |
| Verdict | Rejected | Rejected | Chosen |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

The weighted scores are in the technology evaluation; they are illustrative.

</details>

## How the platform uses it

Two consumer groups, two stores

<sub>DATA FLOW</sub>

## Alerting and history read the same stream, each at its own pace

<a id="fig-deck-flow"></a>

![Devices send measurements to ingestion, which appends them to the measurement stream; the alerting processor reads the stream and writes alerts to the hot store; the history loader reads the same stream and writes the analytical store.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Telemetry platform

<details>
<summary>Speaker notes</summary>

The hot store for alerting is kept apart from the analytical store for history, as the handbook's design asks.

</details>

<sub>DESIGN RULES</sub>

## Three rules keep the stream honest

### Partition by device

- Order holds within a partition, not across the stream
- The key sets parallelism and hotspot risk

### Deterministic replay

- Sequence numbers reject stale updates
- No notifications during a replay

### Bounded retention

- A raw archive backfills older history
- Schemas evolve backward compatibly

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch10-integration-architecture.qmd

## What a hot partition taught us

One incident, three fixes

<sub>INCIDENT</sub>

## Gateways broke the one-device-per-key assumption

### What happened

- Reconnecting gateways resent a backlog under one key each
- One partition lagged; alerts arrived late (illustrative)

### Why it hurt

- A few keys dominated traffic
- Lag was alerted as an average

### What changed

- Lag alerted per partition
- Rate limit per key; gateways keyed by sensor

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch10-integration-architecture.qmd

<details>
<summary>Speaker notes</summary>

Nothing was lost: the stream held the backlog and a replay confirmed the alert state.

</details>

## What we ask the board

The platform, its staffing, and the fixes from the incident

<sub>DECISION</sub>

## We ask the board for three approvals today

### The platform

- A partitioned event stream for ingestion
- Replaces synchronous ingestion

### The staffing

- One more platform engineer
- For the first year of operation

### The incident fixes

- Re-key gateway measurements
- Hot-partition test before every release

Source: DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The proof of concept drained a reconnect burst of 600,000 measurements in three minutes and rebuilt a day of alert state in 25 minutes. The stream is the hardest option to run, which is why the staffing is part of the decision.

</details>

## Partition for order, watch every partition, replay to prove it

Next: the hot-partition load test joins the release checks
