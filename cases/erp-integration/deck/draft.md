---
title: "An online store on a three-year-old promise"
subtitle: "Connecting the store and two partners to an ERP that stays the system of record"
author: "Integration architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-05"
topic: "Legacy ERP integration through an integration platform"
variants: [full, condensed]
diagram_style: "outline"
---

<!-- layout: title -->
Kicker: Architecture briefing · order integration
# An online store on a three-year-old promise
Connecting the store and two partners to an ERP that stays the system of record

Note:
Three parts: what constrains the design, how orders and partner documents flow, and how the change goes live.

---

<!-- layout: section -->
# What constrains the design
An ERP that cannot change, and a store that cannot wait

---

<!-- layout: cards -->
Kicker: 1 · Constraints
# The ERP stays, so its limits must not reach the customer

## The ERP
- System of record for at least three more years [@erp-handbook-a6]
- A nightly export and a vendor message adapter, nothing else

## The new needs
- The store submits orders in near real time
- Two logistics partners exchange shipment updates

## What the company has
- A licensed iPaaS for connectivity and mapping
- An ERP team that agrees a rate limit

Note:
Appendix A.6 of the handbook. The ERP's interfaces are fixed; everything new is built around them.

---

<!-- layout: section -->
# How orders flow
One door to the ERP

---

<!-- layout: content -->
Kicker: 2 · Orders
# Orders are accepted first and written to the ERP later

```diagram
type: c4-container
id: deck-target
min_text: 8
title: "Order path"
alt: "The online store submits orders to the order service, which keeps them with an outbox in the order store; the ERP adapter reads the outbox and submits the orders to the ERP; reconciliation compares totals between the order store and the ERP."
relation_labels: technology
elements:
  - {id: store, kind: system, external: true, label: "Online store", description: "New web shop", at: [0, 0]}
  - {id: orders, kind: container, label: "Order service", technology: "Container", description: "Owns the order lifecycle", at: [0, 1]}
  - {id: order-db, kind: database, label: "Order store", technology: "Relational", description: "Orders and outbox", at: [0, 2]}
  - {id: recon, kind: container, label: "Reconciliation", technology: "Nightly job", description: "Compares totals", at: [0, 3]}
  - {id: adapter, kind: container, label: "ERP adapter", technology: "Anti-corruption", description: "Only caller of the ERP", at: [1, 2]}
  - {id: erp, kind: system, external: true, label: "ERP", description: "System of record", at: [1, 3]}
relations:
  - {from: store, to: orders, label: "Submits orders", technology: "HTTPS"}
  - {from: orders, to: order-db, label: "Order and outbox", technology: "SQL"}
  - {from: adapter, to: order-db, label: "Reads outbox", technology: "SQL"}
  - {from: adapter, to: erp, label: "Submits orders", technology: "Messages"}
  - {from: recon, to: order-db, label: "Compares totals", technology: "SQL"}
  - {from: recon, to: erp, label: "Compares totals", technology: "Read-only SQL"}
```

Note:
Only the ERP adapter calls the ERP. It writes idempotently with the order identifier and never exceeds the agreed rate, even while draining a backlog.

---

<!-- layout: section -->
# How partner documents flow
One platform for partners

---

<!-- layout: content -->
Kicker: 3 · Partners
# Partner documents never block each other

```diagram
type: c4-container
id: deck-partner-flow
min_text: 8
title: "Partner shipment flow"
alt: "The partner flows read reference data from the nightly export, send shipment updates to both logistics partners, and route malformed documents to a dead-letter queue."
relation_labels: technology
elements:
  - {id: export, kind: database, label: "Nightly export", technology: "Flat file", description: "Reference data", at: [0, 0]}
  - {id: flows, kind: container, label: "Partner flows", technology: "iPaaS mappings", description: "Mapping and connectivity", at: [0, 1]}
  - {id: partner-a, kind: system, external: true, label: "Logistics partner A", description: "Ships orders", at: [0, 2]}
  - {id: dlq, kind: database, label: "Dead-letter queue", technology: "iPaaS", description: "Malformed documents", at: [1, 1]}
  - {id: partner-b, kind: system, external: true, label: "Logistics partner B", description: "Ships orders", at: [1, 2]}
relations:
  - {from: export, to: flows, label: "Reference data", technology: "SFTP"}
  - {from: flows, to: partner-a, label: "Shipment updates", technology: "AS2"}
  - {from: flows, to: partner-b, label: "Shipment updates", technology: "HTTPS"}
  - {from: flows, to: dlq, label: "Malformed document"}
```

Note:
This diagram was drawn in Mermaid (material/partner-flow.mmd) and brought in with docforge diagram import; the positions and technologies were added afterwards.

---

<!-- layout: section -->
# How the change goes live
Four plateaus, a parallel period, and an exit plan

---

<!-- layout: cards -->
Kicker: 4 · Rollout
# Nothing goes live before reconciliation is quiet

## Plateaus
- Foundations: rate limit and mapping pipeline
- Partner flows with their own identities
- Online orders for test traffic
- Target after the parallel period

## Proof before cut-over
- A duplicate leaves one ERP order
- A long ERP outage drains within the limit
- A malformed document reaches the dead-letter path

Note:
The tests are the handbook's verification list for A.6. Dates are illustrative.

---

<!-- layout: comparison -->
Kicker: 4 · Trade-offs
# The iPaaS buys speed and costs some freedom

| Aspect | What we gain | What we accept | How we limit it |
| :--- | :--- | :--- | :--- |
| Delivery | Standard partner connectors | Platform-specific mappings | Mappings in version control |
| Cost | No connectors to build | Pricing grows with volume | Cost per flow reported monthly |
| Exit | One platform to run | Lock-in | Exit plan exercised before go-live |

Source: [@erp-handbook-a6]

Note:
The canonical order contract and the ERP adapter stay outside the iPaaS, so leaving it does not touch the order path.

---

<!-- layout: section -->
# What the review asks, and what we ask
Four conditions before go-live, three approvals today

---

<!-- layout: cards -->
Kicker: 5 · Review
# The review approved the design on four conditions

## ERP protected
- Cap the drain rate
- Test a six-hour outage

## No double orders
- Idempotent writes by order identifier
- Duplicate delivery tested

## Owned operations
- An owner for every difference
- Alerts on outbox age and rate

Source: [@erp-assumptions]

Note:
Eleven findings in all; these four gate online orders. The architecture contract makes them binding, and the board checks the evidence at the go-live gate. If a condition is open, the go-live date moves, not the condition.

---

<!-- layout: cards -->
Kicker: 5 · Decision
# We ask the board for three approvals today

## The plan
- Four plateaus, January to June 2027 [@erp-assumptions]
- A gate before online orders

## The contract
- Four parties, signed before the first wave
- Conditions binding before go-live

## The exit
- Adapter and order contract outside the iPaaS
- Export exercised before go-live

Source: [@erp-assumptions]

Note:
Approving the plan starts the foundations wave: the rate limit with the ERP team and the mapping pipeline. Nothing reaches customers until the online orders gate.

---

<!-- layout: closing -->
# The store stays open, the ERP stays in charge
Questions and next steps
