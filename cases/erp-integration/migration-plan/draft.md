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

![Today the ERP, its nightly export and the vendor message adapter sit in the distributor's data centre; the integration cloud holds the licensed iPaaS tenant with no flows; the logistics partners have no connection.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Order integration today

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| ERP interfaces | Nightly flat-file export and vendor message adapter | No other supported interface [1] |
| Orders | No online channel | The store needs near real-time submission |
| Partners | No integration | Two partners need shipment updates |

<a id="sec-target"></a>

# Target

[Figure 2](#fig-target) shows the target. Orders are accepted into the order service's store and published through an outbox, so the store stays available when the ERP is down. The ERP adapter is the only component that calls the ERP; it applies the rate limit agreed with the ERP team and writes idempotently using the order identifier. The iPaaS handles partner connectivity and mapping, with mappings kept in version control and promoted through environments.

<a id="fig-target"></a>

![In the target, the online store submits orders to the order service, which keeps orders and outbox rows in the order store; the ERP adapter reads the outbox and submits orders through the vendor adapter; reconciliation compares totals between the order store and the ERP; the iPaaS partner flows read the nightly export and exchange shipment updates with both partners, using credentials from a managed store.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Order integration target

Acceptance for a wave means: the workload serves production traffic from the target, its checks pass, and the reconciliation shows no unexplained difference for the parallel period.

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The ERP and its interfaces are retained. Partner exchange moves to the licensed iPaaS's standard connectors, and order submission is built new around an outbox and an adapter.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | ERP inventory and invoicing | Retain | 1 | Low | ERP team | System of record for at least three more years | — |
| WL-02 | Nightly flat-file export | Retain | 1 | Low | ERP team | Reference data only; partner files retired | — |
| WL-03 | Vendor message adapter | Retain | 1 | Medium | ERP team | Called only by the ERP adapter | — |
| WL-04 | Partner credentials | Replatform | 2 | Low | Platform team | Managed secret store with one identity per partner flow | — |
| WL-05 | Partner shipment exchange | Repurchase | 2 | Medium | Integration team | iPaaS flows with mappings in version control | WL-04 |
| WL-06 | Order submission from the online store | Refactor | 3 | High | Order team | Order service with outbox and ERP adapter | WL-03 |
| WL-07 | Order and invoice reconciliation | Refactor | 3 | Medium | Finance systems | Nightly job reporting each difference with an owner | WL-06 |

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

[Figure 3](#fig-transition) shows the transition: every new item is marked, and the existing ERP interfaces stay as they are.

<a id="fig-transition"></a>

![The transition view marks the order network, the order service, the order store, the ERP adapter, reconciliation, the partner flows, the credentials store and the online store as new; the ERP and its interfaces stay.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: Order integration transition

Wave 1 agrees the ERP adapter's rate limit with the ERP team and sets up the iPaaS environments and promotion pipeline. Wave 2 moves the partner credentials and builds the partner flows. Wave 3 builds order submission and runs reconciliation in a parallel period before cut-over.

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — ERP inventory and invoicing; WL-02 — Nightly flat-file export; WL-03 — Vendor message adapter | 3 |
| 2 | WL-04 — Partner credentials; WL-05 — Partner shipment exchange | 2 |
| 3 | WL-06 — Order submission from the online store; WL-07 — Order and invoice reconciliation | 2 |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

Dates are the plan; criteria decide. The four conditions of the architecture review gate wave 3 [2].

| Wave | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- |
| 1 Foundations | Programme approved; ERP team available in its change window | Rate limit signed by the ERP team (DEL-01); one mapping promoted from test to production (DEL-02); the two payroll mappings in version control | 2027-02-26 |
| 2 Partner flows | Wave 1 accepted; partners' test endpoints available | Each partner exchanges shipment updates in production for two weeks with no e-mail; dead-letter path tested with a malformed document; one identity per flow (DEL-03) | 2027-04-09 |
| 3 Online orders | Wave 2 accepted; review conditions AR-01, AR-02, AR-08 and AR-09 closed; go/no-go on 2027-04-16 | Four weeks of parallel period with every reconciliation difference explained; six-hour outage drill passed in production-like test; head of customer service signs | 2027-06-25 |

<a id="sec-dependencies"></a>

# Dependencies

- Partner flows depend on the managed credentials store: each partner flow has its own identity.
- Order submission depends on the vendor message adapter and on the rate limit agreed for it.
- Reconciliation depends on order submission: it compares order and invoice totals between the two systems.
- The ERP team's monthly change window fixes when the vendor adapter's configuration can change; wave dates are set around it.
- Each partner must provide a test endpoint and a named contact for its flow before wave 2 starts.

<a id="sec-parallel_period"></a>

# Parallel Period

For four weeks the online store takes real orders through the order service and the ERP adapter, while the order desk keeps its manual process for every other channel [2]. Nothing is keyed twice: an online order reaches the ERP only through the adapter.

| Check | How | When | Pass condition |
| :--- | :--- | :--- | :--- |
| Order totals | Nightly reconciliation: order store against ERP, by count and value | Every night | Every difference explained and owned by the next morning |
| Invoice totals | Same job, invoices raised against orders accepted | Every night | Same |
| Outbox age | Alert at 15 minutes | Continuously | No alert left unanswered |
| Adapter rate | Measured per minute | Continuously | Never above 20 orders per second |
| Confirmations | Store receives the ERP's confirmation | Every order | Within one hour in ERP working hours |

<a id="sec-cutover"></a>

# Cutover

Order submission goes live after the parallel period: the online store is then announced to every customer, and the order desk moves to exceptions. The go-live runbook:

| Time | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| Day −2 | Go/no-go: parallel period result, open findings, staffing | Programme manager | Reconciliation clean for four weeks |
| Day 0, 07:00 | Confirm the adapter's rate cap and alerts in production | Order team | Configuration matches the signed rate |
| 08:00 | Announce the store to all customers | Head of customer service | — |
| 08:00–18:00 | Watch outbox age, adapter rate and confirmations hourly | Order team | Within thresholds |
| Day 1, 08:00 | First full reconciliation after go-live | Finance systems | Every difference owned |
| Week 2 | Order desk moves to exceptions only | Head of customer service | Orders keyed by hand: none from the store |

<a id="sec-rollback"></a>

# Rollback

The store keeps accepting orders during a rollback, because orders wait in the order store's outbox. Rolling back means pausing the ERP adapter, fixing the cause and draining the backlog within the rate limit. No order is re-entered by hand.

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
| Six-hour ERP outage and drain | 3 | Every order reaches the ERP; rate never above the cap [2] |
| Mapping promotion | 1 | Change reaches production only through test |
| Malformed partner document | 2 | Dead-letter path, owner alerted |
| Acknowledgment at three times today's peak | 3 | Within two seconds, without the ERP |
| Exit export | 3 | Mappings and interface definitions exported and readable outside the iPaaS |

<a id="sec-decommissioning"></a>

# Decommissioning

Partner files from the nightly export stop once both partner flows are accepted. The export itself stays in use for reference data, whose daily freshness has been accepted by the business [1]. The e-mail mailboxes used for shipment updates are kept read-only for one year, then closed. The order desk's manual keying of store orders ends in week 2 after go-live; the desk keeps the exceptions the reconciliation raises and the channels that are not online.

<a id="sec-risks"></a>

# Risks

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Platform-specific mappings deepen lock-in | Medium | The ERP adapter and the canonical order contract stay outside the iPaaS |
| Per-transaction pricing grows with volume | Medium | Track iPaaS cost per flow each month; model three years' volume (AR-10) |
| Stock figures are approximate while orders wait | Medium | The store shows availability bands; the ERP's confirmation is final |
| An ERP outage builds a backlog | High | Drain within the agreed rate limit, tested before cut-over |
| A partner is late with its test endpoint | Medium | Partner flows are independent; one can go live without the other |
| Reconciliation differences nobody owns | High | Ownership table signed before wave 3 (AR-08) |

<a id="sec-communication"></a>

# Communication

| Audience | What they hear | When | Owner |
| :--- | :--- | :--- | :--- |
| Programme board | Wave, open risks and findings, next gate | Weekly | Programme manager |
| ERP team | Planned load and every change to the adapter's rate | Before each change window | Order team |
| Logistics partners | Test and go-live dates for their flow; contact for failures | Six weeks before wave 2 | Integration team |
| Order desk | What changes in their work, week by week | Before each wave, and at go-live | Head of customer service |
| Customers | The online store, availability bands, confirmations | At go-live | Head of customer service |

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

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.
