# Alerts in seconds, history on demand, from millions of devices

*Streaming telemetry platform: the stream decision, the design and a hot-partition incident*

Platform architecture · 2026-12-11
# Alerts in seconds, history on demand, from millions of devices

<sub>ARCHITECTURE REVIEW · TELEMETRY</sub>

The stream decision, the design and what a hot partition taught us

<details>
<summary>Speaker notes</summary>

The platform has carried the whole fleet since the end of October. Three parts: why it is a partitioned stream, how it works, and the incident of 24 November, which is why we are here.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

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

## Three rules make the stream safe to read twice

### Partition by device

- Order holds within a partition, not across the stream
- The key sets parallelism and hotspot risk

### Deterministic replay

- Sequence numbers reject stale updates
- No notifications during a replay

### Bounded retention

- A raw archive backfills older history
- Schemas evolve backward compatibly

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch10-integration-architecture.qmd

## What a hot partition taught us

One gateway, one partition, 41 late alerts

<sub>INCIDENT</sub>

## One gateway made alerts late for 26 customers

### What happened

- A firmware update made a gateway resend a day of data
- 1 of 256 partitions lagged; alerts up to 27 minutes late

### Why it hurt

- One key dominated a partition
- The evaluation named this risk; nobody owned it

### What changed

- Lag alerted per partition
- Rate limit per device identifier

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch10-integration-architecture.qmd

<details>
<summary>Speaker notes</summary>

Nothing was lost: the stream held the backlog and a replay confirmed the alert state. 41 alerts from 26 customers were late, three of them from a cold store, and no harm was reported. The lag alert watched an average, so operators noticed before we did. Four fixes are still open, and gateway firmware is on hold until two of them close.

</details>

## What we ask the board

Finish the fixes, keep the engineer, release firmware in rings

<sub>DECISION</sub>

## We ask the board for three approvals today

### The open fixes

- Gateways keyed by sensor, by 15 January
- Hot-partition test before every release

### The staffing

- Keep the extra platform engineer
- From September to the end of 2027

### The firmware

- Gateway updates in rings
- On hold until resends are paced

Source: DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The extra engineer was approved for the first year of operation, which ends in September 2027. The stream is the hardest option to run, and the incident showed what happens when a known risk has no one to work on it, so we ask to keep the post to the end of 2027. Holding the firmware delays two features that customers have asked for by about two months.

</details>

## Next: the first firmware ring, after both fixes close

Progress on the open actions is reviewed on 15 February 2027
