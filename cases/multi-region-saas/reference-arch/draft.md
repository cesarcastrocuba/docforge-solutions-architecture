# Reference Architecture: Multi-Region Tenant Records Platform

*Control plane, regional application planes and recovery tiers*

2026-12-03
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture sets the building blocks that every regional deployment of the tenant records platform uses: the control plane, the regional application planes, the tenant data stores, recovery and backup. It covers the platform's own services in its three regions. The tenants' identity providers and the business processes that use the records are out of scope.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

The platform serves regulated tenants across regions with defined RTO and RPO, tenant isolation and auditability requirements [1]. Three needs shape the design:

- each tenant's data stays in its home region: EU tenants' in the EU and UK tenants' in the UK, each under its own data-protection law;
- a failure in tenant management must not stop the tenants already running;
- recovery objectives differ by capability, so one strategy for the whole platform either costs too much or recovers too slowly.

Use this reference architecture for a pooled multi-tenant service whose tenants have residency and recovery commitments. Do not use it for a single-tenant deployment, where one region and one recovery tier are simpler.

[Figure 1](#fig-level-1) shows the platform at its widest: tenant users reach it through a global DNS that sends each tenant to its home region, and sign in with their own identity provider.

<a id="fig-level-1"></a>

![Tenant users sign in with their own identity provider and reach the cloud provider through a global DNS that routes each tenant to its home region.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Platform context

<a id="sec-principles_applied"></a>

# Principles Applied

- **Control plane apart from the application plane.** Tenant management is a separate set of services; the application plane must continue serving existing tenants when the control plane is unavailable [2].
- **Strategy per capability.** Active-passive or active-active is chosen per capability according to write-consistency needs and cost [1].
- **Residency by placement.** A tenant's records live in one region's database; no service writes them elsewhere.
- **Everything as code.** Regions, tenants and recovery procedures are provisioned and run from code, so a region can be rebuilt the way it was built.
- **Recovery is measured.** A recovery objective counts only once a drill has measured it.

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 2](#fig-containers) shows the building blocks as containers, independent of region: every regional application plane runs the same records API, workers, queue and tenant database, and reads tenant settings from the one control plane.

<a id="fig-containers"></a>

![Tenant users sign in with their identity provider and call the records API, which reads and writes the tenant database, reads tenant settings and queues long jobs for the workers; tenant management versions settings and starts the onboarding workflow, which creates tenants in the database.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Tenant records platform

[Figure 3](#fig-level-2) opens the provider: the EU primary region holds the control plane and the EU application plane, the EU secondary region holds a warm standby, the UK region serves UK tenants, and an isolated account keeps the backups.

<a id="fig-level-2"></a>

![Inside the cloud provider, the EU primary region holds the control plane and the EU application plane; the EU application plane replicates to a warm standby in the EU secondary region; the UK region holds the UK application plane; both application planes send daily backups to an isolated backup account. Global DNS routes EU tenants to the EU edge, UK tenants to the UK plane, and EU tenants to the standby after failover.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: Regions and planes

[Figure 4](#fig-level-3) shows the EU primary region in full. The records API takes requests from the edge, writes to the EU tenant database and hands long imports and exports to workers through a queue that can shed load. The onboarding workflow creates tenants in the database; the API only reads tenant settings.

<a id="fig-level-3"></a>

![In the EU primary region, the EU edge passes requests to the EU records API, which reads and writes the EU tenant database, reads tenant settings from the control plane and sends long jobs to the EU work queue; EU workers take jobs and write results to the database; tenant management versions settings in the tenant configuration and starts onboarding runs, which create tenants in the database.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: EU primary region

The handbook leaves cloud products open. [Figure 5](#fig-aws) places the EU primary region on AWS as one illustration [3]; another provider would keep the same building blocks.

<a id="fig-aws"></a>

![Global DNS on Route 53 sends EU tenants to an Application Load Balancer with AWS WAF in the EU primary region; the records API and the workers run on Fargate, share an SQS work queue and an Aurora tenant database, and AWS Backup copies the database to a vault in a separate account.](draft_files/diagram-5.svg)

Figure 5. Deployment diagram: EU primary region on AWS (illustration)

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 1.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Data | Tenant data store | Holds each tenant's records in its home region | Data team |
| ABB-01 | Application | Tenant control plane | Onboards, configures, migrates and offboards tenants as managed objects | Platform team |
| ABB-02 | Application | Regional application plane | Serves the tenants whose home is the region and keeps working without the control plane | Records team |
| ABB-04 | Technology | Regional recovery | Restores a capability in another region within its recovery tier | Reliability team |
| ABB-05 | Technology | Isolated backup | Keeps backups outside the reach of production credentials | Reliability team |
| ABB-06 | Technology | Tenant routing | Sends each tenant to its home region and moves it on failover | Platform team |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 2.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Tenant management service and onboarding workflow | ABB-01 | Infrastructure as code | Current | Platform team |
| SBB-02 | Records API and workers on containers | ABB-02 | Containers | Current | Records team |
| SBB-03 | Managed relational database per region | ABB-03 | Managed relational | Current | Data team |
| SBB-04 | Warm standby in the EU secondary region | ABB-04 | — | Current | Reliability team |
| SBB-05 | Backup vault in a separate account | ABB-05 | — | Current | Reliability team |
| SBB-06 | Health-checked global DNS | ABB-06 | DNS | Current | Platform team |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 3.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Tenant data store | Data | SBB-03 | Current |
| ABB-01 | Tenant control plane | Application | SBB-01 | Current |
| ABB-02 | Regional application plane | Application | SBB-02 | Current |
| ABB-04 | Regional recovery | Technology | SBB-04 | Current |
| ABB-05 | Isolated backup | Technology | SBB-05 | Current |
| ABB-06 | Tenant routing | Technology | SBB-06 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

- **EU records run active-passive with a warm standby.** Active-active would improve regional continuity but complicates writes, identity, replication and failover; active-passive keeps one writer at the cost of recovery delay [1]. The total cost of ownership compares the two.
- **UK records restore from backup.** With one UK region, a regional loss is recovered from backups into a rebuilt region; the risk register tracks this as an open risk.
- **Backups live in a separate account.** Replication also replicates corruption and accidental deletion; only isolated backups protect against those [4].

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| Warm standby for EU records | Active-active; backup and restore | Up to five minutes of EU data lost on failover, written into tenant contracts |
| Restore from backup for UK records | A standby in an EU region (breaks residency) | A UK RTO of four hours, which the last drill missed |
| Pooled tenants with a tenant filter in the data access layer | A database per tenant | Isolation depends on code and tests, not only on separate stores |
| Backups in a separate account | Backups beside production | A second account to run, with its own keys and access reviews |
| Control plane apart | Tenant management inside each application plane | Two sets of services to deploy; onboarding waits when the control plane is down |

<a id="sec-quality_attributes"></a>

# Quality Attributes

| Attribute | Target | Evidence |
| :--- | :--- | :--- |
| Recovery, EU records | RTO 1 h, RPO 5 min (illustrative) | Regional failover drill |
| Recovery, UK records | RTO 4 h, RPO 15 min (illustrative) | Point-in-time restore drill into a rebuilt region |
| Tenant isolation | No request reads another tenant's records | Isolation tests on every release |
| Control-plane independence | Tenants keep working with the control plane down | Test that stops the control plane under tenant traffic |
| Overload | Imports and exports shed before interactive requests | Load-shedding test |

The recovery targets are illustrative; the BCDR plan holds the full set and the drill results.

The mechanism behind each attribute, so a team adopting the architecture knows what it must build:

| Attribute | Mechanism |
| :--- | :--- |
| Recovery, EU records | Asynchronous replica in the EU secondary region; scaled-down API; failover runbook as code; health-checked DNS |
| Recovery, UK records | Continuous log backups; region rebuilt from infrastructure code; keys and secrets restored first |
| Tenant isolation | Tenant identifier taken from the signed-in identity, never from the request; filter enforced in the data access layer; cross-tenant test in every build |
| Control-plane independence | Application plane reads tenant configuration from a regional copy; no synchronous call to the control plane on the request path |
| Overload | Imports and exports go through a work queue with its own capacity limit; interactive requests are served first |

<a id="sec-residency"></a>

# Residency of Every Copy

Residency is kept by placement, and a placement rule that covers only the database fails at the first log line. Every copy of tenant data has a rule:

| Copy | EU tenants | UK tenants |
| :--- | :--- | :--- |
| Primary database | EU primary region | UK region |
| Replica | EU secondary region | None |
| Backups | Isolated account, EU regions | Isolated account, UK region |
| Logs and traces | EU log store; record contents masked | UK log store; record contents masked |
| Support exports | Generated and kept in the EU | Generated and kept in the UK |
| Encryption keys | Primary region, replicated to the EU secondary region and the backup account | UK region and the backup account in the UK |

The data protection officer signs this table for each new region or new kind of copy (risk register R-08).

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Active-active for EU records**, when the business tier needs near-zero RTO and RPO and accepts multi-region write conflicts [4].
- **A second UK region**, when UK tenants buy a higher recovery tier; it repeats the EU pattern.
- **A silo deployment** for a tenant whose contract requires dedicated resources; it uses the same building blocks in its own network.

<a id="sec-constraints"></a>

# Constraints

- One cloud provider; the regions and their names are illustrative.
- Tenant records never leave their home region, including in replicas and backups.
- Tenant-specific behaviour is limited to declared configuration options.

<a id="sec-conformance"></a>

# Conformance

A regional deployment conforms when it realises every ABB with the listed SBBs, passes the isolation tests, and has a recorded drill for its recovery tier since its last significant change. A deployment that differs needs a dispensation from the architecture review board.

| Check | Evidence |
| :--- | :--- |
| Every ABB realised | The SBB coverage table above, for the region |
| Isolation | Cross-tenant test results from the last release |
| Residency | The residency table signed for the region |
| Recovery | A drill record for the region's tier since its last significant change |
| Control-plane independence | Result of the test that stops the control plane under traffic |
| Built from code | The region rebuilt in staging from the repository in the last six months |

<a id="sec-adding_a_region"></a>

# Adding a Region

A new region, for example for tenants in another jurisdiction, follows these steps: agree its residency rules and recovery tier with the data protection officer and the tenant success lead; build it from the same infrastructure code; add its row to the residency table; add its tenants to global DNS; run its recovery drill before the first tenant moves in. The control plane does not move: it manages the new region the way it manages the others.

<a id="sec-known_limitations"></a>

# Known Limitations

- UK records have no standby, so their recovery depends on rebuilding a region; the last drill missed its objective.
- Isolation in a pooled database rests on code and tests; a tenant needing physical separation takes the silo variation.
- The design assumes the provider's regions fail independently; a provider-wide fault is not covered by any regional strategy.

<a id="sec-governance"></a>

# Governance

The architecture review board reviews this reference architecture at each planned review and whenever a drill misses its objective. Changes to recovery tiers go through the BCDR plan first.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7.4: Control plane and tenant lifecycle*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch11-application-architecture.qmd
3. DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd
