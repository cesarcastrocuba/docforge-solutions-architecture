---
title: "Architecture Vision: Multi-Tenant Case Management"
subtitle: "Pooled where it pays, separate where the contract says, managed as a product"
doc_type: arch-vision
initiative: "Tenancy and control plane programme"
sponsor: "Chief executive officer"
version: "1.1.0"
status: "Review"
language: en
date: "2026-12-05"
diagram_style: cloud
data:
  stakeholders: "data/stakeholders.yaml"
document_control:
  version: "1.1.0"
  status: "In review by the board"
  owner: "Principal architect"
  reviewers:
    - "Architecture review board"
    - "Security engineering"
    - "Chief technology officer"
  approvers:
    - "Chief executive officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Principal architect"
      changes: "First version for review"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Principal architect"
      changes: "Version for the board: why now; split of the pooled database; three phases with exit measures; investment against value; decision requested"
---

# Problem and Opportunity {#sec-problem_and_opportunity}

A B2B case-management product serves about 800 tenants. Most are small; about twenty are regulated customers with contractual data-location and isolation terms [@mtsaas-handbook-a7]. Today every tenant shares one deployment, onboarding is a list of manual steps, and a tenant's data can only be restored by rewinding everyone's. The company needs self-service onboarding, a margin it can measure per tier and single-tenant recovery [@mtsaas-handbook-a7].

Why now: onboarding takes an operator about two days per tenant and signed tenants are waiting; three regulated deals were lost last year for want of a dedicated database in the customer's region; and one tenant's year-end export slowed every tenant for an afternoon [@mtsaas-assumptions]. Each month on the current model adds tenants to a database that has to be split, and the tenancy model is expensive to change once tenant data exists [@mtsaas-handbook-11-7].

<!-- standards -->

# Business Goals and Drivers {#sec-business_goals_and_drivers}

- **Grow without a person per tenant:** onboarding becomes a self-service workflow.
- **Win and keep regulated customers:** isolation and data location that the customer's auditor can verify.
- **Know the margin:** cost measured per tenant and compared with revenue per tier.
- **Recover one tenant:** restore a tenant's data without touching the others.

# Scope {#sec-scope}

In scope are the tenancy model of every layer, tenant context, fair capacity, the control plane, deployment stamps and release rings. Out of scope are the product's case-management features and its pricing, except for the three tiers the design maps to: Standard, Business and Regulated (illustrative).

# Stakeholders and Concerns {#sec-stakeholders_and_concerns}

<!-- vision-stakeholder-map -->

# Constraints {#sec-constraints}

- One release for all tenants; tenant-specific behaviour only through declared options.
- Regulated tenants' data, keys and backups stay in the region their contract names.
- The existing pooled database keeps serving standard tenants during the change.

# Principles That Apply {#sec-principles_that_apply}

The principles document holds the full set. Three shape this vision most: tenancy is decided per layer, tenant context is enforced below the code, and the control plane can fail without stopping tenants [@mtsaas-handbook-11-7].

# Baseline Architecture Summary {#sec-baseline_architecture}

One deployment serves every tenant from a shared database with a tenant column that application code filters on. Onboarding and offboarding are scripts an operator runs. A restore rewinds the whole database. There are no per-tenant limits, so one tenant's large export slows everyone. The baseline is a simplified illustration.

# Target Architecture Vision {#sec-target_vision}

Stateless compute is pooled for all tenants. Standard and Business tenants share a database with row-level policies; Regulated tenants have dedicated databases and keys in the required region, on separate deployment stamps [@mtsaas-handbook-a7]. @fig-vision-target shows one stamp and the control plane beside it. Quotas per tier apply at the entry point and on report generation, and heavy exports run on a separate worker pool [@mtsaas-handbook-a7].

```diagram
type: c4-container
id: fig-vision-target
title: "A deployment stamp and the control plane"
alt: "Tenant users call the identity gateway, which resolves the tenant and its tier from the tenant registry and applies the tier's quota before passing requests to the case API; the case API reads and writes the pooled database under row-level policies; the control plane's onboarding workflow registers tenants in the registry and creates them in the database."
orientation: landscape
legend: auto
contrast: aa
boundaries:
  - {id: control, label: "Control plane", contains: [registry, onboarding]}
  - {id: stamp, label: "Deployment stamp", contains: [gateway, api, db]}
elements:
  - {id: users, kind: person, label: "Tenant users", description: "Staff of a customer", at: [1, 0]}
  - {id: gateway, kind: container, label: "Identity gateway", technology: "Kubernetes Ingress", description: "Tenant context, quotas", icon: k8s/ingress, at: [1, 1]}
  - {id: api, kind: container, label: "Case API", technology: "Kubernetes Deployment", description: "Pooled for all tiers", icon: k8s/deployment, at: [1, 2]}
  - {id: db, kind: database, label: "Pooled database", technology: "Managed PostgreSQL", description: "Row-level policies", at: [1, 3]}
  - {id: registry, kind: database, label: "Tenant registry", technology: "Versioned configuration", description: "Tier, stamp, options", at: [0, 1]}
  - {id: onboarding, kind: container, label: "Onboarding workflow", technology: "Resumable workflow", description: "Resources, keys, quotas", at: [0, 3]}
relations:
  - {from: users, to: gateway, label: "Requests", technology: "HTTPS"}
  - {from: gateway, to: registry, label: "Resolves tenant", technology: "Cached read"}
  - {from: gateway, to: api, label: "Requests with tenant", technology: "HTTPS"}
  - {from: api, to: db, label: "Reads and writes", technology: "SQL"}
  - {from: onboarding, to: registry, label: "Registers tenants", technology: "HTTPS"}
  - {from: onboarding, to: db, label: "Creates tenant", technology: "SQL"}
```

Pooled stamps run in Azure West Europe; a regulated stamp runs in the region its tenants' contracts name, such as North Europe, with the same containers and a dedicated database and keys (illustrative regions). Each stamp is sized to a tested maximum and acts as a fault-isolation cell [@mtsaas-handbook-a7]: a pooled stamp is load-tested to 250 tenants and filled to 200, and a regulated stamp holds up to 10 (illustrative). Changes roll out by rings, beginning with internal tenants and ending with regulated stamps.

Today's single database holds about 780 pooled tenants, more than three times the tested maximum of a stamp. The target therefore has four pooled stamps of about 195 tenants each: the current deployment becomes the first, and about 585 tenants move to three new ones.

These counts place the tenants of today and leave little room. Four pooled stamps have about 20 free places, and two regulated stamps have none. The fifth pooled stamp is ordered when fewer than 20 places are left. The third regulated stamp is ordered when the next regulated contract enters negotiation, in the region that contract names. A full one costs about EUR 90,000 a year, against about EUR 500,000 a year from an average regulated tenant [@mtsaas-assumptions].

# Value Proposition and KPIs {#sec-value_proposition_and_kpis}

| KPI | Baseline | Target | Verification |
| :--- | :--- | :--- | :--- |
| Onboarding | Manual steps by an operator | Self-service, resumable workflow | An onboarding run from an empty state |
| Single-tenant restore | Not possible without rewinding all tenants | RTO 4 h, RPO 15 min pooled; RTO 1 h, RPO 5 min regulated (illustrative) | Quarterly restore of one tenant, measured |
| Noisy tenant | Slows every tenant | Others stay within their objectives | Load test of one tenant beyond its quota |
| Cost per tier | Unknown | Reported monthly per tenant and tier | Cost report |

The verification column follows the handbook's list [@mtsaas-handbook-a7].

# Risks and Mitigations {#sec-risks}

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

# Transition and Investment {#sec-transition}

The change runs in three phases, each one leaving the product in a state it can stay in [@mtsaas-assumptions]:

| Phase | When | What it delivers | Exit measure |
| :--- | :--- | :--- | :--- |
| 1 Foundations | 2027 Q1–Q2 | Identity gateway with tenant context and quotas; row-level policies enforcing; onboarding as a resumable workflow | A Standard tenant onboarded with no operator; noisy-tenant load test passed |
| 2 Stamps | 2027 Q2–Q3 | The tool that moves one tenant; the first regulated stamp in North Europe, then the second; per-tenant keys; the first new pooled stamp | Every regulated tenant on a regulated stamp; first regulated restore drill passed; new pooled tenants start on the new stamp |
| 3 Split, recovery and margin | 2027 Q3–Q4 | The other two pooled stamps, with 585 tenants moved in batches; single-tenant restore with the same tool; metering of requests, storage and job minutes; offboarding with deletion evidence | No stamp above 200 tenants; quarterly pooled restore within objective; cost per tier reported |

The plan ends with four pooled and two regulated stamps for the tenants of today; stamps for new tenants follow the rule above and are paid from their revenue. The investment is about 9,000 engineering hours over the year, about EUR 1.0 million, mostly from the platform team and two product teams [@mtsaas-assumptions]. Against it, the regulated deals lost last year were worth about EUR 1.2 million of annual recurring revenue together, and every Standard tenant onboarded without an operator saves about two days of work [@mtsaas-assumptions].

# Decision Requested {#sec-decision_requested}

The CEO and the board are asked, on 15 December 2026, to approve this vision and phase 1, with phases 2 and 3 approved at the exit of the phase before, on its measure. The architecture review board, which the CTO chairs, decides the RFC for the tenancy model; the CTO has approved the principles.

# Next Steps {#sec-next_steps}

1. Decide the RFC, with the tenancy model per layer and the quotas, on 17 December 2026.
2. Start phase 1 in January: row-level policies, the identity gateway, the onboarding workflow.
3. Retire the onboarding scripts once the workflow has onboarded every tier.
