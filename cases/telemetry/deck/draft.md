---
title: "Alerts in seconds, history on demand, from millions of devices"
subtitle: "Streaming telemetry platform: the stream decision, the design and a hot-partition incident"
author: "Platform architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-11"
topic: "Streaming telemetry platform"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Architecture review · telemetry
# Alerts in seconds, history on demand, from millions of devices
The stream decision, the design and what a hot partition taught us

Note:
The platform has carried the whole fleet since the end of October. Three parts: why it is a partitioned stream, how it works, and the incident of 24 November, which is why we are here.

---

<!-- layout: section -->
# Why a partitioned stream
Bursts, ordering and replay decide it

---

<!-- layout: comparison -->
Kicker: Ingestion decision
# A partitioned stream absorbs bursts and keeps history replayable

| Criterion | Synchronous ingestion | Message queue | Partitioned stream |
| :--- | :--- | :--- | :--- |
| Bursts | Absorbed poorly | Buffered | Buffered |
| Per-device order | Kept | Lost across consumers | Kept per partition |
| Replay and backfill | No | No | Yes, within retention |
| Operational effort | Low | Medium | High |
| Verdict {.highlight} | Rejected | Rejected | Chosen |

Source: [@telemetry-handbook-a3]

Note:
The weighted scores are in the technology evaluation; they are illustrative.

---

<!-- layout: section -->
# How the platform uses it
Two consumer groups, two stores

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: Data flow
# Alerting and history read the same stream, each at its own pace

```diagram
type: c4-container
id: fig-deck-flow
title: "Telemetry platform"
alt: "Devices send measurements to ingestion, which appends them to the measurement stream; the alerting processor reads the stream and writes alerts to the hot store; the history loader reads the same stream and writes the analytical store."
legend: none
min_text: 8
relation_labels: hidden
elements:
  - {id: devices, kind: system, external: true, label: "Devices", description: "Millions in the field", at: [0, 0]}
  - {id: ingest, kind: container, label: "Ingestion", technology: "Containers", description: "Validates", at: [0, 1]}
  - {id: stream, kind: queue, label: "Measurement stream", technology: "Partitioned log", description: "Keyed by device", at: [0, 2]}
  - {id: alerting, kind: container, label: "Alerting processor", technology: "Containers", description: "Near real time", at: [0, 3]}
  - {id: hot, kind: database, label: "Hot store", technology: "Wide-column", description: "Alerts, state", at: [1, 3]}
  - {id: loader, kind: container, label: "History loader", technology: "Containers", description: "Batches history", at: [1, 2]}
  - {id: analytics, kind: database, label: "Analytical store", technology: "Warehouse", description: "History", at: [1, 1]}
relations:
  - {from: devices, to: ingest, label: "Measurements"}
  - {from: ingest, to: stream, label: "Appends"}
  - {from: stream, to: alerting, label: "Reads"}
  - {from: alerting, to: hot, label: "Alerts"}
  - {from: stream, to: loader, label: "Reads"}
  - {from: loader, to: analytics, label: "History"}
```

Note:
The hot store for alerting is kept apart from the analytical store for history, as the handbook's design asks.

---

<!-- layout: cards -->
Kicker: Design rules
# Three rules make the stream safe to read twice

## Partition by device
- Order holds within a partition, not across the stream [@telemetry-handbook-10-1-6]
- The key sets parallelism and hotspot risk

## Deterministic replay
- Sequence numbers reject stale updates [@telemetry-handbook-10-1-6]
- No notifications during a replay

## Bounded retention
- A raw archive backfills older history
- Schemas evolve backward compatibly

---

<!-- layout: section -->
# What a hot partition taught us
One gateway, one partition, 41 late alerts

---

<!-- layout: cards -->
Kicker: Incident
# One gateway made alerts late for 26 customers

## What happened
- A firmware update made a gateway resend a day of data
- 1 of 256 partitions lagged; alerts up to 27 minutes late

## Why it hurt
- One key dominated a partition [@telemetry-handbook-10-1-6]
- The evaluation named this risk; nobody owned it

## What changed
- Lag alerted per partition
- Rate limit per device identifier

Note:
Nothing was lost: the stream held the backlog and a replay confirmed the alert state. 41 alerts from 26 customers were late, three of them from a cold store, and no harm was reported. The lag alert watched an average, so operators noticed before we did. Four fixes are still open, and gateway firmware is on hold until two of them close.

---

<!-- layout: section -->
# What we ask the board
Finish the fixes, keep the engineer, release firmware in rings

---

<!-- layout: cards -->
Kicker: Decision
# We ask the board for three approvals today

## The open fixes
- Gateways keyed by sensor, by 15 January
- Hot-partition test before every release

## The staffing
- Keep the extra platform engineer
- From September to the end of 2027

## The firmware
- Gateway updates in rings
- On hold until resends are paced

Source: [@telemetry-assumptions]

Note:
The extra engineer was approved for the first year of operation, which ends in September 2027 [@telemetry-assumptions]. The stream is the hardest option to run, and the incident showed what happens when a known risk has no one to work on it, so we ask to keep the post to the end of 2027. Holding the firmware delays two features that customers have asked for by about two months.

---

<!-- layout: closing -->
# Next: the first firmware ring, after both fixes close
Progress on the open actions is reviewed on 15 February 2027
