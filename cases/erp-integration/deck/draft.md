# An online store on a three-year-old promise

*Connecting the store and two partners to an ERP that stays the system of record*

Integration architecture · 2026-12-05
# An online store on a three-year-old promise

<sub>ARCHITECTURE BRIEFING · ORDER INTEGRATION</sub>

Connecting the store and two partners to an ERP that stays the system of record

<details>
<summary>Speaker notes</summary>

Three parts: what constrains the design, how orders and partner documents flow, and how the change goes live.

</details>

## What constrains the design

An ERP that cannot change, and a store that cannot wait

<sub>CONSTRAINTS</sub>

## The ERP stays, so its limits must not reach the customer

### The ERP

- System of record for at least three more years
- A nightly export and a vendor message adapter, nothing else

### The new needs

- The store submits orders in near real time
- Two logistics partners exchange shipment updates

### What the company has

- A licensed iPaaS for connectivity and mapping
- An ERP team that agrees a rate limit

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

Appendix A.6 of the handbook. The ERP's interfaces are fixed; everything new is built around them.

</details>

## How orders flow

One door to the ERP

<sub>ORDERS</sub>

## Orders are accepted first and written to the ERP later

<a id="fig-deck-target"></a>

![The online store submits orders to the order service, which keeps them with an outbox in the order store; the ERP adapter reads the outbox and submits the orders to the ERP; reconciliation compares totals between the order store and the ERP.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Order path

<details>
<summary>Speaker notes</summary>

Only the ERP adapter calls the ERP. It writes idempotently with the order identifier and never exceeds the agreed rate, even while draining a backlog.

</details>

## How partner documents flow

One platform for partners

<sub>PARTNERS</sub>

## Partner documents never block each other

<a id="fig-deck-partner-flow"></a>

![The partner flows read reference data from the nightly export, send shipment updates to both logistics partners, and route malformed documents to a dead-letter queue.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Partner shipment flow

<details>
<summary>Speaker notes</summary>

This diagram was drawn in Mermaid (material/partner-flow.mmd) and brought in with docforge diagram import; the positions and technologies were added afterwards.

</details>

## How the change goes live

Four plateaus, a parallel period, and an exit plan

<sub>ROLLOUT</sub>

## Nothing goes live before reconciliation is quiet

### Plateaus

- Foundations: rate limit and mapping pipeline
- Partner flows with their own identities
- Online orders for test traffic
- Target after the parallel period

### Proof before cut-over

- A duplicate leaves one ERP order
- A long ERP outage drains within the limit
- A malformed document reaches the dead-letter path

<details>
<summary>Speaker notes</summary>

The tests are the handbook's verification list for A.6. Dates are illustrative.

</details>

<sub>TRADE-OFFS</sub>

## The iPaaS buys speed and costs some freedom

| Aspect | What we gain | What we accept | How we limit it |
|:--- |:--- |:--- |:--- |
| Delivery | Standard partner connectors | Platform-specific mappings | Mappings in version control |
| Cost | No connectors to build | Pricing grows with volume | Cost per flow reported monthly |
| Exit | One platform to run | Lock-in | Exit plan exercised before go-live |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

The canonical order contract and the ERP adapter stay outside the iPaaS, so leaving it does not touch the order path.

</details>

## What the review asks, and what we ask

Four conditions before go-live, three approvals today

<sub>REVIEW</sub>

## The review approved the design on four conditions

### ERP protected

- Cap the drain rate
- Test a six-hour outage

### No double orders

- Idempotent writes by order identifier
- Duplicate delivery tested

### Owned operations

- An owner for every difference
- Alerts on outbox age and rate

Source: DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Eleven findings in all; these four gate online orders. The architecture contract makes them binding, and the board checks the evidence at the go-live gate. If a condition is open, the go-live date moves, not the condition.

</details>

<sub>DECISION</sub>

## We ask the board for three approvals today

### The plan

- Four plateaus, January to June 2027
- A gate before online orders

### The contract

- Four parties, signed before the first wave
- Conditions binding before go-live

### The exit

- Adapter and order contract outside the iPaaS
- Export exercised before go-live

Source: DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Approving the plan starts the foundations wave: the rate limit with the ERP team and the mapping pipeline. Nothing reaches customers until the online orders gate.

</details>

## The store stays open, the ERP stays in charge

Questions and next steps
