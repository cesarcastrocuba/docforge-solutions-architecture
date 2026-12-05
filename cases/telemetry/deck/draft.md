---
title: "Alerts in seconds, history on demand, from millions of devices"
subtitle: "Streaming telemetry platform: the stream decision, the design and a hot-partition incident"
author: "Platform architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-03"
topic: "Streaming telemetry platform"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Architecture review · telemetry
# Alerts in seconds, history on demand, from millions of devices
The stream decision, the design and what a hot partition taught us

Note:
Three parts: why a partitioned stream, how the platform uses it, and the incident that tested the partition key.

---

<!-- layout: section -->
# Why a partitioned stream
Bursts, ordering and replay decide it

---

<!-- layout: comparison -->
Kicker: 1 · Ingestion decision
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
Kicker: 2 · Data flow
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
Kicker: 2 · Design rules
# Three rules keep the stream honest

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
One incident, three fixes

---

<!-- layout: cards -->
Kicker: 3 · Incident
# Gateways broke the one-device-per-key assumption

## What happened
- Reconnecting gateways resent a backlog under one key each
- One partition lagged; alerts arrived late (illustrative)

## Why it hurt
- A few keys dominated traffic [@telemetry-handbook-10-1-6]
- Lag was alerted as an average

## What changed
- Lag alerted per partition
- Rate limit per key; gateways keyed by sensor

Note:
Nothing was lost: the stream held the backlog and a replay confirmed the alert state.

---

<!-- layout: section -->
# What we ask the board
The platform, its staffing, and the fixes from the incident

---

<!-- layout: cards -->
Kicker: 4 · Decision
# We ask the board for three approvals today

## The platform
- A partitioned event stream for ingestion
- Replaces synchronous ingestion

## The staffing
- One more platform engineer
- For the first year of operation

## The incident fixes
- Re-key gateway measurements
- Hot-partition test before every release

Source: [@telemetry-assumptions]

Note:
The proof of concept drained a reconnect burst of 600,000 measurements in three minutes and rebuilt a day of alert state in 25 minutes [@telemetry-assumptions]. The stream is the hardest option to run, which is why the staffing is part of the decision.

---

<!-- layout: closing -->
# Partition for order, watch every partition, replay to prove it
Next: the hot-partition load test joins the release checks
