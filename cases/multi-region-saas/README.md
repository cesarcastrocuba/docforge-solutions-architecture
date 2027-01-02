# Multi-region SaaS resilience

This is the brief the client hands to the solutions architect in January 2026. Requirements marked
*(handbook A.2)* come from the source case; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Lumenvault sells a records platform to regulated organisations: pension funds,
insurers, clinical research organisations and public bodies that must keep
records for years, prove who changed them, and produce them on demand for an
auditor *(assumed)*. It serves 150 tenants, 120 in the European Union and 30 in
the United Kingdom *(assumed)*, from one cloud provider.

The company has 140 employees, of whom 45 are in engineering, organised in five
product teams and one platform team of eight that also runs operations
*(assumed)*. Revenue is subscription-based, about EUR 22 million a year, and the
ten largest tenants pay about 40% of it *(assumed)*.

## 2. Business context and drivers

- **Tenant contracts are getting stricter.** Since DORA applies to its financial
  tenants' ICT providers, those tenants ask for recovery objectives in contract
  and for evidence that they are met *(assumed)*. Two renewals in 2025 asked for
  a recovery drill report.
- **An outage taught a lesson.** In April 2025 a regional outage of the cloud
  provider left the EU platform unavailable for five hours; the company had no
  tested failover and waited for the provider *(assumed)*.
- **Residency is a sales condition.** UK public bodies and several EU tenants will
  sign only if their records never leave their home jurisdiction *(handbook A.2)*.
- **Auditors want evidence, not promises** *(handbook A.2)*: isolation between
  tenants and recovery that has been shown to work.

## 3. Current state

| Area | Today |
| --- | --- |
| Regions | One EU region serving every EU tenant; one UK region serving UK tenants |
| Recovery | Daily database snapshots in the same account as production; never restored in full |
| Control plane | Tenant management runs in the EU region; when it is down, UK onboarding stops |
| Tenant routing | One DNS name per region, changed by hand |
| Drills | None recorded |
| Recovery objectives | Not defined per capability; contracts promise "best effort" |

## 4. The problem

One recovery strategy for the whole platform fails either way: active-active
everywhere costs too much and makes every write harder, and backup and restore
everywhere misses the objectives of the busiest capability *(handbook A.2)*.
Residency forbids the easy fix of replicating everything to wherever capacity is.
A failure in tenant management must not stop tenants already running. And a
recovery plan that has never been rehearsed is not evidence: backups that have
never been restored are unverified recovery plans.

The CEO's question: *what recovery can we promise each tenant in contract, at what
cost, and how do we prove it to their auditors?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Contractual recovery | RTO and RPO per capability, as in the BCDR plan | Met in drills, every capability |
| Evidence | Drills with measured results | One drill per capability per year; tier 1 twice a year *(assumed)* |
| Residency | Records, replicas or backups outside the tenant's home jurisdiction (EU or UK) | None |
| Isolation | Requests that read another tenant's records | None, shown by tests |
| Control-plane independence | Tenant traffic lost when tenant management is down | None |
| Cost | Five-year cost of the recovery design | Within the budget the board sets after the TCO |

## 6. Scope

**In scope:** the regional application planes, the control plane, tenant routing,
the data stores and their backups, recovery strategies per capability, drills, the
recovery cost, and the risks to the recovery design.

**Out of scope:** the product's features; tenants' own identity providers; a
second cloud provider; regions outside the EU and the UK.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| CEO (sponsor) | Recovery the company can promise and afford | Approves the recovery budget (A) |
| CTO | A design the teams can run | Approves the reference architecture (A) |
| Head of reliability engineering | Failover from code, drills the team can run | Owns the BCDR plan (R) |
| Chief information security officer | Isolation, backups out of an attacker's reach | Approves the backup design (A) |
| Data protection officer | Residency for every copy of the data | Consulted on every replica and backup (C) |
| Head of customer success | Contract terms tenants accept | Consulted on recovery objectives (C) |
| CFO | Five-year cost | Consulted on the TCO (C) |
| Tenants and their auditors | Evidence of recovery and isolation | Informed by drill reports (I) |

## 8. Requirements

**Recovery objectives per capability** *(assumed, from the BCDR plan)*:

| Capability | Tier | RTO | RPO |
| --- | --- | --- | --- |
| EU records service | 1 | 1 h | 5 min |
| Global DNS routing | 1 | 15 min | 0 |
| UK records service | 2 | 4 h | 15 min |
| Tenant management | 2 | 8 h | 1 h |
| Imports and exports | 3 | 24 h | 24 h |

The recovery time counts from the first alert to tenants working again, so it includes the
time taken to decide *(assumed)*. Contracts, the BCDR plan and the drills use this one clock.

**Quality requirements, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Recoverability | Each capability meets its RTO and RPO, shown by a drill |
| 2 | Isolation | No request reads another tenant's records *(handbook A.2)* |
| 3 | Residency | A tenant's records stay in its home jurisdiction, the EU or the UK, in every copy *(handbook A.2)* |
| 4 | Availability | Tenants keep working with the control plane down *(handbook A.2)* |
| 5 | Graceful degradation | Imports and exports shed load before interactive requests do *(handbook A.2)* |

## 9. Constraints

- **Technical:** one cloud provider; two EU regions and one UK region available to
  the company *(assumed)*.
- **Regulatory:** residency by jurisdiction; DORA obligations of financial
  tenants passed through in contract.
- **Organisational:** one platform team of eight runs operations and drills.
- **Commercial:** the recovery design must fit a budget the board sets after
  comparing warm standby with active-active.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- Regulated tenants accept losing up to five minutes of EU data on a regional
  failover.
- A second UK region is not available, so a lost UK service is rebuilt in the same
  region.
- Backups in a separate account with their own keys are out of reach of a stolen
  production credential.

Open questions:

1. Will any tenant pay for a shorter recovery point than five minutes?
2. If the provider opens a second UK region, does UK move to warm standby?
3. Who signs a drill report for tenants' auditors: the head of reliability engineering or the CTO?

## 11. What is asked of the architect

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Reference architecture | CTO, product and platform teams | Which building blocks every regional deployment uses |
| BCDR plan | Head of reliability engineering, CISO, tenants' auditors | What each capability may lose, how it recovers, what the drills showed |
| Risk register | CTO, CISO | What could defeat the recovery design, and who treats it |
| Total cost of ownership | CEO, CFO | Warm standby or active-active for EU records |
| Stakeholder deck | Board | What the first drills showed, and what the UK still needs |

| Document or event | Date |
| --- | --- |
| Reference architecture and risk register, first versions | 6 March 2026 |
| Total cost of ownership; budget approved by the board | 20 and 26 March 2026 |
| BCDR plan, first version | 10 April 2026 |
| Standby, backup account and failover code built | April to August 2026 |
| First drills | September to November 2026 |
| Reference architecture, BCDR plan and risk register updated with the results | 4 December 2026 |
| Stakeholder deck to the board | 11 December 2026 |

## How the documents answer the brief

1. **Separate the control plane from the application plane.** Tenant management
   onboards and configures tenants; each regional application plane serves its
   tenants and keeps working when the control plane is unavailable.
2. **Keep residency by placement.** A tenant's records have one primary
   database, in the tenant's home region, and every replica and backup stays in the same
   jurisdiction: the EU or the UK. Global DNS sends each tenant to its home region.
3. **Choose recovery per capability.** EU records run active-passive with a warm
   standby, a scaled-down API and an asynchronous replica promoted on failover.
   With one UK region, a lost UK service is restored from backup into a clean
   account in that region. If the whole region is lost, nothing can be rebuilt until
   the provider returns it; the contract says so.
4. **Isolate the backups.** An immutable daily snapshot and a log of row changes copied
   every five minutes live in a separate account, one vault in the EU and one in
   the UK, with their own credentials and keys. A restore goes to a point in time. A
   corruption replicated to the standby, or a stolen production credential, cannot
   reach them.
5. **Prove it with drills.** Every capability has a drill that measures its
   recovery time and data loss. The failover runs from code: promote the replica,
   scale out the standby, move EU tenants in DNS, run tenant smoke tests.

## Trade-offs accepted

- Active-active for EU records would bring recovery time and data loss near zero,
  but it complicates writes, identity, replication and failover. Over five years
  it costs more than twice the warm standby, and the outage cost it avoids is
  smaller than the difference. It is revisited if tenants need a shorter recovery
  point.
- The warm standby loses seconds to minutes of data on failover, which regulated
  tenants must accept in their contracts.
- The warm standby costs slightly more than the outage cost it is expected to
  avoid. The company buys it because tenants' contracts require the objective.

## What the drills found

The UK restore drill of October 2026 failed: 5 hours 20 minutes from the first alert,
against an objective of 4 hours. Restoring keys and secrets by hand took 1 hour 40 minutes. The team's
first treatment automated only that step, and the arithmetic in the BCDR plan shows
why it was not enough: with the keys restored in 30 minutes, the same drill would
still have taken 4 hours 10. The treatment now covers the database restore too, and
the drill is repeated in February 2027.

The drill also raised a question nobody had asked. It rebuilt the service in the UK
region, which works only while that region works. The documents now treat the loss of
the whole UK region as a separate scenario, with a copy of the records outside the
region, no recovery time in the contract, and a risk that the CEO accepted by name.

## What happened next

The board met on 11 December 2026 and approved the UK treatment, the copy outside the
region and the drills for 2027. One UK public body read the new contract wording and
renewed for one year instead of three *(assumed)*. It wants to see the February drill
first.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Context | The platform, its tenants and their identity providers | Reference architecture, overview |
| C4 level 2: containers | Records API, workers, queue, tenant database, control plane | Reference architecture, overview |
| Deployment | Regions and planes: EU primary, EU standby, UK, backup account | Reference architecture and deck |
| Deployment, one region | Inside the EU primary region, generic and on AWS | Reference architecture |
| Data copies | The EU tenant database and its copies | BCDR plan |
| Runtime | The EU regional failover, step by step | BCDR plan |

## Tech stack of the design

The reference architecture names the building blocks; the handbook leaves the
cloud open, and one view draws the EU primary region on AWS as an illustration.

| Building block | Solution | On AWS (illustration) |
| --- | --- | --- |
| Tenant routing | Health-checked global DNS | Route 53 |
| Regional application plane | Records API and workers on containers, with a work queue that sheds load | Application Load Balancer with WAF, Fargate, SQS |
| Tenant data store | Managed relational database, one primary per region | Aurora PostgreSQL |
| Regional recovery | Warm standby in the EU secondary region | A second EU region |
| Isolated backup | Immutable daily snapshots and a change log in a separate account | AWS Backup and S3 Object Lock in a separate account |
| Tenant control plane | Tenant management service with idempotent onboarding, from infrastructure as code | — |


## Provenance

Derived from Appendix A.2 of the *Solutions Architecture Handbook* by Franz César
Castro Cuba, release v6.14.0, with sections 11.7.4 and 12.4.2 that it cites, under
CC BY-SA 4.0. Lumenvault, its people and every figure marked *(assumed)* are
fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)

## Documents

- [Business Continuity and Disaster Recovery Plan: Tenant Records Platform](bcdr/draft.md)
- [Each tenant recovers in its own region, and drills measure how fast](deck/draft.md)
- [Reference Architecture: Multi-Region Tenant Records Platform](reference-arch/draft.md)
- [Risk Register: Multi-Region Tenant Records Platform](risk-register/draft.md)
- [Total Cost of Ownership: EU Records Recovery Strategy](tco/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/appendices/appendix-a-worked-architecture-cases.html), section A.2.
