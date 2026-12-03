---
title: "Architecture Vision: Multi-Tenant Case Management"
subtitle: "Pooled where it pays, separate where the contract says, managed as a product"
doc_type: arch-vision
initiative: "Tenancy and control plane programme"
sponsor: "Chief technology officer"
version: "1.0.0"
status: "Approved"
language: en
date: "2026-12-03"
diagram_style: cloud
data:
  stakeholders: "data/stakeholders.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Architecture review board"
    - "Security engineering"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Principal architect"
      changes: "First approved version"
---

# Problem and Opportunity {#sec-problem_and_opportunity}

A B2B case-management product serves about 800 tenants. Most are small; about twenty are regulated customers with contractual data-location and isolation terms [@mtsaas-handbook-a7]. Today every tenant shares one deployment, onboarding is a list of manual steps, and a tenant's data can only be restored by rewinding everyone's. The company needs self-service onboarding, a margin it can measure per tier and single-tenant recovery [@mtsaas-handbook-a7].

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
  - {id: db, kind: database, label: "Pooled database", technology: "PostgreSQL StatefulSet", description: "Row-level policies", icon: k8s/stateful-set, at: [1, 3]}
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
| Control-plane outage blocks tenants | Application plane caches tenant context; outage test under traffic |

# Next Steps {#sec-next_steps}

1. Record the tenancy model per layer and the quotas in an RFC.
2. Assess the current estate and decide what to retire.
3. Build the control plane's onboarding workflow and the first regulated stamp.
