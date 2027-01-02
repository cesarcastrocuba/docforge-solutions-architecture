# Pooled where it pays, separate where the contract says

*Multi-tenant case management: tenancy per layer, a control plane and release rings*

Platform architecture · 2026-12-15
# Pooled where it pays, separate where the contract says

<sub>ARCHITECTURE REVIEW · MULTI-TENANT SAAS</sub>

Tenancy per layer, a control plane and release rings

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

About 800 tenants, about twenty of them regulated. Three parts: the tenancy model, where the capabilities stand, and how changes reach tenants.

</details>

## Tenancy is a choice per layer

Not one answer for the whole product

<sub>TENANCY MODEL</sub>

## Regulated tenants get their own data; everyone shares the compute

| Layer | Standard and Business | Regulated |
|:--- |:--- |:--- |
| Compute | Pooled | Pooled within its stamp |
| Database | Pooled, row-level policies | Dedicated, in the contract's region |
| Keys | Per stamp | Per tenant |
| Stamp | Pooled stamp | Regulated stamp |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

Tiers and the split are illustrative; the RFC records the full table and the quotas.

</details>

<sub>WHAT MAKES POOLING SAFE</sub>

## A pool is only as safe as its least careful query

### Verified context

- Tenant from the token and the registry
- Carried through events and jobs

### Fails closed

- Row-level policies in the store
- A query without tenant returns an error

### Stated capacity

- Quotas per tier at the entry point
- Exports on their own worker pool

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7: Multi-tenant architecture*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd

## Where the capabilities stand

Case work is ahead; the rest is just starting

<sub>CAPABILITY MATURITY</sub>

## Everything about tenants is still done by hand or not at all

<a id="fig-deck-capabilities"></a>

![Four columns of capabilities coloured by maturity: case work stands at level 3; tenant lifecycle, tenant isolation and service operations stand at level 1, with only onboarding, tenant context and usage metering at level 2.](draft_files/diagram-1.svg)

Figure 1. Capability map diagram: Tenant capabilities by maturity (illustrative)

Source: DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The scores describe what runs today. The code filters every query by tenant, but no test covers every path, no tenant has a limit, and a release reaches everyone at once.

</details>

## How a change reaches tenants

Rings, from internal to regulated

<sub>RELEASE RINGS</sub>

## A release reaches the regulated stamps last

<a id="fig-deck-rings"></a>

![After ring 1 only the internal stamp runs the new release; after ring 2 one pooled stamp joins it; after ring 3 all four pooled stamps; after ring 4 the two regulated stamps as well.](draft_files/diagram-2.svg)

Figure 2. Units diagram: Stamps on the new release after each ring

<details>
<summary>Speaker notes</summary>

Each stamp is sized to a tested maximum and acts as a fault-isolation cell, so a defect stops at the stamp where it appears.

</details>

## What we ask the board

Three phases next year, approved one at a time

<sub>PHASES</sub>

## Each phase leaves the product in a state it can stay in

### 1 Foundations

- Tenant context and quotas at the gateway
- Onboarding without an operator

### 2 Stamps

- Dedicated data and keys in the contract's region
- Regulated tenants moved one by one

### 3 Split, recovery and margin

- 780 pooled tenants over four stamps
- One tenant restored; cost per tier known

Source: DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The investment is about EUR 1.0 million over 2027; the regulated deals lost last year were worth about EUR 1.2 million of annual recurring revenue together. Each later phase is approved at the exit of the phase before, on its measure.

</details>

## Next: protect the shared database, starting in January

Row-level policies, quotas and onboarding come before any new stamp
