# Multi-tenant SaaS

This is the brief the client hands to the solutions architect in October 2026. Requirements marked
*(handbook A.7)* come from the source case; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Caseloom sells a case-management product to organisations that handle claims,
complaints, investigations and service requests: insurers' complaint teams,
housing associations, utilities and public-sector agencies *(assumed)*. It
serves about 800 tenants, 640 on the Standard tier, 140 on Business and 20 on
Regulated *(assumed)*. Most tenants are small; the twenty regulated customers
have contractual terms on data location and isolation *(handbook A.7)*.

The company has 210 employees and 70 engineers in eight product teams, a platform
team of nine and a site reliability team of five *(assumed)*. It runs on Azure in
West Europe. Annual recurring revenue is about EUR 31 million, of which the
Regulated tier brings about a third *(assumed)*.

## 2. Business context and drivers

- **Growth stalls at onboarding.** A new tenant takes an operator about two days
  of manual steps; sales has a queue of signed tenants waiting to start
  *(assumed)*.
- **Regulated deals are lost.** Two public agencies and an insurer declined last
  year because the product could not show a dedicated database in their chosen
  region *(assumed)*.
- **Margin is invisible.** Finance cannot say what a Standard tenant costs to
  serve, so the board cannot judge the tier prices *(assumed)*.
- **One tenant affects everyone.** Last quarter a Business tenant's year-end
  export slowed the product for all tenants for an afternoon, and a restore for
  one tenant's accidental deletion would have rewound every tenant's data
  *(assumed)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Deployment | One deployment and one database for every tenant |
| Isolation | A tenant column that application code filters on *(handbook A.7)* |
| Onboarding | A list of manual steps an operator runs *(handbook A.7)* |
| Recovery | Whole-database restore only; it rewinds every tenant *(handbook A.7)* |
| Capacity | No quotas; exports run on the same workers as interactive requests |
| Releases | One release for all tenants at once, on Tuesday evenings |
| Cost | One cloud bill; no allocation by tenant or tier |

## 4. The problem

Pooling everything cannot meet the regulated customers' terms, and a stack per
tenant would not pay for the other 780 *(handbook A.7)*. The tenancy model is the
largest single determinant of isolation, unit cost, operations and onboarding
speed, and it is expensive to change once tenant data exists.

The CEO's question: *how do we serve 800 small tenants cheaply and 20 regulated
ones to their auditors' satisfaction, on one product, and onboard the next
thousand without a person each?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Grow without a person per tenant | Operator time per new tenant | None for Standard and Business; self-service, resumable onboarding |
| Recover one tenant | Single-tenant restore, measured quarterly | RTO 4 h, RPO 15 min pooled; RTO 1 h, RPO 5 min regulated |
| Contain a noisy tenant | Other tenants' objectives while one exceeds its quota | Met |
| Win regulated customers | Isolation and data location an auditor can verify | Cross-tenant tests through every path; dedicated database in the contract's region |
| Know the margin | Cost to serve per tier | Reported monthly *(assumed)* |
| Release safely | Tenants hit by a faulty release before it is stopped | Only the internal stamp and one pooled stamp |

## 6. Scope

**In scope:** the tenancy model per layer and tier, tenant context and its
enforcement, quotas, the control plane and tenant lifecycle, deployment stamps
and release rings, the capability map and application portfolio that the change
touches, and the principles designs are reviewed against.

**Out of scope:** the product's case-management features; pricing of the tiers,
which the board sets; a second cloud provider.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| CEO (sponsor) | Growth, regulated deals, a measurable margin | Approves the vision and the investment (A) |
| CTO | A tenancy model the teams can build and run | Approves the RFC and the principles (A) |
| CFO | Cost to serve per tier | Consulted on the portfolio and the stamps' cost (C) |
| Head of platform | Control plane, stamps, rings | Builds them (R) |
| Head of site reliability | Recovery per tenant; noisy tenants contained | Owns single-tenant restore (R) |
| CISO and data protection officer | Isolation, keys, data location | Approve the regulated tier's design (A) |
| Head of sales | Onboarding time; regulated deals | Consulted on tiers (C) |
| Product teams | One codebase, declared configuration only | Follow the principles (R) |

## 8. Requirements

**Functional *(handbook A.7)*:** self-service onboarding, tier changes and
offboarding; per-tier quotas; single-tenant recovery; a dedicated database and keys
for regulated tenants in the contract's region.

**Quality requirements, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Isolation | No request, event or job reads another tenant's data |
| 2 | Recoverability | One tenant restored without touching the others |
| 3 | Fairness | One tenant beyond its quota leaves the others within their objectives |
| 4 | Operability | The control plane can fail without stopping tenants |
| 5 | Cost efficiency | Cost to serve per tier known and within the tier's price |

## 9. Constraints

- **Technical:** Azure; the existing pooled database holds the data of all 800
  tenants, so the change must migrate tenants, not start fresh.
- **Commercial:** regulated contracts name a region and require per-tenant keys.
- **Organisational:** product teams keep one codebase; no tenant gets a branch.
- **Timeline:** regulated stamps before the next renewal round of the regulated
  tenants *(assumed)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- A pooled stamp holds 200 tenants with headroom; tested to 250.
- Regulated tenants accept pooled compute inside their regulated stamp.
- Point-in-time extraction into a side store meets the pooled restore objective.

Open questions:

1. Does a Business tenant that grows past its quotas move to Regulated, or to a
   new tier?
2. Who decides when a stamp is full: the platform team or finance?
3. Do regulated tenants want a say in their ring, for example to be last?

## 11. What is asked of the architect

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Architecture vision | CEO, board | Approve the target and the investment |
| Principles | CTO, product teams | What every design is reviewed against |
| Capability map | CTO, head of platform | Where to invest first |
| Application portfolio | CTO, CFO | Which applications to invest in, migrate, tolerate or eliminate |
| RFC | Engineering | Which resources each tier shares, layer by layer, and its quotas |
| Stakeholder deck | Board | Approve the vision and its first phase |

| Document or event | Date |
| --- | --- |
| Principles, capability map and application portfolio approved; vision sent to the board | 5 December 2026 |
| Board meeting | 15 December 2026 |
| Architecture review board decides the RFC | 17 December 2026 |
| Phase 1 starts | January 2027 |

## How the documents answer the brief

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
   requests, events and jobs, and a query without it gets an error.
3. **Share capacity fairly.** Quotas per tier apply at the entry point and on
   reports, and heavy exports run on a separate worker pool.
4. **Run tenants as a product.** A control plane onboards, changes tier and
   offboards tenants as a resumable workflow. A regulated tenant's database and
   keys are destroyed at the end; a pooled tenant's rows are deleted, and its data is
   gone when the last backup that holds them expires. The application plane serves existing
   tenants when the control plane is down.
5. **Scale by stamps, release by rings.** Each deployment stamp is a
   fault-isolation cell sized to a tested maximum: a pooled stamp is load-tested
   to 250 tenants and filled to 200, a regulated stamp holds up to 10. Today's single
   database holds all 800, so its 780 pooled tenants are split over four stamps and the
   20 regulated ones move to two. Those two are full on the first day: the third is
   ordered when the next regulated contract enters negotiation, in the region it names. Every
   tenant runs the same release, rolled out ring by ring from internal tenants to
   the regulated stamps.

## Trade-offs accepted

- Pooling keeps the unit cost low at the price of continuous proof of isolation,
  and single-tenant recovery from a shared database needs point-in-time
  extraction into a side store.
- Regulated stamps add fleet operations that the Regulated tier's price must
  cover.
- Splitting today's database moves about 585 pooled tenants. The tool that moves one
  tenant is also the one that restores one tenant, so it is built once and used
  for both.
- Tenant-specific behaviour exists only as declared configuration options; no
  tenant gets its own branch of the code.

## What happened next

The board approved the vision and phase 1 on 15 December 2026. It asked why the
capability map had become worse since its first draft. The first draft had scored tenant
context, fair capacity and release rings by what the design would deliver; the approved
one scores what runs today, and three of the four main capabilities stand at level 1.
The board took phase 1 more seriously for it *(assumed)*.

The architecture review board accepted the RFC on 17 December and closed one of its
open questions: the head of platform decides when a stamp is full, up to the tested
maximum. Filling one beyond 200 tenants needs a new load test, and finance is told.

The first result came in February 2027. A week of sampled production queries was replayed
on a restored copy with the row-level policies on, and a nightly job of the Usage Meter
failed: it read every tenant in one query, and no code review had listed it as a path to
tenant data. The job now runs tenant by tenant, each time with that tenant set. It takes
longer, and it already gives the count per tenant that metering needs. The policies went
live in production in March, inside phase 1 *(assumed)*.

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


## Provenance

Derived from Appendix A.7 of the *Solutions Architecture Handbook* by Franz César
Castro Cuba, release v6.14.0, with section 11.7 that it cites, under CC BY-SA 4.0.
Caseloom, its people and every figure marked *(assumed)* are fictitious and listed
in `assumptions.yaml`.

## Documents

- [Application Portfolio Assessment: Multi-Tenant Case Management](app-portfolio/draft.md)
- [Architecture Vision: Multi-Tenant Case Management](arch-vision/draft.md)
- [Capability Map: Multi-Tenant Case Management](capability-map/draft.md)
- [Pooled where it pays, separate where the contract says](deck/draft.md)
- [Architecture Principles: Multi-Tenant Case Management](principles/draft.md)
- [Tenancy Model per Layer and Quotas per Tier](rfc/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/appendices/appendix-a-worked-architecture-cases.html), section A.7.
