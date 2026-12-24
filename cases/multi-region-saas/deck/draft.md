---
title: "Each tenant recovers in its own region, and drills measure how fast"
subtitle: "Multi-region SaaS resilience: recovery tiers, the standby decision and the drills"
author: "Platform architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-11"
topic: "Multi-region SaaS resilience"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Architecture review · multi-region SaaS
# Each tenant recovers in its own region, and drills measure how fast
Recovery tiers, the standby decision and what the drills measured

Note:
You approved the standby in March. Three parts: what the platform must guarantee, how it is built to recover, and what the first drills showed, including one that failed.

---

<!-- layout: section -->
# What the platform must guarantee
Regulated tenants, residency and recovery commitments

---

<!-- layout: cards -->
Kicker: Requirements
# Three commitments shape the design

## Recovery
- Each tenant has a defined RTO and RPO [@mrsaas-handbook-a2]
- Measured, not asserted [@mrsaas-handbook-a2]

## Residency
- Each tenant's records stay in the EU or in the UK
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
Kicker: Regions
# A warm standby protects EU records; backups protect the rest

```diagram
type: deployment
id: fig-deck-regions
title: "Regions and planes"
alt: "Global DNS routes EU tenants to the EU application plane and, after failover, to the EU warm standby; UK tenants go to the UK application plane; both planes send daily snapshots and a change log to vaults in an isolated backup account, one in the EU and one in the UK."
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
Kicker: Strategy per capability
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
Kicker: Standby decision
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
Kicker: Drills
# EU failover passes; the UK restore needs work

## EU regional failover
- Passed: 41 min against 1 h, 38 s of writes lost [@mrsaas-assumptions]
- Measured from the first alert, decision included

## UK restore
- Failed: 5 h 20 min against 4 hours [@mrsaas-assumptions]
- Two steps to fix; automating one is not enough

## Loss of the whole UK region
- No drill can pass: the provider has one UK region
- Records need a copy outside it

Note:
The risk register tracks the slow UK restore as an issue and its manual rebuild steps as technical debt. Restoring keys and secrets by hand took 1 h 40 min. Automated, the drill would still take 4 h 10 min, so the database restore has to be faster too.

---

<!-- layout: section -->
# What we ask the board
Fix the UK restore, and say plainly what it cannot cover

---

<!-- layout: cards -->
Kicker: Decision
# We ask the board for three approvals today

## The UK treatment
- Automate keys, speed up the database restore
- Repeat the drill on 17 February

## Loss of the UK region
- Daily copy outside it: about EUR 9,000 a year
- Contract states there is no recovery time

## The 2027 drills
- Most critical twice a year, others once
- Results shared with tenants' auditors

Source: [@mrsaas-assumptions]

Note:
The CEO has accepted the risk of losing the whole UK region, because the alternatives are a second provider or records outside the UK. The contract wording may cost us a renewal. The standby decision of March stands: active-active would cost about EUR 950,000 more over five years to avoid about EUR 175,000 more of outage cost [@mrsaas-assumptions].

---

<!-- layout: closing -->
# Next: the UK drill on 17 February 2027
Its result goes to every UK tenant, whatever it is
