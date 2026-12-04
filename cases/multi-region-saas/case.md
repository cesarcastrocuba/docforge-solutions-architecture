---
title: Multi-region SaaS resilience
summary: A B2B records platform for regulated tenants chooses its recovery strategy per capability, keeps each tenant's data in its home region, and proves its recovery times by drills.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.2"
---
# Multi-region SaaS resilience

A B2B SaaS platform keeps records for regulated tenants in the European Union and
the United Kingdom. Each tenant has recovery time and recovery point objectives,
its data must stay in its home region, and auditors ask for evidence of isolation
and recovery, not promises.

## The problem

One recovery strategy for the whole platform fails either way: active-active
everywhere costs too much and makes every write harder, and backup and restore
everywhere misses the objectives of the busiest capability. Residency forbids the
easy fix of replicating everything to wherever capacity is. A failure in tenant
management must not stop the tenants already running. And a recovery plan that
has never been rehearsed is not evidence: backups that have never been restored
are unverified recovery plans.

## What the design must meet

Recovery objectives per capability, from the BCDR plan. The figures are
illustrative.

| Capability | Tier | RTO | RPO | Strategy |
| --- | --- | --- | --- | --- |
| EU records service | 1 | 1 h | 5 min | Warm standby in a second EU region |
| Global DNS routing | 1 | 15 min | 0 | Multi-site |
| UK records service | 2 | 4 h | 15 min | Restore from backup into a rebuilt region |
| Tenant management | 2 | 8 h | 1 h | Restore from backup |
| Imports and exports | 3 | 24 h | 24 h | Restore from backup |

Beyond recovery: no request reads another tenant's records, tenants keep working
with the control plane down, and imports and exports shed load before
interactive requests do.

## The solution, step by step

1. **Separate the control plane from the application plane.** Tenant management
   onboards and configures tenants; each regional application plane serves its
   tenants and keeps working when the control plane is unavailable.
2. **Keep residency by placement.** A tenant's records live in one region's
   database, and no service, replica or backup writes them elsewhere. Global DNS
   sends each tenant to its home region.
3. **Choose recovery per capability.** EU records run active-passive with a warm
   standby, a scaled-down API and an asynchronous replica promoted on failover.
   With one UK region, UK records restore from backup into a rebuilt region.
4. **Isolate the backups.** Immutable daily backups live in a separate account
   with their own credentials and keys, so a corruption replicated to the standby,
   or a stolen production credential, cannot reach them.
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

## What the drills found

The latest UK restore drill failed: rebuilding the region and restoring the
database took longer than the 4-hour objective. Part of the rebuild is still run
by hand, which the risk register records as technical debt; the treatment
automates it and repeats the drill. Showing a failed drill is the point: the BCDR
plan reports measured results, not intended ones.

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
| Isolated backup | Immutable daily backups in a separate account | AWS Backup in a separate account |
| Tenant control plane | Tenant management service with idempotent onboarding, from infrastructure as code | — |

## Documents

| Document | What it answers |
| --- | --- |
| Reference architecture | Which building blocks every regional deployment uses, at three levels of detail |
| BCDR plan | What each capability may lose, how it recovers, and what the drills measured |
| Risk register | What could defeat the recovery design, and who treats it |
| Total cost of ownership | What warm standby costs against active-active for the EU records service |
| Stakeholder deck | The case in ten slides, full and condensed |

## Source

Derived from Appendix A.2 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.0.3, with sections 11.7.4 and 12.4.2 that it cites, under CC BY-SA 4.0. Every figure
that the handbook does not give is listed in `assumptions.yaml` and marked illustrative.
