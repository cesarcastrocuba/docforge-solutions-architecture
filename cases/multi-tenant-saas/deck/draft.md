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
alt: "Three columns of capabilities coloured by maturity: tenant isolation sits in the middle, service operations and tenant lifecycle lower, with offboarding and single-tenant restore at level 1."
heat_scale: maturity
legend: auto
capabilities:
  - {id: lifecycle, name: Tenant lifecycle, level: 1, heat: 2}
  - {id: onboarding, name: Onboarding, level: 2, parent: lifecycle, heat: 2}
  - {id: offboarding, name: Offboarding, level: 2, parent: lifecycle, heat: 1}
  - {id: isolation, name: Tenant isolation, level: 1, heat: 3}
  - {id: capacity, name: Fair capacity, level: 2, parent: isolation, heat: 2}
  - {id: operations, name: Service operations, level: 1, heat: 2}
  - {id: rings, name: Ring rollout, level: 2, parent: operations, heat: 3}
  - {id: restore, name: Single-tenant restore, level: 2, parent: operations, heat: 1}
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

<!-- layout: closing -->
# Decide per layer, enforce below the code, prove it every quarter
Next: the control plane's onboarding workflow and the first regulated stamp
