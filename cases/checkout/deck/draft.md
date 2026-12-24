---
title: "Checkout that never loses an order or charges twice"
subtitle: "Resilient checkout with external payment: design, decisions and launch readiness"
author: "Checkout architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-10-06"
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

<!-- layout: cards -->
Kicker: Why now
# Black Friday 2025 cost us refunds, complaints and lost orders

## What happened
- Provider degraded for 40 minutes [@checkout-assumptions]
- Customers retried slow checkouts
- About 1,900 double-charge complaints [@checkout-assumptions]

## What it cost
- Three people, two weeks of refunds
- Orders charged but never shipped
- Failures found by customers first

## What must change
- The provider leaves the customer's wait
- Order and event are written together
- A retry never charges twice

Source: [@checkout-assumptions]

Note:
The incident figures are illustrative assumptions of the case (see assumptions.yaml), sized to show the failure modes the handbook describes. The commerce suite's contract also ends in July 2027, so this Black Friday week is the only one left to prove the new checkout while the suite can still take the traffic back.

---

<!-- layout: section -->
# What the checkout must guarantee
The requirements that shape every part of the design

---

<!-- layout: cards -->
Kicker: Requirements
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
These are the handbook's illustrative requirements for the reference design (Appendix A.1), in priority order: durability first, then no double charge, then latency. When they conflict, the platform sheds load rather than acknowledge an order it cannot store.

---

<!-- layout: section -->
# How the checkout is built
Acceptance first, payment after

---

<!-- layout: content -->
Kicker: Design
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

Source: [@checkout-handbook-a1]

Note:
The order and its OrderAccepted outbox row commit in one transaction. Everything to the right of the broker happens after the customer has an order id. The acknowledgment depends only on the API and the order database; the provider, inventory and notification can be slow or down without breaking the 2-second budget [@checkout-handbook-a1]. Every consumer keeps an inbox, so duplicate delivery is harmless.

---

<!-- layout: section -->
# Two decisions
Why events leave through an outbox, and why payment waits

---

<!-- layout: comparison -->
Kicker: Outbox decision
# A transactional outbox publishes every committed order

| Criterion | Commit, then publish | Outbox with polling relay | Outbox with change data capture |
| :--- | :--- | :--- | :--- |
| Event lost on a crash | Possible | Never | Never |
| New platform component | None | None | Capture pipeline |
| Cost at very high volume | Low | Polling load | Low |
| Verdict {.highlight} | Rejected | Chosen | Review trigger |

Source: [@checkout-handbook-a5]

Note:
Commit-then-publish is how the suite works today, and it is how order events were lost at the last peak. The outbox is reviewed after 90 days of production telemetry, or when outbox age keeps exceeding its objective; then change data capture is reconsidered.

---

<!-- layout: comparison -->
Kicker: Payment decision
# An orchestrated workflow keeps the provider off the critical path

| Criterion | Payment in the request | Choreography | Orchestrated workflow |
| :--- | :--- | :--- | :--- |
| Acknowledgment during provider trouble | Misses the budget | Holds the budget | Holds the budget |
| Where compensation lives | One request | Spread over three services | One workflow |
| Customer sees | A final answer | PAYMENT_PENDING | PAYMENT_PENDING |
| Verdict {.highlight} | Rejected | Rejected | Chosen |

Source: [@checkout-handbook-a1]

Note:
Two-phase commit was also considered and rejected: the provider offers no prepare phase. Choreography meets the latency goal but spreads compensation logic over Inventory, Payments and the Order service, and nobody can say where an order is stuck. The decision reverses if the product stops accepting a pending payment state.

---

<!-- layout: section -->
# Ready to launch?
The verification plan, item by item

---

<!-- layout: cards -->
Kicker: Readiness
# Go with conditions: the invariants hold, operations lag

## Proven
- No event lost across relay crashes
- Broker outage at peak: no order lost
- Timeout after a charge: one charge

## Conditions
- Reconciliation on-call rotation
- Certificate rotation, backup key
- One-hour load test at peak
- Regional failover drill

Source: [@checkout-assumptions]

Note:
Statuses are illustrative for the example. The go/no-go rule was agreed before the review: any high-risk item open at launch without evidence is a no-go. Each condition has an owner and a date; the panel checks them on 16 October [@checkout-assumptions]. Launch on 19 October is staged behind a feature flag: internal orders, then 5%, 50% and 100% of customers over 14 days [@checkout-assumptions].

---

<!-- layout: cards -->
Kicker: Decision
# We ask you to endorse three things today

## The pending state
- Customers may see "payment pending"
- Customer service owns the wording

## Reconciliation
- Staff its on-call rotation
- Agree a manual path with the provider

## The staged launch
- Four steps over 14 days [@checkout-assumptions]
- Rollback by feature flag at each step

Source: [@checkout-assumptions]

Note:
These are the decisions that belong to leadership, not to the engineering teams. Without the pending state, ADR-022 is reversed and the acknowledgment target cannot hold during provider trouble. Without the rotation, condition OE-02 stays open and the launch moves a week.

---

<!-- layout: closing -->
# Durable orders, one charge, honest outcomes
Questions and next steps
