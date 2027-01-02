# Legacy ERP integration through an integration platform

This is the brief the client hands to the solutions architect in October 2026. Requirements marked
*(handbook A.6)* come from the source case; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Kestrel Industrial Supply distributes fasteners, bearings, tools and safety
equipment to about 9,000 business customers, mostly small manufacturers and
maintenance contractors, from two warehouses *(assumed)*. Revenue is about
EUR 180 million a year, from about 400 orders and 1,100 order lines a day *(assumed)*. Most
customers order by phone, e-mail or a PDF form, and an order desk of fourteen
people keys every order into the ERP by hand *(assumed)*.

The ERP is an on-premises system the company has run for eleven years. It is the
system of record for inventory, prices and invoices, and it will stay so for at
least three more years *(handbook A.6)*: a replacement was evaluated last year and
postponed. Its only supported interfaces are a nightly flat-file export and a
vendor message adapter *(handbook A.6)*.

IT has twelve people: an ERP team of four, an integration team of three, and the
rest in infrastructure and support *(assumed)*. For this programme one integration
engineer and two contractors form the order team; the contractors leave when the
programme ends *(assumed)*. The company already licenses an
integration platform as a service (iPaaS), used today for payroll and banking files
*(handbook A.6)*.

## 2. Business context and drivers

- **Customers want to order online.** Two competitors launched B2B web shops last
  year, and Kestrel's sales team reports losing repeat orders to them *(assumed)*.
  In September 2026 the board approved an online store and the programme's budget, for a
  store live before the autumn maintenance season *(assumed)*.
- **The order desk is the bottleneck.** Order volume grew about 15% a year for
  three years while the desk stayed the same size; orders received after 14:00 now
  often ship a day late *(assumed)*.
- **Logistics partners want electronic updates.** Two carriers handle most
  deliveries. Shipment updates reach them, and come back, by e-mail; errors are
  found when a customer calls about a missing delivery *(assumed)*.
- **The ERP stays.** Any design must leave the ERP as the one ledger for stock and
  invoices; the finance director will not accept a second.

## 3. Current state

| Area | Today |
| --- | --- |
| Orders | Received by phone, e-mail and PDF form; keyed into the ERP by the order desk |
| Inventory and invoices | ERP, on premises; the system of record |
| ERP interfaces | A nightly flat-file export over SFTP; a vendor message adapter, unused so far |
| Partners | Shipment updates sent and received by e-mail |
| Integration platform | Licensed iPaaS, used for payroll and banking files |
| Reference data | Product, price and stock lists exported nightly from the ERP *(assumed)* |

Known limits, from the ERP team *(assumed)*: the vendor adapter takes about 20
orders a minute before the ERP's response times degrade, because each order posts its
stock, price and credit checks in two to three seconds, one order at a time; the ERP is
down for
maintenance one Sunday morning a month and for unplanned outages a few times a
year, the longest last year lasting six hours.

## 4. The problem

The new store must take orders in near real time, but the ERP cannot take unlimited
load, goes down for maintenance, and offers no real-time interface beyond its vendor
adapter *(handbook A.6)*. If the store called the ERP directly, every ERP outage
would close the store. An outage of six hours in the working day holds back about 300
orders, a quarter of an hour's work at the ERP's pace, and the same 300 sent at once
would lock its order screens for everybody. On the partner side, formats differ and change; an integration platform maps
them quickly, but also makes the company depend on it.

The board's question: *can customers order online at any hour, and partners get
updates without e-mail, while the ERP stays the one ledger and nobody re-keys an
order?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Always open | Store availability for taking orders, including during ERP outages | Orders accepted during every ERP outage |
| No re-keying | Online orders keyed by hand | None after cut-over; the desk handles exceptions only |
| ERP protected | Order rate into the vendor adapter, including while draining a backlog | At or below the agreed 20 orders in any minute |
| One ledger | Store orders whose amount or invoice status differs between the order store and the ERP | Every difference owned and closed within one working day *(assumed)* |
| Partner reach | Shipment updates exchanged by e-mail | None for the two partners |
| Exit | Mappings and interface definitions exportable from the iPaaS | Exported and checked once before cut-over |

## 6. Scope

**In scope:** the order service and its store, the ERP adapter, the partner flows on
the iPaaS, reconciliation, the credentials store, and the move from today's process
to the target in waves.

**Out of scope:** the store's front end and catalogue design; replacing the ERP;
pricing rules, which stay in the ERP; carriers other than the two partners.

**Phases:** foundations, partner flows, online orders for invited customers in a
parallel period, then the target, from January to June 2027.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Managing director (sponsor) | The store live before the maintenance season | Approves scope and budget (A) |
| Finance director | The ERP as the only ledger; every store order reconciled | Approves the reconciliation rules (A) |
| Head of customer service | The order desk moves to exceptions; customers get confirmations | Accepts cut-over for the business (A) |
| Head of IT | One plan that a team of twelve can carry | Approves the plan, the roadmap and the contract for IT (A) |
| ERP team lead | The ERP's limits respected; no unsupported change to it | Agrees the rate limit; consulted on the adapter (C) |
| Order team lead | An order path the team can test and run | Builds the order service and the ERP adapter (R) |
| Integration team lead | Partner flows they can build and change quickly | Builds the partner flows and the promotion pipeline (R) |
| iPaaS owner, in the infrastructure team | The platform used within its licence and standards | Runs the platform and issues the partner credentials (R) |
| Solutions architect | A design that keeps the store open and the ERP protected | Writes the documents (R) |
| Logistics partners A and B | Stable, documented interfaces | Consulted on their flows (C) |

## 8. Requirements

**Functional *(handbook A.6)*:** the store submits orders in near real time; partners
exchange shipment updates; the ERP remains the system of record for inventory and
invoices; reference data reaches the store daily.

**Quality requirements, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Availability | The store accepts orders when the ERP is down |
| 2 | Integrity | No order lost or written twice to the ERP |
| 3 | ERP protection | The adapter never exceeds the agreed rate, also while draining |
| 4 | Modifiability | A partner mapping change reaches production through environments in days, not weeks |
| 5 | Portability | The company can leave the iPaaS without rebuilding the order path |

## 9. Constraints

- **Technical:** the ERP's supported interfaces only; no direct database access;
  the agreed rate limit *(handbook A.6)*.
- **Commercial:** the iPaaS is already licensed, priced per transaction.
- **Organisational:** a small IT team; the ERP team's change windows are monthly.
- **Timeline:** live before the autumn maintenance season; waves from January to
  June 2027.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- Customers accept availability bands instead of exact stock figures online. The bands come
  from the last nightly export, less the store orders that the export does not yet hold.
- The ERP team can add two sections to the nightly export by the end of February: one line
  per store order, and the dispatch list for the carriers.
- The business accepts daily freshness for reference data *(handbook A.6)*.

Open questions:

1. Who owns each kind of reconciliation difference: customer service or finance?
2. What iPaaS transaction volume makes its pricing worth renegotiating?
3. When the ERP replacement is reconsidered, does the canonical order contract
   become its interface?

## 11. What is asked of the architect

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Migration plan | IT teams, head of customer service | How the integration goes live in waves, and when each is accepted |
| Architecture roadmap | Managing director, finance director | How the order process changes, plateau by plateau |
| Architecture review (ATAM) | Architecture board | Whether the design meets its quality goals, and what must change |
| Architecture contract | Order, integration and ERP teams, finance director, iPaaS owner | What each party commits to, and how conformance is checked |
| Stakeholder deck | Board | Approve the plan and its conditions |

| Document or event | Date |
| --- | --- |
| Architecture review sessions; verdict | 24 to 27 November; 2 December 2026 |
| Migration plan and roadmap, version for the board | 5 December 2026 |
| Board meeting | 9 December 2026 |
| Contract signed | 11 December 2026 |
| First wave starts | 11 January 2027 |
| Go/no-go for live online orders | 16 April 2027 |
| Store announced to every customer | 1 June 2027 |

Review gates: the architecture review before build; the contract signed before the
first wave; a go/no-go before cut-over.

## How the documents answer the brief

1. **Accept first, write later.** The order service accepts each order into its
   own store and publishes it through a transactional outbox, so the store stays
   open when the ERP is down.
2. **One door to the ERP.** A dedicated ERP adapter, with an anti-corruption
   layer, is the only component allowed to call the ERP. It applies the rate limit
   agreed with the ERP team, also while draining a backlog. It writes the store's
   order identifier as the ERP's external document number, which the ERP accepts only
   once, so a redelivery has no second effect. An order that the ERP rejects, for example
   on a credit check, leaves the queue and goes to the order desk, so it holds up no other.
   When the cause is cleared, the desk releases it and the adapter sends it again under the
   same identifier; nobody keys it.
3. **Partners on the integration platform.** The licensed iPaaS handles partner
   connectivity and format mapping: the dispatch list from the nightly export goes out
   to the carriers. Their status messages come back to the order service for store orders,
   and to a list the order desk reads for the orders it keyed. Mappings
   are kept in version control, promoted
   through environments, and a dead-letter path for malformed documents. Each
   partner flow has its own identity.
4. **Reconcile every night.** A reconciliation job compares the order store with the
   ERP's nightly export, which carries one line per store order: its identifier, amount
   and invoice status. Totals would mix in the orders the desk keys, and would not say
   which order is missing. Every difference names an order and gets an owner. An order still
   waiting after one working day counts as a difference. The job
   does not connect to the ERP, whose database no outside program may read.
5. **Move in four plateaus.** Foundations (rate limit, iPaaS pipeline, the two new sections
   of the export), partner flows, online orders in a parallel period, then the target, where the order
   desk handles exceptions only. A rota of five engineers answers the order path's
   alerts, and the contractors hand their part to the integration team before they leave.

## Trade-offs accepted

- Stock shown in the store is approximate while orders wait; the store shows
  availability bands, and the ERP's confirmation is final.
- The iPaaS shortens partner delivery, but its mappings are platform-specific
  and its per-transaction pricing grows with volume. The adapter and the
  canonical order contract stay outside it, and the exit plan exports every
  mapping and interface definition.
- The nightly export stays for reference data, whose daily freshness the
  business accepts.

## What the review found

The architecture review (ATAM) confirmed the approach and found two critical
issues, both in the adapter, that must close before cut-over:

| Finding | Action |
| --- | --- |
| A drain after an ERP outage can exceed the agreed rate limit | Cap the drain rate in configuration and test a long outage |
| A redelivered order could be written twice | Let the ERP refuse a repeated external document number, and treat that answer as success |

Two more findings are conditions of the go-live as well: an owner for every kind of
reconciliation difference, and alerts on the outbox and on the adapter's rate.

The architecture contract turns all four into commitments, each signed by the team that
has to meet it: deliverables, the tests to pass before cut-over, and the measures watched afterwards (outbox age, drain
rate, open reconciliation differences).

## What happened next

The board approved the plan on 9 December 2026. Before signing the contract, the ERP
team lead asked for one change. The review and the migration plan of 5 December already
asked for a ceiling on every minute, but the contract had been drafted the day before and
lagged behind them. It limited the adapter to an average of 20 orders a minute, and an
adapter that sent 300 orders in a few seconds and then waited a quarter of an hour would
have met it. The signed version, of 11 December, limits every
single minute and allows one order at a time. The agreed number did not change; how it
is measured did.

The first test night of the reconciliation, on 7 April 2027, found the difference
planted for it. It also reported eleven that were not real: orders the ERP had confirmed
after it wrote the export. The job now reads the time at which the export was written
and leaves later orders for the next night. A second test night reported the planted
difference alone, and the evidence was ready for the go/no-go of 16 April *(assumed)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Deployment, today, target and transition | The order integration, from one model | Migration plan |
| Around the adapter | What may call the ERP, and how | Architecture review |
| Swimlanes | The order process today and in the target | Roadmap |
| C4 level 2: containers | The order path and the partner shipment flow | Stakeholder deck |

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| System of record | The on-premises ERP, kept for at least three years | Migration plan, Strategy by Workload |
| ERP access | The vendor message adapter, behind one ERP adapter with an anti-corruption layer | Architecture contract |
| Order acceptance | Order service with its own store and a transactional outbox | Migration plan, Target |
| Partner integration | The licensed iPaaS with standard connectors and a dead-letter path | Migration plan, Target |
| Credentials | A managed credentials store, one identity per partner flow | Migration plan, Dependencies |


## Provenance

Derived from Appendix A.6 of the *Solutions Architecture Handbook* by Franz César
Castro Cuba, release v6.14.0, under CC BY-SA 4.0. Kestrel Industrial Supply, its
people and every figure marked *(assumed)* are fictitious and listed in
`assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)

## Documents

- [Architecture Contract: Distributor Order Integration](arch-contract/draft.md)
- [Architecture Review: Distributor Order Integration](arch-review/draft.md)
- [An online store in front of an eleven-year-old ERP](deck/draft.md)
- [Migration Plan: Distributor Order Integration](migration-plan/draft.md)
- [Architecture Roadmap: Distributor Order Integration](roadmap/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/appendices/appendix-a-worked-architecture-cases.html), section A.6.
