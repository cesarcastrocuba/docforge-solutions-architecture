---
title: "Each tenant recovers in its own region, at the speed it pays for"
subtitle: "Multi-region SaaS resilience: recovery tiers, the standby decision and the drills"
author: "Platform architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-03"
topic: "Multi-region SaaS resilience"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Architecture review · multi-region SaaS
# Each tenant recovers in its own region, at the speed it pays for
Recovery tiers, the standby decision and what the drills measured

Note:
Three parts: what the platform must guarantee, how it is built to recover, and whether the drills prove it.

---

<!-- layout: section -->
# What the platform must guarantee
Regulated tenants, residency and recovery commitments

---

<!-- layout: cards -->
Kicker: 1 · Requirements
# Three commitments shape the design

## Recovery
- Each tenant has a defined RTO and RPO [@mrsaas-handbook-a2]
- Measured, not asserted [@mrsaas-handbook-a2]

## Residency
- Each tenant's records stay in its home region
- Replicas and backups too

## Isolation
- No tenant reads another's records
- Evidence for auditors on every release

Note:
The recovery values themselves are illustrative in this example; the BCDR plan lists them per capability.

---

<!-- layout: section -->
# How the platform recovers
One model, a strategy per capability

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · Regions
# A warm standby protects EU records; backups protect the rest

```diagram
type: deployment
id: fig-deck-regions
title: "Regions and planes"
alt: "Global DNS routes EU tenants to the EU application plane and, after failover, to the EU warm standby; UK tenants go to the UK application plane; both planes send daily backups to an isolated backup account."
orientation: landscape
spacing: auto
contrast: aa
relation_labels: hidden
model: ../model/saas.yaml
view: {level: 2, exclude: [users, idp, control-net]}
min_text: 8
```

Note:
The same model draws every view in the reference architecture and the BCDR plan.

---

<!-- layout: comparison -->
Kicker: 2 · Strategy per capability
# Each capability gets the cheapest strategy that meets its tier

| Capability | Strategy | Recovery time | Data loss |
| :--- | :--- | :--- | :--- |
| EU records {.highlight} | Warm standby | Minutes | Seconds to minutes |
| UK records | Point-in-time restore | Hours | Minutes |
| Tenant management | Backup and restore | Hours | Hours |
| Imports and exports | Backup and restore | Hours | Hours |

Source: [@mrsaas-handbook-12-4-2]

Note:
The ranges are the handbook's typical values for each strategy; the plan's own objectives sit inside them.

---

<!-- layout: comparison -->
Kicker: 2 · Standby decision
# Warm standby, not active-active, for EU records

| Criterion | Warm standby | Active-active |
| :--- | :--- | :--- |
| Recovery time and data loss | Minutes, seconds to minutes | Near zero |
| Writes | One region writes | Conflict handling across regions |
| Five-year cost (illustrative) | Lower | More than twice as much |
| Verdict {.highlight} | Chosen | Review trigger |

Source: [@mrsaas-handbook-a2]

Note:
Revisit active-active when a tenant tier needs a shorter recovery point, or when a drill shows the standby misses its objective.

---

<!-- layout: section -->
# Do the drills prove it?
Backups never restored are unverified recovery plans

---

<!-- layout: cards -->
Kicker: 3 · Drills
# EU failover passes; the UK restore needs work

## EU regional failover
- Passed: 41 min against 1 h, 38 s of writes lost [@mrsaas-assumptions]
- Run from code, measured end to end

## UK restore
- Failed: 5 h 20 min against 4 hours [@mrsaas-assumptions]
- Automate the manual rebuild steps, then repeat

## Control plane down
- Tenants keep working without it
- Tested under tenant traffic

Note:
The risk register tracks the slow UK restore as an issue and its manual rebuild steps as technical debt. The step that failed is restoring keys and secrets, still partly by hand.

---

<!-- layout: section -->
# What we ask the board
A budget for the standby, and drills as planned work

---

<!-- layout: cards -->
Kicker: 4 · Decision
# We ask the board for three approvals today

## The standby budget
- Warm standby for EU records
- Build once, run with drills included

## The UK treatment
- Automate the keys and secrets restore
- Repeat the drill in February

## The drill calendar
- Most critical twice a year, others once
- Results shared with tenants' auditors

Source: [@mrsaas-assumptions]

Note:
The TCO shows active-active would cost about EUR 950,000 more over five years to avoid about EUR 175,000 more of outage cost [@mrsaas-assumptions]. A failed drill is reported with its treatment, not hidden.

---

<!-- layout: closing -->
# Recover by tier, keep data at home, measure every claim
Next: automate the UK rebuild and repeat its drill
