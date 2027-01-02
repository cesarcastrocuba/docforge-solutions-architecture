# Each tenant recovers in its own region, and drills measure how fast

*Multi-region SaaS resilience: recovery tiers, the standby decision and the drills*

Platform architecture · 2026-12-11
# Each tenant recovers in its own region, and drills measure how fast

<sub>ARCHITECTURE REVIEW · MULTI-REGION SAAS</sub>

Recovery tiers, the standby decision and what the drills measured

<details>
<summary>Speaker notes</summary>

You approved the standby in March. Three parts: what the platform must guarantee, how it is built to recover, and what the first drills showed, including one that failed.

</details>

## What the platform must guarantee

Regulated tenants, residency and recovery commitments

<sub>REQUIREMENTS</sub>

## Three commitments shape the design

### Recovery

- Each tenant has a defined RTO and RPO
- Measured, not asserted

### Residency

- Each tenant's records stay in the EU or in the UK
- Replicas and backups too

### Isolation

- No tenant reads another's records
- Evidence for auditors on every release

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

<details>
<summary>Speaker notes</summary>

The recovery values themselves are illustrative in this example; the BCDR plan lists them per capability.

</details>

## How the platform recovers

One model, a strategy per capability

<sub>REGIONS</sub>

## A warm standby protects EU records; backups protect the rest

<a id="fig-deck-regions"></a>

![Global DNS routes EU tenants to the EU application plane and, after failover, to the EU warm standby; UK tenants go to the UK application plane; both planes send daily snapshots and a change log to vaults in an isolated backup account, one in the EU and one in the UK.](draft_files/diagram-1.svg)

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd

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

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd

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
- Measured from the first alert, decision included

### UK restore

- Failed: 5 h 20 min against 4 hours
- Two steps to fix; automating one is not enough

### Loss of the whole UK region

- No drill can pass: the provider has one UK region
- Records need a copy outside it

Source: DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The risk register tracks the slow UK restore as an issue and its manual rebuild steps as technical debt. Restoring keys and secrets by hand took 1 h 40 min. Automated, the drill would still take 4 h 10 min, so the database restore has to be faster too.

</details>

## What we ask the board

Fix the UK restore, and say plainly what it cannot cover

<sub>DECISION</sub>

## We ask the board for three approvals today

### The UK treatment

- Automate keys, speed up the database restore
- Repeat the drill on 17 February

### Loss of the UK region

- Daily copy outside it: about EUR 9,000 a year
- Contract states there is no recovery time

### The 2027 drills

- Most critical twice a year, others once
- Results shared with tenants' auditors

Source: DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The CEO has accepted the risk of losing the whole UK region, because the alternatives are a second provider or records outside the UK. The contract wording may cost us a renewal. The standby decision of March stands: active-active would cost about EUR 950,000 more over five years to avoid about EUR 175,000 more of outage cost.

</details>

## Next: the UK drill on 17 February 2027

Its result goes to every UK tenant, whatever it is
