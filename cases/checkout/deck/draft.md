---
title: "Checkout that never loses an order or charges twice"
subtitle: "Resilient checkout with external payment: design, decisions and launch readiness"
author: "Checkout architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-02"
topic: "Resilient checkout with external payment"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Architecture review · checkout
# Checkout that never loses an order or charges twice
Design, decisions and launch readiness of the reference checkout

Note:
Three parts: what the checkout must guarantee, the two decisions that make it possible, and whether it is ready to launch.

---

<!-- layout: section -->
# What the checkout must guarantee
The requirements that shape every part of the design

---

<!-- layout: cards -->
Kicker: 1 · Requirements
# Four requirements drive the design

## Peak load
- 500 order submissions per second at peak [@checkout-handbook-a1]
- p99 acknowledgment within 2 seconds [@checkout-handbook-a1]

## Durability
- An acknowledged order is never lost
- A broker outage loses no committed event

## No double charge
- One `payment_attempt_id` per attempt
- Sent to the provider as the idempotency key

## Honest outcomes
- A timeout is not a decline
- Unknown outcomes are reconciled, never retried blindly

Note:
These are the handbook's illustrative requirements for the reference design (Appendix A.1).

---

<!-- layout: section -->
# How the checkout is built
Acceptance first, payment after

---

<!-- layout: content -->
Kicker: 2 · Design
# Payment runs after the order is acknowledged

```diagram
type: c4-container
id: deck-containers
min_text: 8
title: "Checkout platform"
alt: "The checkout API sends orders to the Order service, which stores them with an outbox; a relay publishes to the broker, which feeds Inventory, Payments and Notification; Payments calls the external provider."
relation_labels: technology
elements:
  - {id: api, kind: container, label: "Checkout API", technology: "REST", description: "Accepts PlaceOrder", at: [0, 0]}
  - {id: orders, kind: container, label: "Order service", technology: "Service + workflow", description: "Owns the order lifecycle", at: [0, 1]}
  - {id: db, kind: database, label: "Order database", technology: "Relational", description: "Orders and outbox", at: [0, 2]}
  - {id: inventory, kind: container, label: "Inventory", technology: "Service", description: "Reserves stock", at: [1, 0]}
  - {id: broker, kind: queue, label: "Event broker", technology: "At least once", description: "Order and payment events", at: [1, 1]}
  - {id: payments, kind: container, label: "Payments", technology: "Service", description: "Calls the provider", at: [1, 2]}
  - {id: provider, kind: system, external: true, label: "Payment provider", description: "Authorizes payments", at: [1, 3]}
relations:
  - {from: api, to: orders, label: "PlaceOrder", technology: "gRPC"}
  - {from: orders, to: db, label: "Order and outbox", technology: "SQL"}
  - {from: orders, to: broker, label: "Relay publishes", technology: "AMQP"}
  - {from: broker, to: inventory, label: "Reserve", technology: "AMQP"}
  - {from: broker, to: payments, label: "AuthorizePayment", technology: "AMQP"}
  - {from: payments, to: provider, label: "Authorize", technology: "HTTPS mTLS"}
```

Note:
The order and its OrderAccepted outbox row commit in one transaction. Everything to the right of the broker happens after the customer has an order id.

---

<!-- layout: section -->
# Two decisions
Why events leave through an outbox, and why payment waits

---

<!-- layout: comparison -->
Kicker: 3 · Outbox decision
# A transactional outbox publishes every committed order

| Criterion | Commit, then publish | Outbox with polling relay | Outbox with change data capture |
| :--- | :--- | :--- | :--- |
| Event lost on a crash | Possible | Never | Never |
| New platform component | None | None | Capture pipeline |
| Cost at very high volume | Low | Polling load | Low |
| Verdict {.highlight} | Rejected | Chosen | Review trigger |

Source: [@checkout-handbook-a5]

Note:
Reviewed after a period of production telemetry, or when outbox age keeps exceeding its objective.

---

<!-- layout: comparison -->
Kicker: 3 · Payment decision
# An orchestrated workflow keeps the provider off the critical path

| Criterion | Payment in the request | Two-phase commit | Orchestrated workflow |
| :--- | :--- | :--- | :--- |
| Acknowledgment during provider trouble | Misses the budget | Unavailable | Holds the budget |
| Customer sees | A final answer | Not applicable | PAYMENT_PENDING for a while |
| Needs | Nothing new | Not possible with the provider | Reconciliation, compensations |
| Verdict {.highlight} | Rejected | Rejected | Chosen |

Source: [@checkout-handbook-a1]

Note:
The decision reverses if the product stops accepting a pending payment state.

---

<!-- layout: section -->
# Ready to launch?
The verification plan, item by item

---

<!-- layout: cards -->
Kicker: 4 · Readiness
# Go with conditions: the invariants hold, operations lag

## Proven
- No committed event lost across relay crashes
- Duplicates and reordering change nothing
- A timeout after a charge ends without a second charge

## Conditions
- Reconciliation on-call rotation
- Key rotation in production
- Production-sized load test
- Regional failover drill

Note:
Statuses are illustrative for the example. Each condition has an owner and a date in the readiness review.

---

<!-- layout: closing -->
# Durable orders, one charge, honest outcomes
Questions and next steps
