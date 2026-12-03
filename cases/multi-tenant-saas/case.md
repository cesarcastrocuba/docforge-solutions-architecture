---
title: Multi-tenant SaaS
summary: A B2B case-management product decides tenancy per layer, separates its control plane and rolls changes out by rings, so about 800 tenants share the cost while about twenty regulated ones keep their own data.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.7"
---

# Multi-tenant SaaS

A B2B case-management product serves about 800 tenants. Most are small; about twenty are
regulated customers with contractual data-location and isolation terms. The company needs
self-service onboarding, a margin it can measure per tier and single-tenant recovery.

Stateless compute is pooled for all tenants. Standard tenants share a database with row-level
policies, and regulated tenants have dedicated databases and keys in the required region, on
separate deployment stamps. A control plane onboards tenants as a resumable workflow, and
changes roll out by rings, from internal tenants to the regulated stamps.

## Documents

| Document | What it answers |
| --- | --- |
| Architecture vision | Why the product changes its tenancy, and what the target looks like |
| Principles | The rules every design is reviewed against |
| Capability map | What the business must be able to do, and how mature each capability is |
| Application portfolio | Which applications to invest in, migrate, tolerate or eliminate |
| RFC | Which resources each tier shares, layer by layer, and its quotas |
| Stakeholder deck | The case in nine slides, full and condensed |

## Source

Derived from Appendix A.7 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.0.3, with section 11.7 that it cites, under CC BY-SA 4.0. Every figure that the
handbook does not give is listed in `assumptions.yaml` and marked illustrative.
