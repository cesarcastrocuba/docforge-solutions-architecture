# Reference Architecture: Multi-Region Tenant Records Platform

*Control plane, regional application planes and recovery tiers*

2026-12-04
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture sets the building blocks that every regional deployment of the tenant records platform uses: the control plane, the regional application planes, the tenant data stores, recovery and backup. It covers the platform's own services in its three regions. The tenants' identity providers and the business processes that use the records are out of scope.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

The platform serves regulated tenants across regions with defined RTO and RPO, tenant isolation and auditability requirements [1]. Three needs shape the design:

- each tenant's data stays in its home jurisdiction: EU tenants' in the EU and UK tenants' in the UK, each under its own data-protection law;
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
- **Residency by placement.** A tenant's records have one primary database, in the tenant's home region. Every other copy stays in the home jurisdiction, the EU or the UK.
- **Everything as code.** Regions, tenants and recovery procedures are provisioned and run from code, so a region can be rebuilt the way it was built.
- **Recovery is measured.** A recovery objective counts only once a drill has measured it.

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 2](#fig-containers) shows the building blocks as containers, independent of region: every regional application plane runs the same records API, workers, queue and tenant database. The API keeps a cached copy of the tenant settings and refreshes it from the one control plane in the background, so a control plane outage delays changes and stops no request.

<a id="fig-containers"></a>

![Tenant users sign in with their identity provider and call the records API, which reads and writes the tenant database, refreshes its cached tenant settings and queues long jobs for the workers; tenant management versions settings and starts the onboarding workflow, which creates tenants in the database.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Tenant records platform

[Figure 3](#fig-level-2) opens the provider: the EU primary region holds the control plane and the EU application plane, the EU secondary region holds a warm standby, the UK region serves UK tenants, and an isolated account keeps the backups, EU data in an EU vault and UK data in a UK vault. The UK plane refreshes its tenant settings from the same control plane; the figure leaves that line out.

<a id="fig-level-2"></a>

![Inside the cloud provider, the EU primary region holds the control plane and the EU application plane; the EU application plane replicates to a warm standby in the EU secondary region; the UK region holds the UK application plane; both application planes send daily snapshots and a change log to the isolated backup account, which has one vault in the EU and one in the UK. Global DNS routes EU tenants to the EU edge, UK tenants to the UK plane, and EU tenants to the standby after failover.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: Regions and planes

[Figure 4](#fig-level-3) shows the EU primary region in full. The records API takes requests from the edge, writes to the EU tenant database and hands long imports and exports to workers through a queue that can shed load. The onboarding workflow creates tenants in the database; the API only refreshes its copy of the tenant settings.

<a id="fig-level-3"></a>

![In the EU primary region, the EU edge passes requests to the EU records API, which reads and writes the EU tenant database, refreshes its cached tenant settings from the control plane and sends long jobs to the EU work queue; EU workers take jobs and write results to the database; tenant management versions settings in the tenant configuration and starts onboarding runs, which create tenants in the database.](draft_files/diagram-4.svg)

Figure 4. Deployment diagram: EU primary region

The handbook leaves cloud products open. [Figure 5](#fig-aws) places the EU primary region on AWS as one illustration [3]; another provider would keep the same building blocks. The backup takes two services because of a limit worth knowing: when AWS Backup copies a continuous backup to another account, the copy is a snapshot, and point-in-time restore stays behind in the first account [4]. The change log therefore takes a path of its own, described in [The change log](#sec-change_log).

<a id="fig-aws"></a>

![Global DNS on Route 53 sends EU tenants to an Application Load Balancer with AWS WAF in the EU primary region; the records API and the workers run on Fargate, share an SQS work queue and an Aurora tenant database, and the database sends daily snapshots through AWS Backup and a change log to S3 with Object Lock in a separate account.](draft_files/diagram-5.svg)

Figure 5. Deployment diagram: EU primary region on AWS (illustration)

<a id="sec-change_log"></a>

## The change log

The 15-minute recovery point for UK records rests on this log, so its mechanism is part of the architecture. A managed database such as Aurora does not hand its write-ahead log to customers as files. The log is therefore a logical one. A capture task in the application plane reads committed row changes from a logical replication slot. Every five minutes it writes them, with their commit positions, as one file to storage in the backup account that cannot be changed or deleted before it expires; on AWS, S3 with Object Lock. The task's role can add files there, but cannot read or delete them [3].

A restore takes the last daily snapshot and applies the changes from just before it. Changes are applied by primary key, so one that the snapshot already holds does no harm. Logical changes leave some things out [5], and each gap needs a rule:

| Gap | Rule |
| :--- | :--- |
| Schema changes are not in the log | Every migration is in the code repository and writes its number to a table that is captured. Replay stops at that row, runs the migration and goes on |
| Sequence values are not in the log | After the replay, each sequence is set above the highest key in its table |
| Large objects are not captured, and rows without a primary key cannot be matched | Neither is allowed for tenant records; the build checks it |
| The slot does not survive a failover or a restore | Capture starts again on the new primary with a new slot and a new snapshot. Until the snapshot has been copied, the vault has no point-in-time restore for newer writes |
| A stopped capture task goes unnoticed, and the database keeps its log until the disk is full | A heartbeat row every minute; an alert when the newest one in the vault is 10 minutes old |

The restore drill proves the mechanism: it replays a day that contains a schema migration, compares row counts and checksums per table with production at the same position, and reads the data loss from the last heartbeat row.

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 2.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Data | Tenant data store | Holds each tenant's records in its home region, with every copy in the same jurisdiction | Data team |
| ABB-01 | Application | Tenant control plane | Onboards, configures, migrates and offboards tenants as managed objects | Platform team |
| ABB-02 | Application | Regional application plane | Serves the tenants whose home is the region and keeps working without the control plane | Records team |
| ABB-04 | Technology | Regional recovery | Restores a capability within its recovery tier, in another region or rebuilt in its own | Reliability team |
| ABB-05 | Technology | Isolated backup | Keeps backups outside the reach of production credentials | Reliability team |
| ABB-06 | Technology | Tenant routing | Sends each tenant to its home region and moves it on failover | Platform team |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 3.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Tenant management service and onboarding workflow | ABB-01 | Infrastructure as code | Current | Platform team |
| SBB-02 | Records API and workers on containers | ABB-02 | Containers | Current | Records team |
| SBB-03 | Managed relational database per region | ABB-03 | Managed relational | Current | Data team |
| SBB-04 | Warm standby in the EU secondary region | ABB-04 | — | Current | Reliability team |
| SBB-05 | Backup vault in a separate account | ABB-05 | — | Current | Reliability team |
| SBB-06 | Health-checked global DNS | ABB-06 | DNS | Current | Platform team |
| SBB-07 | Rebuild from code and point-in-time restore | ABB-04 | Infrastructure as code | Current | Reliability team |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 4.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-03 | Tenant data store | Data | SBB-03 | Current |
| ABB-01 | Tenant control plane | Application | SBB-01 | Current |
| ABB-02 | Regional application plane | Application | SBB-02 | Current |
| ABB-04 | Regional recovery | Technology | SBB-04, SBB-07 | Current |
| ABB-05 | Isolated backup | Technology | SBB-05 | Current |
| ABB-06 | Tenant routing | Technology | SBB-06 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

- **EU records run active-passive with a warm standby.** Active-active would improve regional continuity but complicates writes, identity, replication and failover; active-passive keeps one writer at the cost of recovery delay [1]. The total cost of ownership compares the two.
- **UK records restore from backup.** If the UK application plane or its account is lost, it is rebuilt from code in a clean account in the same region and the database is restored to a point in time.
- **The loss of the whole UK region is accepted.** The provider has one UK region and UK records may not leave the UK, so no recovery time can be promised. From the first quarter of 2027 a daily copy outside the region keeps the records safe and lets a tenant ask for an export [3].
- **Backups live in a separate account.** Replication also replicates corruption and accidental deletion; only isolated backups protect against those [6].

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| Warm standby for EU records | Active-active; backup and restore | Up to five minutes of EU data lost on failover, written into tenant contracts |
| Restore from backup for UK records | A standby in an EU region (breaks residency); a second provider's UK region (a second platform to build and run) | A UK RTO of four hours, which the last drill missed; no RTO if the whole region is lost |
| Pooled tenants with a tenant filter in the data access layer | A database per tenant | Isolation depends on code and tests, not only on separate stores |
| Backups in a separate account | Backups beside production | A second account to run, with its own keys and access reviews |
| Control plane apart | Tenant management inside each application plane | Two sets of services to deploy; onboarding waits when the control plane is down |

<a id="sec-quality_attributes"></a>

# Quality Attributes

| Attribute | Target | Evidence |
| :--- | :--- | :--- |
| Recovery, EU records | RTO 1 h, RPO 5 min (illustrative) | Regional failover drill |
| Recovery, UK records | RTO 4 h, RPO 15 min while the region is available (illustrative) | Point-in-time restore drill into a clean account |
| Tenant isolation | No request reads another tenant's records | Isolation tests on every release |
| Control-plane independence | Tenants keep working with the control plane down | Test that stops the control plane under tenant traffic |
| Overload | Imports and exports shed before interactive requests | Load-shedding test |

The recovery targets are illustrative; the BCDR plan holds the full set and the drill results.

The mechanism behind each attribute, so a team adopting the architecture knows what it must build:

| Attribute | Mechanism |
| :--- | :--- |
| Recovery, EU records | Asynchronous replica in the EU secondary region; scaled-down API; failover runbook as code; health-checked DNS |
| Recovery, UK records | Logical change log copied every 5 minutes ([The change log](#sec-change_log)); plane rebuilt from infrastructure code; keys and secrets restored first |
| Tenant isolation | Tenant identifier taken from the signed-in identity, never from the request; filter enforced in the data access layer; cross-tenant test in every build |
| Control-plane independence | Application plane keeps a cached copy of the tenant configuration in its region; no synchronous call to the control plane on the request path |
| Overload | Imports and exports go through a work queue with its own capacity limit; interactive requests are served first |

<a id="sec-residency"></a>

# Residency of Every Copy

Residency is kept by placement, and records are also copied to logs, backups and support files. Every copy of tenant data has a rule:

| Copy | EU tenants | UK tenants |
| :--- | :--- | :--- |
| Primary database | EU primary region | UK region |
| Replica | EU secondary region | None |
| Backups | Isolated account, EU vault | Isolated account, UK vault |
| Copy outside the region | Not needed: replica and vault are in the second EU region | UK storage provider, from the first quarter of 2027 |
| Logs and traces | EU log store; record contents masked | UK log store; record contents masked |
| Write audit log (record identifiers, no contents) | EU secondary region | UK vault of the backup account |
| Tenant configuration (options, no records) | EU primary region, cached in each EU plane | EU primary region, cached in the UK plane |
| Support exports | Generated and kept in the EU | Generated and kept in the UK |
| Database encryption keys | Primary region, replicated to the EU secondary region and the backup account | UK region and the backup account in the UK |

The data protection officer signs this table for each new region or new kind of copy (risk register R-08).

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Active-active for EU records**, when the business tier needs near-zero RTO and RPO and accepts multi-region write conflicts [6].
- **A second UK region**, when UK tenants buy a higher recovery tier; it repeats the EU pattern.
- **A silo deployment** for a tenant whose contract requires dedicated resources; it uses the same building blocks in its own network.

<a id="sec-constraints"></a>

# Constraints

- One cloud provider; the regions and their names are illustrative.
- Tenant records never leave their home jurisdiction, the EU or the UK, including in replicas and backups. The configuration of UK tenants is held in the EU control plane; it contains options and no records, and UK contracts say so.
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

- UK records have no standby, so their recovery depends on a rebuild; the last drill missed its objective.
- The loss of the whole UK region has no recovery time. Tenants wait for the provider, and from 2027 can receive an export of records at most 24 hours old.
- Isolation in a pooled database rests on code and tests; a tenant needing physical separation takes the silo variation.
- The design assumes the provider's regions fail independently; a provider-wide fault is not covered by any regional strategy.

<a id="sec-governance"></a>

# Governance

The architecture review board reviews this reference architecture at each planned review and whenever a drill misses its objective. Changes to recovery tiers go through the BCDR plan first.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7.4: Control plane and tenant lifecycle*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd
3. DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.
4. Amazon Web Services (2026). *AWS Backup Developer Guide: Copying continuous backups*. https://docs.aws.amazon.com/aws-backup/latest/devguide/point-in-time-recovery-copying.html
5. PostgreSQL Global Development Group (2026). *PostgreSQL 17 Documentation, Section 29.7: Logical replication, restrictions*. https://www.postgresql.org/docs/17/logical-replication-restrictions.html
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd
