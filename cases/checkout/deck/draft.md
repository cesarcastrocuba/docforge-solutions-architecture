# Checkout that never loses an order or charges twice

*Resilient checkout with external payment: design, decisions and launch readiness*

Checkout architecture · 2026-10-06
# Checkout that never loses an order or charges twice

<sub>ARCHITECTURE REVIEW · CHECKOUT</sub>

Design, decisions and launch readiness of the reference checkout

<details>
<summary>Speaker notes</summary>

Three parts: what the checkout must guarantee, the two decisions that make it possible, and whether it is ready to launch.

</details>

<sub>WHY NOW</sub>

## Black Friday 2025 cost us refunds, complaints and lost orders

### What happened

- Provider degraded for 40 minutes
- Customers retried slow checkouts
- About 1,900 double-charge complaints

### What it cost

- Three people, two weeks of refunds
- Orders charged but never shipped
- Failures found by customers first

### What must change

- The provider leaves the customer's wait
- Order and event are written together
- A retry never charges twice

Source: DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The incident figures are illustrative assumptions of the case (see assumptions.yaml), sized to show the failure modes the handbook describes. The commerce suite's contract also ends in July 2027, so this Black Friday week is the only one left to prove the new checkout while the suite can still take the traffic back.

</details>

## What the checkout must guarantee

The requirements that shape every part of the design

<sub>REQUIREMENTS</sub>

## Four requirements drive the design

### Peak load

- 500 order submissions per second at peak
- p99 acknowledgment within 2 seconds

### Durability

- An acknowledged order is never lost
- A broker outage loses no committed event

### No double charge

- One `payment_attempt_id` per attempt
- Sent to the provider as the idempotency key

### Honest outcomes

- A timeout is not a decline
- Unknown outcomes are reconciled, never retried blindly

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.1: Reference design, resilient checkout with external payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

These are the handbook's illustrative requirements for the reference design (Appendix A.1), in priority order: durability first, then no double charge, then latency. When they conflict, the platform sheds load rather than acknowledge an order it cannot store.

</details>

## How the checkout is built

Acceptance first, payment after

<sub>DESIGN</sub>

## Payment runs after the order is acknowledged

<a id="fig-deck-containers"></a>

![The checkout API sends orders to the Order service, which stores them with an outbox; a relay publishes to the broker, which feeds Inventory, Payments and Notification; Payments calls the external provider.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Checkout platform

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.1: Reference design, resilient checkout with external payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

The order and its OrderAccepted outbox row commit in one transaction. Everything to the right of the broker happens after the customer has an order id. The acknowledgment depends only on the API and the order database; the provider, inventory and notification can be slow or down without breaking the 2-second budget. Every consumer keeps an inbox, so duplicate delivery is harmless.

</details>

## Two decisions

Why events leave through an outbox, and why payment waits

<sub>OUTBOX DECISION</sub>

## A transactional outbox publishes every committed order

| Criterion | Commit, then publish | Outbox with polling relay | Outbox with change data capture |
|:--- |:--- |:--- |:--- |
| Event lost on a crash | Possible | Never | Never |
| New platform component | None | None | Capture pipeline |
| Cost at very high volume | Low | Polling load | Low |
| Verdict | Rejected | Chosen | Review trigger |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.5: Architecture decision record, example*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

Commit-then-publish is how the suite works today, and it is how order events were lost at the last peak. The outbox is reviewed after 90 days of production telemetry, or when outbox age keeps exceeding its objective; then change data capture is reconsidered.

</details>

<sub>PAYMENT DECISION</sub>

## An orchestrated workflow keeps the provider off the critical path

| Criterion | Payment in the request | Choreography | Orchestrated workflow |
|:--- |:--- |:--- |:--- |
| Acknowledgment during provider trouble | Misses the budget | Holds the budget | Holds the budget |
| Where compensation lives | One request | Spread over three services | One workflow |
| Customer sees | A final answer | PAYMENT_PENDING | PAYMENT_PENDING |
| Verdict | Rejected | Rejected | Chosen |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.1: Reference design, resilient checkout with external payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

Two-phase commit was also considered and rejected: the provider offers no prepare phase. Choreography meets the latency goal but spreads compensation logic over Inventory, Payments and the Order service, and nobody can say where an order is stuck. The decision reverses if the product stops accepting a pending payment state.

</details>

## Ready to launch?

The verification plan, item by item

<sub>READINESS</sub>

## Go with conditions: the invariants hold, operations lag

### Proven

- No event lost across relay crashes
- Broker outage at peak: no order lost
- Timeout after a charge: one charge

### Conditions

- Reconciliation on-call rotation
- Certificate rotation, backup key
- One-hour load test at peak
- Regional failover drill

Source: DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Statuses are illustrative for the example. The go/no-go rule was agreed before the review: any high-risk item open at launch without evidence is a no-go. Each condition has an owner and a date; the panel checks them on 16 October. Launch on 19 October is staged behind a feature flag: internal orders, then 5%, 50% and 100% of customers over 14 days.

</details>

<sub>DECISION</sub>

## We ask you to endorse three things today

### The pending state

- Customers may see "payment pending"
- Customer service owns the wording

### Reconciliation

- Staff its on-call rotation
- Agree a manual path with the provider

### The staged launch

- Four steps over 14 days
- Rollback by feature flag at each step

Source: DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

These are the decisions that belong to leadership, not to the engineering teams. Without the pending state, ADR-022 is reversed and the acknowledgment target cannot hold during provider trouble. Without the rotation, condition OE-02 stays open and the launch moves a week.

</details>

## Durable orders, one charge, honest outcomes

Questions and next steps
