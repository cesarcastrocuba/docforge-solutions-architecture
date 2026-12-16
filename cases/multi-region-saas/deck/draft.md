# Each tenant recovers in its own region, at the speed it pays for

*Multi-region SaaS resilience: recovery tiers, the standby decision and the drills*

Platform architecture · 2026-12-03
# Each tenant recovers in its own region, at the speed it pays for

<sub>ARCHITECTURE REVIEW · MULTI-REGION SAAS</sub>

Recovery tiers, the standby decision and what the drills measured

<details>
<summary>Speaker notes</summary>

Three parts: what the platform must guarantee, how it is built to recover, and whether the drills prove it.

</details>

## What the platform must guarantee

Regulated tenants, residency and recovery commitments

<sub>REQUIREMENTS</sub>

## Three commitments shape the design

### Recovery

- Each tenant has a defined RTO and RPO
- Measured, not asserted

### Residency

- Each tenant's records stay in its home region
- Replicas and backups too

### Isolation

- No tenant reads another's records
- Evidence for auditors on every release

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

The recovery values themselves are illustrative in this example; the BCDR plan lists them per capability.

</details>

## How the platform recovers

One model, a strategy per capability

<sub>REGIONS</sub>

## A warm standby protects EU records; backups protect the rest

<a id="fig-deck-regions"></a>

![Global DNS routes EU tenants to the EU application plane and, after failover, to the EU warm standby; UK tenants go to the UK application plane; both planes send daily backups to an isolated backup account.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Regions and planes

<details>
<summary>Speaker notes</summary>

The same model draws every view in the reference architecture and the BCDR plan.

</details>

<sub>STRATEGY PER CAPABILITY</sub>

## Each capability gets the cheapest strategy that meets its tier

| Capability | Strategy | Recovery time | Data loss |
|:--- |:--- |:--- |:--- |
| EU records | Warm standby | Minutes | Seconds to minutes |
| UK records | Point-in-time restore | Hours | Minutes |
| Tenant management | Backup and restore | Hours | Hours |
| Imports and exports | Backup and restore | Hours | Hours |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd

<details>
<summary>Speaker notes</summary>

The ranges are the handbook's typical values for each strategy; the plan's own objectives sit inside them.

</details>

<sub>STANDBY DECISION</sub>

## Warm standby, not active-active, for EU records

| Criterion | Warm standby | Active-active |
|:--- |:--- |:--- |
| Recovery time and data loss | Minutes, seconds to minutes | Near zero |
| Writes | One region writes | Conflict handling across regions |
| Five-year cost (illustrative) | Lower | More than twice as much |
| Verdict | Chosen | Review trigger |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

Revisit active-active when a tenant tier needs a shorter recovery point, or when a drill shows the standby misses its objective.

</details>

## Do the drills prove it?

Backups never restored are unverified recovery plans

<sub>DRILLS</sub>

## EU failover passes; the UK restore needs work

### EU regional failover

- Passed: 41 min against 1 h, 38 s of writes lost
- Run from code, measured end to end

### UK restore

- Failed: 5 h 20 min against 4 hours
- Automate the manual rebuild steps, then repeat

### Control plane down

- Tenants keep working without it
- Tested under tenant traffic

Source: DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The risk register tracks the slow UK restore as an issue and its manual rebuild steps as technical debt. The step that failed is restoring keys and secrets, still partly by hand.

</details>

## What we ask the board

A budget for the standby, and drills as planned work

<sub>DECISION</sub>

## We ask the board for three approvals today

### The standby budget

- Warm standby for EU records
- Build once, run with drills included

### The UK treatment

- Automate the keys and secrets restore
- Repeat the drill in February

### The drill calendar

- Most critical twice a year, others once
- Results shared with tenants' auditors

Source: DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The TCO shows active-active would cost about EUR 950,000 more over five years to avoid about EUR 175,000 more of outage cost. A failed drill is reported with its treatment, not hidden.

</details>

## Recover by tier, keep data at home, measure every claim

Next: automate the UK rebuild and repeat its drill
