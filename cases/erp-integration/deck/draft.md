# An online store in front of an eleven-year-old ERP

*Connecting the store and two partners to an ERP that stays the system of record*

Integration architecture · 2026-12-09
# An online store in front of an eleven-year-old ERP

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

Appendix A.6 of the handbook. The ERP's interfaces are fixed; everything new is built around them.

</details>

## How orders flow

One door to the ERP

<sub>ORDERS</sub>

## Orders are accepted first and written to the ERP later

<a id="fig-deck-target"></a>

![The online store submits orders to the order service, which keeps them with an outbox in the order store; the ERP adapter reads the outbox and submits the orders to the ERP; every night the ERP's export gives reconciliation one line per store order to compare with the order store.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Order path

Source: DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Only the ERP adapter calls the ERP. The ERP accepts each order identifier once, so a repeat has no effect. The adapter never sends more than 20 orders in any minute: after a six-hour outage about 300 orders wait, and they are in the ERP a quarter of an hour later. Reconciliation compares order by order, so a difference names the order and its owner can act on it the next morning.

</details>

## How partner documents flow

One platform for partners

<sub>PARTNERS</sub>

## Partner documents never block each other

<a id="fig-deck-partner-flow"></a>

![The partner flows read the dispatch list from the nightly export, send shipment updates to both logistics partners, and route malformed documents to a dead-letter queue.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Partner shipment flow

<details>
<summary>Speaker notes</summary>

Each carrier has its own flow and its own credential, so a fault or a leaked credential at one carrier leaves the other running. A document the platform cannot read waits in the dead-letter queue, where a named owner repairs it, and the next document goes through. The carriers' status messages come back by the same flows; the figure shows only the way out. Today the same error comes to light when a customer calls about a missing delivery.

</details>

## How the change goes live

Four plateaus, a parallel period, and an exit plan

<sub>ROLLOUT</sub>

## The store opens to everyone after four clean weeks

### Plateaus

- Foundations: rate limit, mapping pipeline, ERP export
- Partner flows with their own identities
- Online orders for 200 invited customers
- Every customer from 1 June 2027

### Proof before cut-over

- A duplicate leaves one ERP order
- A long ERP outage drains within the limit
- A malformed document reaches the dead-letter path

Source: DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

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
- Alerts and a rota of five

Source: DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Eleven findings in all; these four gate online orders. The architecture contract makes them binding on the order team and the finance director, and the review board checks the evidence on 16 April. The first live order waits until all four are closed. Five engineers share the on-call rota, because the store is open at any hour. The two contractors who build the order path hand it to the integration team by 18 June, a week before they leave.

</details>

<sub>DECISION</sub>

## We ask the board for three approvals today

### The plan

- Four plateaus, January to June 2027
- Within the budget approved in September

### The contract

- Six parties, signed before the first wave
- Conditions binding before go-live

### The exit

- Adapter and order contract outside the iPaaS
- Export exercised before go-live

Source: DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The plan asks for no new money: the board approved the budget with the store in September 2026. One running cost is still open, the integration platform at three years' volume; it is priced by 30 April. Approving the plan starts the foundations wave: the rate limit and the two new export sections with the ERP team, and the mapping pipeline. Nothing reaches customers until the online orders gate.

</details>

## Next: sign the contract, start the foundations

The first wave starts on 11 January 2027
