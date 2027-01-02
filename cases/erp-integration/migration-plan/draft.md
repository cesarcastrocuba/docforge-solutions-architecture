# Migration Plan: Distributor Order Integration

*Connecting the online store and two logistics partners to the ERP in three waves*

2026-12-05
<a id="sec-context_and_scope"></a>

# Context and Scope

The distributor's ERP stays the system of record for inventory and invoices for at least three more years [1]. Its only supported interfaces are a nightly flat-file export and a vendor message adapter. The programme connects a new online store, which must submit orders in near real time, and two logistics partners, which must exchange shipment updates. The schedule and its dates are illustrative [2].

In scope: order submission, partner shipment exchange, partner credentials and reconciliation. Out of scope: replacing the ERP, and the ERP's own reports.

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-today) shows the estate today: the ERP, its nightly export and the vendor message adapter, with no real-time path from outside.

<a id="fig-today"></a>

![Today the ERP, its nightly export and the vendor message adapter sit in the distributor's data centre; the integration cloud holds the licensed iPaaS tenant with no partner flows; the logistics partners have no connection.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Order integration today

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| ERP interfaces | Nightly flat-file export and vendor message adapter | No other supported interface [1] |
| Orders | About 400 a day, keyed by the order desk; no online channel | The store needs near real-time submission |
| Partners | E-mail | Two partners need shipment updates |

<a id="sec-target"></a>

# Target

[Figure 2](#fig-target) shows the target. Orders are accepted into the order service's store and published through an outbox, so the store stays available when the ERP is down. The ERP adapter is the only component that calls the ERP; it applies the rate limit agreed with the ERP team. It writes the store's order identifier as the ERP's external document number. The ERP refuses a number it already holds, and the adapter treats that answer as success, so a repeated delivery leaves one order. An order that the ERP rejects, for example because the customer's credit is exhausted, is marked with the reason and goes to the order desk as an exception. The adapter then takes the next order, so one bad order cannot close the only door to the ERP. The desk clears the cause with the customer or finance and releases the order, and the adapter submits it again under the same identifier. If the cause cannot be cleared, the desk cancels the order in the order service and tells the customer. It never keys the order into the ERP, because a keyed order carries no store identifier and reconciliation would not find it.

The iPaaS handles partner connectivity and mapping, with mappings kept in version control and promoted through environments. The dispatch list leaves with the nightly export and reaches the carriers before the morning collection; their status messages come back through the partner flows. Those for store orders go to the order service, where the customer sees them. Those for orders the desk keyed, which are all of them until the store opens, go to a status list on the iPaaS that the desk reads instead of its mailbox. The figure leaves out this return path and the daily load of the store's reference data (products, prices and stock) from the same export. The store works out its availability bands from the stock per product in the last export, less the store orders that the export does not yet hold. The figure is up to a day old and does not show what the desk has sold in the meantime. Reconciliation reads the same export, because the ERP's database is not a supported interface. The ERP team adds one line per store order to it: the order identifier, the amount and the invoice status. Orders keyed by the desk have no store identifier and stay out of that section.

<a id="fig-target"></a>

![In the target, the online store submits orders to the order service, which keeps orders and outbox rows in the order store; the ERP adapter reads the outbox and submits orders through the vendor adapter; the ERP writes the nightly export; reconciliation compares its line per store order with the order store; the iPaaS partner flows read the dispatch list from the export, and exchange shipment updates with both partners, using credentials from a managed store.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Order integration target

Acceptance for a wave means: the workload serves production traffic from the target, its checks pass, and the reconciliation shows no unexplained difference for the parallel period.

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The ERP and its interfaces are retained; the export gains two sections. Partner exchange moves to the licensed iPaaS's standard connectors, and order submission is built new around an outbox and an adapter.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | ERP inventory and invoicing | Retain | 1 | Low | ERP team | System of record for at least three more years | — |
| WL-02 | Nightly flat-file export | Retain | 1 | Low | ERP team | Reference data as today; two new sections: dispatch list and one line per store order | — |
| WL-03 | Vendor message adapter | Retain | 1 | Medium | ERP team | Called only by the ERP adapter | — |
| WL-04 | Partner credentials | Replatform | 2 | Low | Infrastructure team | Managed secret store with one identity per partner flow | — |
| WL-05 | Partner shipment exchange | Repurchase | 2 | Medium | Integration team | iPaaS flows with mappings in version control | WL-02, WL-04 |
| WL-06 | Order submission from the online store | Refactor | 3 | High | Order team | Order service with outbox and ERP adapter | WL-03 |
| WL-07 | Order and invoice reconciliation | Refactor | 3 | Medium | Finance systems | Nightly job reporting each difference with an owner | WL-02, WL-06 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 0 | 0.0% |
| Retain | 3 | 42.9% |
| Rehost | 0 | 0.0% |
| Relocate | 0 | 0.0% |
| Repurchase | 1 | 14.3% |
| Replatform | 1 | 14.3% |
| Refactor | 2 | 28.6% |
| **Total** | **7** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

[Figure 3](#fig-transition) shows the transition: every new item is marked, and the ERP and its two interfaces stay. The only change on the ERP side is two new sections in the nightly export.

<a id="fig-transition"></a>

![The transition view marks the order network, the order service, the order store, the ERP adapter, reconciliation, the partner flows, the credentials store and the online store as new; the ERP and its interfaces stay.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: Order integration transition

Wave 1 agrees the ERP adapter's rate limit with the ERP team and sets up the iPaaS environments and promotion pipeline. In the same wave the ERP team adds the dispatch list and the store order lines to the nightly export, because the partner flows and reconciliation cannot be tested without them. Wave 2 moves the partner credentials and builds the partner flows. Wave 3 is online orders. Its build overlaps the first two waves, from February, because a separate team, the order team, does it; live orders wait for the go/no-go of 16 April. Reconciliation then runs in a parallel period before cut-over.

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — ERP inventory and invoicing; WL-02 — Nightly flat-file export; WL-03 — Vendor message adapter | 3 |
| 2 | WL-04 — Partner credentials; WL-05 — Partner shipment exchange | 2 |
| 3 | WL-06 — Order submission from the online store; WL-07 — Order and invoice reconciliation | 2 |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

Dates are the plan; criteria decide. The four conditions of the architecture review gate the first live order [2].

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Foundations | Programme approved; ERP team available in its change window | Rate limit signed by the ERP team (DEL-01); one mapping promoted from test to production (DEL-02); the two payroll mappings in version control; the nightly export carries both new sections (DEL-08) | 2027-02-26 |
| 2 Partner flows | Wave 1 accepted; partners' test endpoints available | Each partner exchanges shipment updates in production for two weeks with no e-mail; dead-letter path tested with a malformed document; one identity per flow (DEL-03) | 2027-04-09 |
| 3 Online orders | For the build: rate limit proposed by the ERP team. For live orders: waves 1 and 2 accepted; review conditions AR-01, AR-02, AR-08 and AR-09 closed; on-call rota staffed; go/no-go on 2027-04-16 | Four weeks of parallel period with every reconciliation difference explained; six-hour outage drill passed in production-like test; contractors' handover complete (DEL-07); head of customer service signs | 2027-06-25 |

<a id="sec-dependencies"></a>

# Dependencies

- Partner flows depend on the managed credentials store: each partner flow has its own identity.
- Order submission depends on the vendor message adapter and on the rate limit agreed for it.
- Reconciliation depends on order submission: it compares each store order, its amount and its invoice status, between the two systems.
- Partner flows and reconciliation both read the export's new sections. The ERP team delivers them by 26 February (DEL-08); its March change window is the only reserve before the flows must run in production, two weeks ahead of 9 April.
- The ERP team's monthly change window fixes when the export and the vendor adapter's configuration can change; wave dates are set around it.
- Each partner must provide a test endpoint and a named contact for its flow before wave 2 starts.
- Live orders depend on the on-call rota ([On-call](#sec-on_call)), because the store takes orders at any hour.

<a id="sec-parallel_period"></a>

# Parallel Period

For four weeks, from 26 April to 21 May 2027, the online store takes real orders from about 200 invited customers through the order service and the ERP adapter, while the order desk keeps its manual process for everyone else [2]. Nothing is keyed twice: an online order reaches the ERP only through the adapter.

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Orders | Nightly reconciliation: each accepted order against its line in the ERP's export, by identifier and amount | Every night | Every difference explained and owned by the next morning |
| Invoices | Same job: the invoice status on the same line against the status that the adapter stored from the ERP's confirmation | Every night | Same |
| Outbox age | Alert at 15 minutes | Continuously | No alert left unanswered |
| Adapter rate | Measured per minute | Continuously | Never above 20 orders in any minute |
| Confirmations | Store receives the ERP's confirmation | Every order | Within one hour in ERP working hours |
| Rejected orders | Orders the ERP refuses, sent to the order desk with the reason | Every order | With the desk within one working hour; released or cancelled within one working day |

The job lists an order that still waits in the outbox, or is with the order desk, as waiting. After one working day it counts as a difference, with an owner like any other, so no order can wait unseen. An order the desk cancelled leaves the comparison. The desk's own orders do not enter the comparison, so a difference always names one store order.

<a id="sec-on_call"></a>

## On-call

The outbox keeps orders safe when nobody answers, but a stopped adapter delays every confirmation. From the first live order on 26 April, five engineers answer the alerts on outbox age and adapter rate, one week in five each: the three of the integration team, one of whom leads the order team, and two from infrastructure. The order team lead owns the rota, and the two contractors are its second line until they leave on 25 June [2]. The runbook lets the on-call engineer pause and restart the adapter, and says when to wait for the ERP.

<a id="sec-cutover"></a>

# Cutover

Order submission goes live after the parallel period: on 1 June 2027 the online store is announced to every customer, and in the second week the order desk moves to exceptions. The wave is accepted on 25 June. The go-live runbook:

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| 28 May | Go/no-go: parallel period result, open findings, staffing, exit export (DEL-05) | Head of IT | Every difference of the four weeks explained and closed |
| 1 June, 07:00 | Confirm the adapter's rate cap and alerts in production | Order team | Configuration matches the signed rate |
| 08:00 | Announce the store to all customers | Head of customer service | — |
| 08:00–18:00 | Watch outbox age, adapter rate and confirmations hourly | Order team | Within thresholds |
| 2 June, 08:00 | First full reconciliation after go-live | Finance systems | Every difference owned |
| Week 2 | Order desk moves to exceptions only | Head of customer service | Orders keyed by hand: none from the store |

<a id="sec-rollback"></a>

# Rollback

The store keeps accepting orders during a rollback, because orders wait in the order store's outbox. Rolling back means pausing the ERP adapter, fixing the cause and draining the backlog within the rate limit. No order is re-entered by hand.

The pause has a cost the desk must know: while the adapter is stopped, the ERP does not know the waiting orders, so the desk can sell the same stock. The store widens its availability bands, and confirmations wait. After four working hours, the head of customer service tells the customers affected.

| Wave | What is rolled back | How | Data effect |
| :--- | :--- | :--- | :--- |
| 1 | Promotion pipeline | Mappings stay in the tenant as today | None |
| 2 | A partner flow | Switch the partner back to e-mail for that flow; the other flow runs | Updates sent by e-mail in the gap are entered by hand once |
| 3, before announcement | Online orders | Close the store's order button; the outbox drains | None: accepted orders still reach the ERP |
| 3, after announcement | The adapter | Pause the adapter; the store keeps accepting; fix and drain within the rate | None |

There is no rollback to the order desk keying store orders: once a customer has ordered online, the order belongs to the order service, and the fix is forward.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

Tests cover duplicate delivery to the adapter, an ERP outage of several hours followed by a controlled drain within the rate limit, a mapping change promoted through environments, and a partner sending a malformed document to the dead-letter path [1]. Reconciliation runs in the parallel period before cut-over.

| Test | Wave | Pass condition |
| :--- | :--- | :--- |
| Duplicate delivery | 3 | One ERP order per order identifier |
| Six-hour ERP outage and drain | 3 | About 300 orders reach the ERP in about 15 minutes; never above 20 in any minute [2] |
| Order rejected by the ERP | 3 | It reaches the order desk with its reason; the next order is written; once released, it is in the ERP once, under the same identifier |
| Order left waiting | 3 | After one working day the reconciliation reports it as a difference |
| Mapping promotion | 1 | Change reaches production only through test |
| Malformed partner document | 2 | Dead-letter path, owner alerted |
| Acknowledgment at three times today's peak | 3 | Within two seconds, without the ERP |
| Exit export | 3 | Mappings and interface definitions exported and readable outside the iPaaS |

<a id="sec-decommissioning"></a>

# Decommissioning

Nothing in the ERP is retired. The nightly export stays in use for reference data, whose daily freshness has been accepted by the business [1], and now carries the store's order lines and the dispatch list too. What ends is the exchange of shipment updates by e-mail; its mailboxes are kept read-only for one year, then closed. Store orders are never keyed by hand. From week 2 after go-live the desk handles their exceptions, and it still keys the orders that arrive by phone, e-mail or form.

<a id="sec-risks"></a>

# Risks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Platform-specific mappings deepen lock-in | Medium | The ERP adapter and the canonical order contract stay outside the iPaaS |
| Per-transaction pricing grows with volume | Medium | Track iPaaS cost per flow each month; model three years' volume (AR-10) |
| Stock figures are approximate while orders wait | Medium | The store shows availability bands; the ERP's confirmation is final |
| An ERP outage builds a backlog | High | Drain within the agreed rate limit, tested before cut-over |
| The export's new sections miss the ERP team's change window | High | Due a month before the partner flows go to production; the March window is the reserve; if that is missed too, waves 2 and 3 move |
| A partner is late with its test endpoint | Medium | Partner flows are independent; one can go live without the other |
| Reconciliation differences nobody owns | High | Ownership table signed before live orders start (AR-08) |
| The two contractors leave, and with them most of what is known about the order path | High | Every change reviewed by the order team lead, who stays; handover to the integration team by 18 June, proved by a release and an outage drill run without the contractors (DEL-07) |

<a id="sec-communication"></a>

# Communication

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Board | Wave, open risks and findings, next gate | At each gate, and a monthly note | Head of IT |
| ERP team | Planned load and every change to the adapter's rate | Before each change window | Order team |
| Logistics partners | Test and go-live dates for their flow; contact for failures | Six weeks before wave 2 | Integration team |
| Order desk | What changes in their work, week by week | Before each wave, and at go-live | Head of customer service |
| About 200 invited customers | How to order, what the bands mean, whom to call | Two weeks before 26 April, once the go/no-go date is confirmed | Head of customer service |
| All customers | The online store, availability bands, confirmations | At go-live | Head of customer service |

<a id="sec-exit_plan"></a>

# Exit Plan

The exit plan is exercised by exporting all mappings and interface definitions [1]; the export is kept with the programme records.

| Element | Content |
| :--- | :--- |
| Kept outside the iPaaS | The ERP adapter and the canonical order contract |
| Exported | Every mapping, partner interface definition and flow configuration, from version control and the tenant |
| Exercised | Once before go-live, then yearly: the export is read outside the iPaaS and one mapping is rebuilt on another tool |
| Trigger to use it | iPaaS cost above the renegotiation threshold, or the platform withdrawn |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.
