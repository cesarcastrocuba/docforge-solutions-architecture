---
title: Multi-tenant SaaS
summary: A B2B case-management product decides tenancy per layer, separates its control plane and rolls changes out by rings, so about 800 tenants share the cost while about twenty regulated ones keep their own data.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.7"
---
# Multi-tenant SaaS

A B2B case-management product serves about 800 tenants. Most are small; about
twenty are regulated customers with contractual data-location and isolation
terms. The company needs self-service onboarding, a margin it can measure per
tier, and the ability to recover one tenant without touching the others.

## The problem

Today every tenant shares one deployment and one database, with a tenant column
that application code filters on. Onboarding is a list of manual steps an
operator runs; a restore rewinds every tenant's data; one tenant's large export
slows everyone. Pooling everything cannot meet the regulated customers' terms,
and a stack per tenant would not pay for the other 780. The tenancy model is the
largest single determinant of isolation, unit cost, operations and onboarding
speed, and it is expensive to change once tenant data exists.

## What the design must meet

| Goal | Target (illustrative) | Verified by |
| --- | --- | --- |
| Grow without a person per tenant | Self-service, resumable onboarding | An onboarding run from an empty state |
| Recover one tenant | RTO 4 h, RPO 15 min pooled; RTO 1 h, RPO 5 min regulated | A quarterly restore of one tenant, measured |
| Contain a noisy tenant | Other tenants stay within their objectives | A load test of one tenant beyond its quota |
| Win regulated customers | Isolation and data location their auditor can verify | Cross-tenant tests through every path |

## The solution, step by step

1. **Decide tenancy per layer and per tier.** Stateless compute is pooled for
   everyone. Standard and Business tenants share a database under row-level
   policies; Regulated tenants get a dedicated database, search index and
   per-tenant keys in the region their contract names.

   | Layer | Standard and Business | Regulated |
   | --- | --- | --- |
   | Compute | Pooled | Pooled within its stamp |
   | Case database | Pooled, row-level policies | Dedicated, in the contract's region |
   | Encryption keys | Per stamp | Per tenant |
   | Search index | Pooled, tenant-filtered | Dedicated |

2. **Enforce tenant context below the code.** An identity gateway resolves the
   tenant and its tier from the tenant registry; the context travels with
   requests, events and jobs, and a query without it fails closed.
3. **Share capacity fairly.** Quotas per tier apply at the entry point and on
   reports, and heavy exports run on a separate worker pool.
4. **Run tenants as a product.** A control plane onboards, changes tier and
   offboards tenants as a resumable workflow, with crypto-shredding of a
   regulated tenant's keys at the end. The application plane serves existing
   tenants when the control plane is down.
5. **Scale by stamps, release by rings.** Each deployment stamp is a
   fault-isolation cell sized to a tested maximum: a pooled stamp is load-tested
   to 250 tenants and filled to 200, a regulated stamp holds up to 10. Every
   tenant runs the same release, rolled out ring by ring from internal tenants to
   the regulated stamps.

## Trade-offs accepted

- Pooling keeps the unit cost low at the price of continuous proof of isolation,
  and single-tenant recovery from a shared database needs point-in-time
  extraction into a side store.
- Regulated stamps add fleet operations that the Regulated tier's price must
  cover.
- Tenant-specific behaviour exists only as declared configuration options; no
  tenant gets its own branch of the code.

## Principles the design is reviewed against

The six principles of the case, each a rule a design review can test: tenancy is
recorded per layer; tenant context is verified and enforced by the stores;
capacity is fair per tier; the control plane can fail without stopping tenants;
all tenants run one release; and residency, single-tenant recovery and cost are
promised only where a tested path delivers them.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 2: containers | A deployment stamp and the control plane beside it | Architecture vision |
| Capability map | Tenant capabilities coloured by maturity | Capability map |
| Units | Stamps on the new release after each ring | Stakeholder deck |

This is an enterprise-level case: it decides the shape of the product and how
tenants are managed, so it works at the container level and across capabilities
and applications rather than inside one service.

## Tech stack of the design

| Concern | Choice | Decided in |
| --- | --- | --- |
| Placement | Pooled stamps in Azure West Europe; a regulated stamp in the region its contracts name, such as North Europe (illustrative) | Architecture vision |
| Entry point | Identity gateway with the tenant registry and per-tier quotas | Architecture vision, RFC |
| Data | Pooled relational database with row-level policies; dedicated databases for Regulated | RFC |
| Keys | Per stamp; per tenant on regulated stamps, for crypto-shredding | RFC |
| Background work | A separate export worker pool | RFC |
| Tenant lifecycle | Control plane with a resumable onboarding workflow | Architecture vision, application portfolio |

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
