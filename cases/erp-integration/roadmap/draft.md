# Architecture Roadmap: Distributor Order Integration

*From orders keyed by hand to an online store connected to the ERP*

2026-12-05
<a id="sec-context_and_drivers"></a>

# Context and Drivers

The distributor's ERP stays the system of record for inventory and invoices for at least three more years [1]. Three drivers move the order process away from the order desk:

- **An online store** must submit orders in near real time.
- **Two logistics partners** must exchange shipment updates.
- **The ERP's limits** must not reach the customer: the store keeps taking orders when the ERP is down.

The baseline process and the schedule are illustrative [2].

The roadmap is written for the managing director and the finance director: it shows what the business can do at each stable step, what each step costs in disruption, and what must be true before the next one starts. The migration plan holds the engineering detail of each wave.

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

Today the order desk keys orders into the ERP, and shipment updates reach the partners by e-mail. [Figure 1](#fig-today-process) shows the process: every order waits for a person, and the customer learns nothing until the desk replies.

<a id="fig-today-process"></a>

![Today the customer sends an order by e-mail; the order desk keys it into the ERP, which checks stock and invoices; the desk then e-mails the shipment request to the logistics partner, which ships and replies by e-mail.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: Order process today

<a id="sec-target_architecture"></a>

# Target Architecture

In the target, the store submits orders to the order service, which accepts them at once and publishes them through an outbox. The ERP adapter, the only component allowed to call the ERP, writes them within the agreed rate limit; the partner flows on the iPaaS send the shipment [1]. [Figure 2](#fig-target-process) shows the process.

<a id="fig-target-process"></a>

![In the target the customer places the order in the online store; the order service accepts it and writes it with an outbox row; the ERP adapter submits it to the ERP, which checks stock; if the item is in stock the ERP invoices and the partner flow sends the shipment, otherwise the adapter records a back order the store shows to the customer.](draft_files/diagram-2.svg)

Figure 2. Swimlane diagram: Order process in the target

<a id="sec-gap_analysis"></a>

# Gap Analysis

| Area | Baseline | Target | Gap |
| :--- | :--- | :--- | :--- |
| Order entry | Keyed by the order desk | Submitted by the store | Order service, outbox and ERP adapter |
| ERP access | People through the ERP screens | One adapter within a rate limit | Rate limit agreed with the ERP team |
| Partners | E-mail | iPaaS flows | Mappings, credentials and dead-letter path |
| Control | None between systems | Nightly reconciliation | Reconciliation job with an owner per difference |
| Operations | Nobody watches the flow of orders | Alerts on outbox age and adapter rate | Monitoring and an on-call rota |
| Exit | Not considered | Mappings exportable, adapter outside the iPaaS | Exit export exercised |
| People | The desk keys every order | The desk handles exceptions | New desk procedures and training |

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

The change crosses four stable states. Each one can stay in production while the next is built, so if the programme stops after any plateau, the business keeps what it has gained.

| Plateau | Ends | What the business can do | Measure at exit |
| :--- | :--- | :--- | :--- |
| P1 Foundations | 2027-02-26 | Nothing new for customers; the ERP's limits are written down and agreed | Signed rate limit; one mapping promoted |
| P2 Partner flows | 2027-04-09 | Shipment updates reach and leave the partners without e-mail | E-mails for shipment updates: none for two weeks |
| P3 Online orders | 2027-05-28 | The store takes real orders in a parallel period | Reconciliation differences owned the next morning |
| P4 Target | 2027-06-25 | Customers order online at any hour; the desk handles exceptions | Store orders keyed by hand: none |

The plateau end dates follow the migration plan's decision dates [2].

<a id="sec-plateau-p1"></a>

## P1 Foundations

The ERP adapter's rate limit is agreed, and the iPaaS has its environments and a promotion pipeline for mappings. The order desk still keys every order.

<a id="sec-plateau-p2"></a>

## P2 Partner Flows

Both partners exchange shipment updates through the iPaaS, each flow with its own credentials. Shipment e-mails stop.

<a id="sec-plateau-p3"></a>

## P3 Online Orders

The order service, its outbox and the ERP adapter run in production for test orders, and reconciliation compares totals every night.

<a id="sec-plateau-p4"></a>

## P4 Target

After the parallel period the store goes live. The order desk handles exceptions only.

The desk's freed time is not removed as headcount in this roadmap: the head of customer service plans to use it on the orders that still arrive by phone and on customer follow-up. Any change to the desk's size is a separate decision.

<a id="sec-work_packages"></a>

# Work Packages

The tables below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each is active.

<a id="tbl-roadmap-packages"></a>**Table 3.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Agree the ERP adapter rate limit | P1 Foundations | 2027 Q1 | 2027 Q1 | — | ERP team |
| WP-02 — iPaaS environments and mapping promotion | P1 Foundations | 2027 Q1 | 2027 Q1 | — | Integration team |
| WP-03 — Managed partner credentials | P2 Partner flows | 2027 Q1 | 2027 Q1 | WP-02 | Platform team |
| WP-04 — Partner A and partner B flows | P2 Partner flows | 2027 Q1 | 2027 Q2 | WP-03 | Integration team |
| WP-05 — Order service and outbox | P3 Online orders | 2027 Q1 | 2027 Q2 | WP-01 | Order team |
| WP-06 — ERP adapter with anti-corruption layer | P3 Online orders | 2027 Q1 | 2027 Q2 | WP-01 | Order team |
| WP-07 — Nightly reconciliation | P3 Online orders | 2027 Q2 | 2027 Q2 | WP-06 | Finance systems |
| WP-08 — Parallel period and cut-over | P4 Target | 2027 Q2 | 2027 Q2 | WP-05, WP-07 | Integration architecture |
| WP-09 — Outbox and adapter monitoring | P3 Online orders | 2027 Q2 | 2027 Q2 | WP-06 | Order team |
| WP-10 — Order desk moves to exceptions | P4 Target | 2027 Q2 | 2027 Q2 | WP-08 | Customer service |
| WP-11 — Exit export exercise | P4 Target | 2027 Q2 | 2027 Q2 | WP-04 | Integration architecture |

<a id="tbl-roadmap-timeline"></a>**Table 4.** Transition timeline

| ID | 2027 Q1 | 2027 Q2 |
| :--- | :---: | :---: |
| WP-01 | ■ |  |
| WP-02 | ■ |  |
| WP-03 | ■ |  |
| WP-04 | ■ | ■ |
| WP-05 | ■ | ■ |
| WP-06 | ■ | ■ |
| WP-07 |  | ■ |
| WP-08 |  | ■ |
| WP-09 |  | ■ |
| WP-10 |  | ■ |
| WP-11 |  | ■ |

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

- **ERP team:** the rate limit gates every package that calls the ERP.
- **Lock-in:** mappings are specific to the iPaaS; the adapter and the canonical order contract stay outside it [1].
- **Stock accuracy:** stock shown in the store is approximate while orders wait; the ERP's confirmation is final.

| Dependency | Needed by | Owner | If late |
| :--- | :--- | :--- | :--- |
| Rate limit from the ERP team | WP-05, WP-06 | ERP team lead | P3 waits; P2 continues |
| Partner test endpoints | WP-04 | Integration team lead | That partner's flow waits; the other goes live |
| Review conditions closed (AR-01, AR-02, AR-08, AR-09) | P3 go/no-go | Integration team lead, finance director | P3 and P4 move; nothing goes live with an open condition |
| Customer communication ready | P4 | Head of customer service | Go-live waits a week |

<a id="sec-governance"></a>

# Governance

The architecture board reviews each plateau exit: the capability is in production, reconciliation shows no unexplained difference, and the exit plan's export of mappings and interface definitions still works [1].

The board checks the exit against the architecture contract's checkpoints, and the sponsor decides whether the next plateau starts. A plateau whose measure is not met stays in production as it is; the roadmap moves its dates instead of starting the next plateau early. The roadmap is reviewed at each plateau exit and when the ERP replacement is reconsidered, because the canonical order contract may then become the new ERP's interface.

<a id="sec-references"></a>

# References

- Solutions Architecture Handbook, Appendix A.6 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.
