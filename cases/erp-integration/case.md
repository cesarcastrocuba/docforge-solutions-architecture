---
title: Legacy ERP integration through an integration platform
summary: A distributor connects a new online store and two logistics partners to an on-premises ERP that stays the system of record, without letting the ERP's limits reach the customer.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.6"
---

# Legacy ERP integration through an integration platform

A distributor runs an on-premises ERP whose only supported interfaces are a nightly flat-file
export and a vendor message adapter. A new online store must submit orders in near real time,
two logistics partners must exchange shipment updates, and the ERP remains the system of record
for inventory and invoices for at least three more years.

An integration platform (iPaaS) that the company already licenses handles partner connectivity
and format mapping. An order service owns the order lifecycle, and a dedicated ERP adapter with
an anti-corruption layer is the only component allowed to call the ERP.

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
