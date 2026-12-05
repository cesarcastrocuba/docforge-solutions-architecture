---
title: "Pooled where it pays, separate where the contract says"
subtitle: "Multi-tenant case management: tenancy per layer, a control plane and release rings"
author: "Platform architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-03"
topic: "Multi-tenant SaaS"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Architecture review · multi-tenant SaaS
# Pooled where it pays, separate where the contract says
Tenancy per layer, a control plane and release rings

Note:
About 800 tenants, about twenty of them regulated [@mtsaas-handbook-a7]. Three parts: the tenancy model, where the capabilities stand, and how changes reach tenants.

---

<!-- layout: section -->
# Tenancy is a choice per layer
Not one answer for the whole product

---

<!-- layout: comparison -->
Kicker: 1 · Tenancy model
# Regulated tenants get their own data; everyone shares the compute

| Layer | Standard and Business | Regulated |
| :--- | :--- | :--- |
| Compute | Pooled | Pooled within its stamp |
| Database | Pooled, row-level policies | Dedicated, in the contract's region |
| Keys | Per stamp | Per tenant |
| Stamp {.highlight} | Pooled stamp | Regulated stamp |

Source: [@mtsaas-handbook-a7]

Note:
Tiers and the split are illustrative; the RFC records the full table and the quotas.

---

<!-- layout: cards -->
Kicker: 1 · What makes pooling safe
# A pool is only as safe as its least careful query

## Verified context
- Tenant from the token and the registry
- Carried through events and jobs [@mtsaas-handbook-11-7]

## Fails closed
- Row-level policies in the store
- A query without tenant returns an error

## Stated capacity
- Quotas per tier at the entry point
- Exports on their own worker pool

---

<!-- layout: section -->
# Where the capabilities stand
Case work is mature; tenant lifecycle is not

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · Capability maturity
# Tenant lifecycle and single-tenant restore are the gaps

```diagram
type: capability-map
id: fig-deck-capabilities
title: "Tenant capabilities by maturity (illustrative)"
alt: "Four columns of capabilities coloured by maturity: case work is the most mature; tenant isolation sits in the middle; service operations and tenant lifecycle are lower, with tier change, offboarding, crypto-shredding and single-tenant restore at level 1."
heat_scale: maturity
legend: auto
min_text: 9
capabilities:
  - {id: case-work, name: Case work, level: 1, heat: 4}
  - {id: case-intake, name: Case intake, level: 2, parent: case-work, heat: 4}
  - {id: case-search, name: Case search, level: 2, parent: case-work, heat: 3}
  - {id: reporting, name: Reporting and export, level: 2, parent: case-work, heat: 2}
  - {id: tenant-lifecycle, name: Tenant lifecycle, level: 1, heat: 2}
  - {id: onboarding, name: Onboarding, level: 2, parent: tenant-lifecycle, heat: 2}
  - {id: tier-change, name: Tier change, level: 2, parent: tenant-lifecycle, heat: 1}
  - {id: offboarding, name: Offboarding, level: 2, parent: tenant-lifecycle, heat: 1}
  - {id: crypto-shred, name: Crypto-shredding, level: 3, parent: offboarding, heat: 1}
  - {id: tenant-isolation, name: Tenant isolation, level: 1, heat: 3}
  - {id: context, name: Tenant context, level: 2, parent: tenant-isolation, heat: 3}
  - {id: fair-capacity, name: Fair capacity, level: 2, parent: tenant-isolation, heat: 2}
  - {id: residency, name: Data residency, level: 2, parent: tenant-isolation, heat: 3}
  - {id: service-ops, name: Service operations, level: 1, heat: 2}
  - {id: ring-rollout, name: Ring rollout, level: 2, parent: service-ops, heat: 3}
  - {id: tenant-restore, name: Single-tenant restore, level: 2, parent: service-ops, heat: 1}
  - {id: metering, name: Usage metering, level: 2, parent: service-ops, heat: 2}
```

---

<!-- layout: section -->
# How a change reaches tenants
Rings, from internal to regulated

---

<!-- layout: content -->
Kicker: 3 · Release rings
# A release reaches the regulated stamps last

```diagram
type: units
id: fig-deck-rings
title: "Stamps on the new release after each ring"
alt: "After ring 1 only the internal stamp runs the new release; after ring 2 one pooled stamp joins it; after ring 3 all four pooled stamps; after ring 4 the two regulated stamps as well."
unit: "one stamp"
note: "illustrative"
steps: ["1 internal", "2 one pooled", "3 all pooled", "4 regulated"]
series:
  - {label: "Internal", counts: [1, 1, 1, 1]}
  - {label: "Pooled", counts: [0, 1, 4, 4]}
  - {label: "Regulated", counts: [0, 0, 0, 2]}
```

Note:
Each stamp is sized to a tested maximum and acts as a fault-isolation cell, so a defect stops at the stamp where it appears.

---

<!-- layout: section -->
# What we ask the board
Three phases next year, approved one at a time

---

<!-- layout: cards -->
Kicker: 4 · Phases
# Each phase leaves the product in a state it can stay in

## 1 Foundations
- Tenant context and quotas at the gateway
- Onboarding without an operator

## 2 Regulated stamps
- Dedicated data and keys in the contract's region
- Regulated tenants moved one by one

## 3 Recovery and margin
- One tenant restored without the others
- Cost to serve per tier

Source: [@mtsaas-assumptions]

Note:
The investment is about EUR 1.0 million over 2027; the regulated deals lost last year were worth about EUR 1.2 million of annual recurring revenue together [@mtsaas-assumptions]. Each later phase is approved at the exit of the phase before, on its measure.

---

<!-- layout: closing -->
# Decide per layer, enforce below the code, prove it every quarter
Next: the control plane's onboarding workflow and the first regulated stamp
