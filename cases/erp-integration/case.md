---
title: Legacy ERP integration through an integration platform
summary: A distributor connects a new online store and two logistics partners to an on-premises ERP that stays the system of record, without letting the ERP's limits reach the customer.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.6"
---
# Legacy ERP integration through an integration platform

A distributor wants an online store and two logistics partners connected to an
on-premises ERP that stays the system of record for inventory and invoices for at
least three more years, and whose only supported interfaces are a nightly
flat-file export and a vendor message adapter.

## The problem

Today the order desk keys every order into the ERP by hand, and shipment updates
reach the partners by e-mail. The new store must submit orders in near real time,
but the ERP cannot take unlimited load, goes down for maintenance, and offers no
real-time interface beyond its vendor adapter. If the store called the ERP
directly, every ERP outage would close the store, and a burst of orders after an
outage could overload it. Partner formats change, and an integration platform
that maps them quickly also makes the company depend on it.

## What the design must meet

| Driver | Requirement |
| --- | --- |
| Always open | The store takes orders when the ERP is down |
| One system of record | The ERP keeps inventory and invoices; nothing else becomes a second ledger |
| Partner reach | Two logistics partners exchange shipment updates without manual work |
| Exit | The company can leave the integration platform without rebuilding the order path |

## The solution, step by step

1. **Accept first, write later.** The order service accepts each order into its
   own store and publishes it through a transactional outbox, so the store stays
   open when the ERP is down.
2. **One door to the ERP.** A dedicated ERP adapter, with an anti-corruption
   layer, is the only component allowed to call the ERP. It applies the rate limit
   agreed with the ERP team, also while draining a backlog, and writes
   idempotently by order identifier, so a redelivery has no second effect.
3. **Partners on the integration platform.** The licensed iPaaS handles partner
   connectivity and format mapping, with mappings in version control, promoted
   through environments, and a dead-letter path for malformed documents. Each
   partner flow has its own identity.
4. **Reconcile every night.** A reconciliation job compares order and invoice
   totals between the order store and the ERP, and every difference gets an
   owner.
5. **Move in four plateaus.** Foundations (rate limit, iPaaS pipeline), partner
   flows, online orders in a parallel period, then the target, where the order
   desk handles exceptions only.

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
| A redelivered order could be written twice | Write idempotently to the ERP by order identifier |

The architecture contract turns these into commitments: deliverables, the tests
to pass before cut-over, and the measures watched afterwards (outbox age, drain
rate, open reconciliation differences).

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 2: containers | The store, order service, adapter, iPaaS and ERP, today and in the target | Stakeholder deck |
| Deployment | Today, transition and target estates | Migration plan |
| Deployment, focused | The estate around the ERP adapter | Architecture review |
| Swimlane | The order process today and in the target | Architecture roadmap |

The case has no system-context or component diagram: the scope is the
integration between existing systems, so the container level and the process
swimlanes carry the design.

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| System of record | The on-premises ERP, kept for at least three years | Migration plan, Strategy by Workload |
| ERP access | The vendor message adapter, behind one ERP adapter with an anti-corruption layer | Architecture contract |
| Order acceptance | Order service with its own store and a transactional outbox | Migration plan, Target |
| Partner integration | The licensed iPaaS with standard connectors and a dead-letter path | Migration plan, Target |
| Credentials | A managed credentials store, one identity per partner flow | Migration plan, Dependencies |

## Documents

| Document | What it answers |
| --- | --- |
| Migration plan | How the integration goes live in waves, with today, transition and target views |
| Architecture roadmap | How the order process changes, from today's to the target swimlane |
| Architecture review | What a review of the design found, and what must change |
| Architecture contract | What the integration team and the iPaaS owner commit to |
| Stakeholder deck | The case in ten slides, full and condensed |

## Source

Derived from Appendix A.6 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.0.3, under CC BY-SA 4.0. Every figure that the handbook does not give is listed in
`assumptions.yaml` and marked illustrative.
