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

![Today the customer sends an order by e-mail; the order desk keys it into the ERP, which checks stock and invoices; if the item is missing the customer is told by e-mail, otherwise the desk e-mails the shipment request to the logistics partner, which ships and replies by e-mail.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: Order process today

<a id="sec-target_architecture"></a>

# Target Architecture

In the target, the store submits orders to the order service, which accepts them at once and publishes them through an outbox. The ERP adapter, the only component allowed to call the ERP, writes them within the agreed rate limit; the partner flows on the iPaaS send the carriers each night's dispatch list [1]. [Figure 2](#fig-target-process) shows the process.

<a id="fig-target-process"></a>

![In the target the customer places the order in the online store; the order service accepts it and writes it with an outbox row; the ERP adapter submits it to the ERP, which checks stock; if the item is in stock the ERP invoices and the partner flow sends the dispatch list that night, otherwise the adapter records a back order the store shows to the customer.](draft_files/diagram-2.svg)

Figure 2. Swimlane diagram: Order process in the target

<a id="sec-gap_analysis"></a>

# Gap Analysis

| Area | Baseline | Target | Gap |
| :--- | :--- | :--- | :--- |
| Order entry | Keyed by the order desk | Submitted by the store | Order service, outbox and ERP adapter |
| ERP access | People through the ERP screens | One adapter within a rate limit | Rate limit agreed with the ERP team |
| Partners | E-mail | iPaaS flows | Mappings, credentials and dead-letter path |
| ERP export | Reference data only | Also the dispatch list and one line per store order | Two sections added by the ERP team |
| Control | None between systems | Nightly reconciliation | Reconciliation job with an owner per difference |
| Operations | Nobody watches the flow of orders | Alerts on outbox age and adapter rate | Monitoring and an on-call rota of five engineers |
| Exit | Not considered | Mappings exportable, adapter outside the iPaaS | Exit export exercised |
| People | The desk keys every order | The desk handles exceptions | New desk procedures and training |

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

The change crosses four stable states. Each one can stay in production while the next is built, so if the programme stops after any plateau, the business keeps what it has gained.

| Plateau | Ends | What the business can do | Measure at exit |
| :--- | :--- | :--- | :--- |
| P1 Foundations | 2027-02-26 | Nothing new for customers; the ERP's limits are written down and agreed | Signed rate limit; one mapping promoted; the export carries both new sections |
| P2 Partner flows | 2027-04-09 | Shipment updates reach and leave the partners without e-mail | E-mails for shipment updates: none for two weeks |
| P3 Online orders | 2027-05-28 | The store takes real orders from about 200 invited customers | Reconciliation differences owned the next morning |
| P4 Target | 2027-06-25 | Customers order online at any hour; the desk handles exceptions | Store orders keyed by hand: none |

The plateau end dates follow the migration plan's decision dates [2].

<a id="sec-plateau-p1"></a>

## P1 Foundations

The ERP adapter's rate limit is agreed, and the iPaaS has its environments and a promotion pipeline for mappings. The ERP team adds the dispatch list and the store order lines to the nightly export, which P2 and P3 both read. The order desk still keys every order.

<a id="sec-plateau-p2"></a>

## P2 Partner Flows

Both partners exchange shipment updates through the iPaaS, each flow with its own credentials. Shipment e-mails stop: the desk reads the carriers' status messages in one list, and from P3 the store's customers see theirs online.

<a id="sec-plateau-p3"></a>

## P3 Online Orders

The order service, its outbox and the ERP adapter run in production with real orders from about 200 invited customers, for four weeks from 26 April, and reconciliation compares each store order with the ERP every night. Five engineers share the on-call rota, because the store is open at any hour. The exit export is exercised in the same weeks. The plateau closes on 28 May, a week after the parallel period, so that its last differences are explained first. The build starts in the first quarter, beside P1 and P2, and includes reconciliation and monitoring, because both must be proved by 9 April; the go/no-go of 16 April decides when the first live order may enter.

<a id="sec-plateau-p4"></a>

## P4 Target

On 1 June 2027 the store is announced to every customer. From the second week the order desk handles exceptions only. The two contractors of the order team leave when the plateau is accepted, on 25 June, so they hand the order path to the integration team by 18 June [2].

The desk's freed time is not removed as headcount in this roadmap: the head of customer service plans to use it on the orders that still arrive by phone and on customer follow-up. Any change to the desk's size is a separate decision.

<a id="sec-work_packages"></a>

# Work Packages

The tables below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each is active.

<a id="tbl-roadmap-packages"></a>**Table 3.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Agree the ERP adapter rate limit | P1 Foundations | 2027 Q1 | 2027 Q1 | — | ERP team |
| WP-02 — iPaaS environments and mapping promotion | P1 Foundations | 2027 Q1 | 2027 Q1 | — | Integration team |
| WP-03 — Managed partner credentials | P2 Partner flows | 2027 Q1 | 2027 Q1 | WP-02 | Infrastructure team |
| WP-04 — Partner A and partner B flows | P2 Partner flows | 2027 Q1 | 2027 Q2 | WP-03, WP-14 | Integration team |
| WP-05 — Order service and outbox | P3 Online orders | 2027 Q1 | 2027 Q2 | WP-01 | Order team |
| WP-06 — ERP adapter with anti-corruption layer | P3 Online orders | 2027 Q1 | 2027 Q2 | WP-01 | Order team |
| WP-07 — Nightly reconciliation | P3 Online orders | 2027 Q1 | 2027 Q2 | WP-14 | Finance systems |
| WP-09 — Outbox and adapter monitoring with on-call rota | P3 Online orders | 2027 Q1 | 2027 Q2 | WP-01 | Order team |
| WP-14 — Dispatch list and store order lines in the nightly export | P1 Foundations | 2027 Q1 | 2027 Q1 | — | ERP team |
| WP-08 — Parallel period with invited customers | P3 Online orders | 2027 Q2 | 2027 Q2 | WP-04, WP-05, WP-06, WP-07, WP-09 | Integration architecture |
| WP-10 — Order desk moves to exceptions | P4 Target | 2027 Q2 | 2027 Q2 | WP-12 | Customer service |
| WP-11 — Exit export exercise | P3 Online orders | 2027 Q2 | 2027 Q2 | WP-04 | Integration team |
| WP-12 — Store announced to every customer | P4 Target | 2027 Q2 | 2027 Q2 | WP-08, WP-11 | Customer service |
| WP-13 — Order path handed over to the integration team | P4 Target | 2027 Q2 | 2027 Q2 | WP-12 | Order team |

<a id="tbl-roadmap-timeline"></a>**Table 4.** Transition timeline

| ID | 2027 Q1 | 2027 Q2 |
| :--- | :---: | :---: |
| WP-01 | ■ |  |
| WP-02 | ■ |  |
| WP-03 | ■ |  |
| WP-04 | ■ | ■ |
| WP-05 | ■ | ■ |
| WP-06 | ■ | ■ |
| WP-07 | ■ | ■ |
| WP-09 | ■ | ■ |
| WP-14 | ■ |  |
| WP-08 |  | ■ |
| WP-10 |  | ■ |
| WP-11 |  | ■ |
| WP-12 |  | ■ |
| WP-13 |  | ■ |

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

- **ERP team:** the rate limit gates every package that calls the ERP, and the new export sections gate the partner flows and reconciliation. Both fall in the first quarter, on a team of four with one change window a month.
- **Lock-in:** mappings are specific to the iPaaS; the adapter and the canonical order contract stay outside it [1].
- **Stock accuracy:** stock shown in the store is approximate while orders wait; the ERP's confirmation is final.

| Dependency | Needed by | Owner | If late |
| :--- | :--- | :--- | :--- |
| Rate limit from the ERP team | WP-05, WP-06, WP-09 | ERP team lead | P3 waits; P2 continues |
| New export sections from the ERP team | WP-04, WP-07 | ERP team lead | The March change window is the reserve; after it, P2 and P3 move |
| Partner test endpoints | WP-04 | Integration team lead | That partner's flow waits; the other goes live |
| Review conditions closed (AR-01, AR-02, AR-08, AR-09) | WP-08 | Order team lead, finance director | P3 and P4 move; nothing goes live with an open condition |
| Customer communication ready | WP-12 | Head of customer service | Go-live waits a week |
| Contractors available until the handover | WP-13 | Order team lead | The handover moves forward; P4 is not accepted without it |

<a id="sec-governance"></a>

# Governance

The architecture board reviews each plateau exit: the capability is in production, reconciliation shows no unexplained difference, and the exit plan's export of mappings and interface definitions still works [1].

The board checks the exit against the architecture contract's checkpoints, and the sponsor decides whether the next plateau starts. A plateau whose measure is not met stays in production as it is; the roadmap moves its dates instead of starting the next plateau early. The roadmap is reviewed at each plateau exit and when the ERP replacement is reconsidered, because the canonical order contract may then become the new ERP's interface.

<a id="sec-references"></a>

# References

- Solutions Architecture Handbook, Appendix A.6 [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.
