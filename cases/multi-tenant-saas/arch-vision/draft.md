# Architecture Vision: Multi-Tenant Case Management

*Pooled where it pays, separate where the contract says, managed as a product*

2026-12-05
<a id="sec-problem_and_opportunity"></a>

# Problem and Opportunity

A B2B case-management product serves about 800 tenants. Most are small; about twenty are regulated customers with contractual data-location and isolation terms [1]. Today every tenant shares one deployment, onboarding is a list of manual steps, and a tenant's data can only be restored by rewinding everyone's. The company needs self-service onboarding, a margin it can measure per tier and single-tenant recovery [1].

Why now: onboarding takes an operator about two days per tenant and signed tenants are waiting; three regulated deals were lost last year for want of a dedicated database in the customer's region; and one tenant's year-end export slowed every tenant for an afternoon [2]. Each month on the current model adds tenants to a database that has to be split, and the tenancy model is expensive to change once tenant data exists [3].

This document follows [TOGAF Standard, 10th Edition, ADM Phase A: Architecture Vision](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_goals_and_drivers"></a>

# Business Goals and Drivers

- **Grow without a person per tenant:** onboarding becomes a self-service workflow.
- **Win and keep regulated customers:** isolation and data location that the customer's auditor can verify.
- **Know the margin:** cost measured per tenant and compared with revenue per tier.
- **Recover one tenant:** restore a tenant's data without touching the others.

<a id="sec-scope"></a>

# Scope

In scope are the tenancy model of every layer, tenant context, fair capacity, the control plane, deployment stamps and release rings. Out of scope are the product's case-management features and its pricing, except for the three tiers the design maps to: Standard, Business and Regulated (illustrative).

<a id="sec-stakeholders_and_concerns"></a>

# Stakeholders and Concerns

<a id="tbl-stakeholder-map"></a>**Table 1.** Stakeholder power/interest matrix and engagement strategies

| Quadrant | Strategy | Stakeholder | Power | Interest | Key Concerns |
| :--- | :--- | :--- | :---: | :---: | :--- |
| Manage Closely (High Power, High Interest) | Manage closely | Chief executive and board | High | High | Margin per tier, regulated deals, growth without hiring for every new tenant. |
| Manage Closely (High Power, High Interest) | Manage closely | Regulated customers | High | High | Data location, isolation they can audit, recovery of their own data. |
| Manage Closely (High Power, High Interest) | Manage closely | Security engineering | High | High | Cross-tenant exposure on every path, keys per tenant, deletion evidence. |
| Keep Satisfied (High Power, Low Interest) | Keep satisfied | — | High | Low | — |
| Keep Informed (Low Power, High Interest) | Keep informed | Finance | Low | High | Cost per tenant and per tier compared with revenue. |
| Keep Informed (Low Power, High Interest) | Keep informed | Operations team | Low | High | Fewer manual onboarding steps, safe rollouts, a tested restore. |
| Keep Informed (Low Power, High Interest) | Keep informed | Standard and Business tenants | Low | High | Steady performance when another tenant is busy, fast self-service onboarding. |
| Monitor (Low Power, Low Interest) | Monitor | — | Low | Low | — |

<a id="sec-constraints"></a>

# Constraints

- One release for all tenants; tenant-specific behaviour only through declared options.
- Regulated tenants' data, keys and backups stay in the region their contract names.
- The existing pooled database keeps serving standard tenants during the change.

<a id="sec-principles_that_apply"></a>

# Principles That Apply

The principles document holds the full set. Three shape this vision most: tenancy is decided per layer, tenant context is enforced below the code, and the control plane can fail without stopping tenants [3].

<a id="sec-baseline_architecture"></a>

# Baseline Architecture Summary

One deployment serves every tenant from a shared database with a tenant column that application code filters on. Onboarding and offboarding are scripts an operator runs. A restore rewinds the whole database. There are no per-tenant limits, so one tenant's large export slows everyone. The baseline is a simplified illustration.

<a id="sec-target_vision"></a>

# Target Architecture Vision

Stateless compute is pooled for all tenants. Standard and Business tenants share a database with row-level policies; Regulated tenants have dedicated databases and keys in the required region, on separate deployment stamps [1]. [Figure 1](#fig-vision-target) shows one stamp and the control plane beside it. Quotas per tier apply at the entry point and on report generation, and heavy exports run on a separate worker pool [1].

<a id="fig-vision-target"></a>

![Tenant users call the identity gateway, which resolves the tenant and its tier from the tenant registry and applies the tier's quota before passing requests to the case API; the case API reads and writes the pooled database under row-level policies; the control plane's onboarding workflow registers tenants in the registry and creates them in the database.](draft_files/diagram-1.svg)

Figure 1. Container diagram: A deployment stamp and the control plane

Pooled stamps run in Azure West Europe; a regulated stamp runs in the region its tenants' contracts name, such as North Europe, with the same containers and a dedicated database and keys (illustrative regions). Each stamp is sized to a tested maximum and acts as a fault-isolation cell [1]: a pooled stamp is load-tested to 250 tenants and filled to 200, and a regulated stamp holds up to 10 (illustrative). Changes roll out by rings, beginning with internal tenants and ending with regulated stamps.

Today's single database holds about 780 pooled tenants, more than three times the tested maximum of a stamp. The target therefore has four pooled stamps of about 195 tenants each: the current deployment becomes the first, and about 585 tenants move to three new ones.

These counts place the tenants of today and leave little room. Four pooled stamps have about 20 free places, and two regulated stamps have none. The fifth pooled stamp is ordered when fewer than 20 places are left. The third regulated stamp is ordered when the next regulated contract enters negotiation, in the region that contract names. A full one costs about EUR 90,000 a year, against about EUR 500,000 a year from an average regulated tenant [2].

<a id="sec-value_proposition_and_kpis"></a>

# Value Proposition and KPIs

| KPI | Baseline | Target | Verification |
| :--- | :--- | :--- | :--- |
| Onboarding | Manual steps by an operator | Self-service, resumable workflow | An onboarding run from an empty state |
| Single-tenant restore | Not possible without rewinding all tenants | RTO 4 h, RPO 15 min pooled; RTO 1 h, RPO 5 min regulated (illustrative) | Quarterly restore of one tenant, measured |
| Noisy tenant | Slows every tenant | Others stay within their objectives | Load test of one tenant beyond its quota |
| Cost per tier | Unknown | Reported monthly per tenant and tier | Cost report |

The verification column follows the handbook's list [1].

<a id="sec-risks"></a>

# Risks and Mitigations

| Risk | Mitigation |
| :--- | :--- |
| A pooled query or job runs without tenant scope | Row-level policies that fail closed; cross-tenant tests through the API, event consumers, the search index and exports |
| Regulated stamps add fleet operations | Same release and automation as pooled stamps; the Regulated tier's price covers the extra stamps |
| A regulated deal is signed and no stamp has a place for it | The next stamp is ordered when negotiation starts and takes ten working days; the contract allows twenty |
| Control-plane outage blocks tenants | Application plane caches tenant context; outage test under traffic |
| Row-level policies slow the pooled database | Load test of a pooled stamp before the policies enforce; index on the tenant column of every table |
| Moving a tenant loses or exposes data | One tested tool moves a tenant; the source is kept until the tenant's data is verified; regulated tenants move one by one, pooled ones in batches of growing size |
| The current stamp stays over its tested size until the split ends | Quotas come first; new pooled tenants start on the new stamps, not on the current one |
| Product teams bypass the principles under delivery pressure | Design reviews test the principles; waivers expire |

<a id="sec-transition"></a>

# Transition and Investment

The change runs in three phases, each one leaving the product in a state it can stay in [2]:

| Phase | When | What it delivers | Exit measure |
| :--- | :--- | :--- | :--- |
| 1 Foundations | 2027 Q1–Q2 | Identity gateway with tenant context and quotas; row-level policies enforcing; onboarding as a resumable workflow | A Standard tenant onboarded with no operator; noisy-tenant load test passed |
| 2 Stamps | 2027 Q2–Q3 | The tool that moves one tenant; the first regulated stamp in North Europe, then the second; per-tenant keys; the first new pooled stamp | Every regulated tenant on a regulated stamp; first regulated restore drill passed; new pooled tenants start on the new stamp |
| 3 Split, recovery and margin | 2027 Q3–Q4 | The other two pooled stamps, with 585 tenants moved in batches; single-tenant restore with the same tool; metering of requests, storage and job minutes; offboarding with deletion evidence | No stamp above 200 tenants; quarterly pooled restore within objective; cost per tier reported |

The plan ends with four pooled and two regulated stamps for the tenants of today; stamps for new tenants follow the rule above and are paid from their revenue. The investment is about 9,000 engineering hours over the year, about EUR 1.0 million, mostly from the platform team and two product teams [2]. Against it, the regulated deals lost last year were worth about EUR 1.2 million of annual recurring revenue together, and every Standard tenant onboarded without an operator saves about two days of work [2].

<a id="sec-decision_requested"></a>

# Decision Requested

The CEO and the board are asked, on 15 December 2026, to approve this vision and phase 1, with phases 2 and 3 approved at the exit of the phase before, on its measure. The architecture review board, which the CTO chairs, decides the RFC for the tenancy model; the CTO has approved the principles.

<a id="sec-next_steps"></a>

# Next Steps

1. Decide the RFC, with the tenancy model per layer and the quotas, on 17 December 2026.
2. Start phase 1 in January: row-level policies, the identity gateway, the onboarding workflow.
3. Retire the onboarding scripts once the workflow has onboarded every tier.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7: Multi-tenant architecture*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd
