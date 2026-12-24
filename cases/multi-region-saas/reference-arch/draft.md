---
title: "Reference Architecture: Multi-Region Tenant Records Platform"
doc_type: reference-arch
subtitle: "Control plane, regional application planes and recovery tiers"
name: "Multi-region tenant records platform"
domain:
  - application
  - data
  - technology
version: "1.1.0"
status: approved
owner: "Principal architect"
review_date: "2026-12-04"
language: en
date: "2026-12-04"
diagram_style: cloud
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Architecture review board"
    - "Reliability engineering"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-03-06"
      author: "Principal architect"
      changes: "First approved version"
    - version: "1.1.0"
      date: "2026-12-04"
      author: "Principal architect"
      changes: "Loss of the whole UK region as its own case; one backup vault per jurisdiction; how the change log is captured and replayed; mechanisms behind each quality attribute; conformance checklist; known limitations from the drills"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture sets the building blocks that every regional deployment of the tenant records platform uses: the control plane, the regional application planes, the tenant data stores, recovery and backup. It covers the platform's own services in its three regions. The tenants' identity providers and the business processes that use the records are out of scope.

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

The platform serves regulated tenants across regions with defined RTO and RPO, tenant isolation and auditability requirements [@mrsaas-handbook-a2]. Three needs shape the design:

- each tenant's data stays in its home jurisdiction: EU tenants' in the EU and UK tenants' in the UK, each under its own data-protection law;
- a failure in tenant management must not stop the tenants already running;
- recovery objectives differ by capability, so one strategy for the whole platform either costs too much or recovers too slowly.

Use this reference architecture for a pooled multi-tenant service whose tenants have residency and recovery commitments. Do not use it for a single-tenant deployment, where one region and one recovery tier are simpler.

@fig-level-1 shows the platform at its widest: tenant users reach it through a global DNS that sends each tenant to its home region, and sign in with their own identity provider.

```diagram
type: deployment
id: fig-level-1
title: "Platform context"
alt: "Tenant users sign in with their own identity provider and reach the cloud provider through a global DNS that routes each tenant to its home region."
orientation: landscape
spacing: auto
contrast: aa
model: ../model/saas.yaml
view: {level: 1}
```

# Principles Applied {#sec-principles_applied}

- **Control plane apart from the application plane.** Tenant management is a separate set of services; the application plane must continue serving existing tenants when the control plane is unavailable [@mrsaas-handbook-11-7-4].
- **Strategy per capability.** Active-passive or active-active is chosen per capability according to write-consistency needs and cost [@mrsaas-handbook-a2].
- **Residency by placement.** A tenant's records have one primary database, in the tenant's home region. Every other copy stays in the home jurisdiction, the EU or the UK.
- **Everything as code.** Regions, tenants and recovery procedures are provisioned and run from code, so a region can be rebuilt the way it was built.
- **Recovery is measured.** A recovery objective counts only once a drill has measured it.

# Architecture Overview {#sec-architecture_overview}

@fig-containers shows the building blocks as containers, independent of region: every regional application plane runs the same records API, workers, queue and tenant database. The API keeps a cached copy of the tenant settings and refreshes it from the one control plane in the background, so a control plane outage delays changes and stops no request.

```diagram
type: c4-container
id: fig-containers
title: "Tenant records platform"
alt: "Tenant users sign in with their identity provider and call the records API, which reads and writes the tenant database, refreshes its cached tenant settings and queues long jobs for the workers; tenant management versions settings and starts the onboarding workflow, which creates tenants in the database."
legend: auto
orientation: landscape
spacing: normal
contrast: aa
boundaries:
  - {id: platform, label: "Tenant records platform", contains: [api, workers, queue, db, mgmt, onboarding, config]}
elements:
  - {id: users, kind: person, label: "Tenant users", description: "Staff of regulated tenants", at: [1, 0]}
  - {id: idp, kind: system, external: true, label: "Tenant identity provider", description: "Federated sign-in per tenant", at: [2, 0]}
  - {id: api, kind: container, label: "Records API", technology: "Containers", description: "Serves the region's tenants", at: [1, 1]}
  - {id: workers, kind: container, label: "Workers", technology: "Containers", description: "Imports and exports", at: [2, 2]}
  - {id: queue, kind: queue, label: "Work queue", technology: "Managed queue", description: "Sheds load under pressure", at: [2, 1]}
  - {id: db, kind: database, label: "Tenant database", technology: "Managed relational", description: "One per region", at: [1, 2]}
  - {id: mgmt, kind: container, label: "Tenant management", technology: "Control plane service", description: "Onboarding, tiers and offboarding", at: [0, 2]}
  - {id: onboarding, kind: container, label: "Onboarding workflow", technology: "Idempotent workflow", description: "Resumes after a partial failure", at: [0, 3]}
  - {id: config, kind: database, label: "Tenant configuration", technology: "Versioned store", description: "Declared options only", at: [0, 1]}
relations:
  - {from: users, to: idp, label: "Authenticate", technology: "SAML or OIDC"}
  - {from: users, to: api, label: "Use records", technology: "HTTPS"}
  - {from: api, to: db, label: "Reads and writes", technology: "SQL"}
  - {from: api, to: queue, label: "Long jobs", technology: "Queue API"}
  - {from: workers, to: queue, label: "Takes jobs", technology: "Queue API"}
  - {from: workers, to: db, label: "Writes results", technology: "SQL"}
  - {from: api, to: config, label: "Refreshes cache", technology: "HTTPS"}
  - {from: mgmt, to: config, label: "Versions settings", technology: "HTTPS"}
  - {from: mgmt, to: onboarding, label: "Starts runs", technology: "HTTPS"}
  - {from: onboarding, to: db, label: "Creates tenant", technology: "SQL"}
```

@fig-level-2 opens the provider: the EU primary region holds the control plane and the EU application plane, the EU secondary region holds a warm standby, the UK region serves UK tenants, and an isolated account keeps the backups, EU data in an EU vault and UK data in a UK vault. The UK plane refreshes its tenant settings from the same control plane; the figure leaves that line out.

```diagram
type: deployment
id: fig-level-2
title: "Regions and planes"
alt: "Inside the cloud provider, the EU primary region holds the control plane and the EU application plane; the EU application plane replicates to a warm standby in the EU secondary region; the UK region holds the UK application plane; both application planes send daily snapshots and a change log to the isolated backup account, which has one vault in the EU and one in the UK. Global DNS routes EU tenants to the EU edge, UK tenants to the UK plane, and EU tenants to the standby after failover."
orientation: landscape
spacing: auto
contrast: aa
bundles: none
merge_reverse: true
style: classic
model: ../model/saas.yaml
view: {level: 2, exclude: [users, idp]}
```

@fig-level-3 shows the EU primary region in full. The records API takes requests from the edge, writes to the EU tenant database and hands long imports and exports to workers through a queue that can shed load. The onboarding workflow creates tenants in the database; the API only refreshes its copy of the tenant settings.

```diagram
type: deployment
id: fig-level-3
title: "EU primary region"
alt: "In the EU primary region, the EU edge passes requests to the EU records API, which reads and writes the EU tenant database, refreshes its cached tenant settings from the control plane and sends long jobs to the EU work queue; EU workers take jobs and write results to the database; tenant management versions settings in the tenant configuration and starts onboarding runs, which create tenants in the database."
orientation: landscape
spacing: compact
contrast: aa
model: ../model/saas.yaml
view: {level: 3, include: [eu-primary]}
```

The handbook leaves cloud products open. @fig-aws places the EU primary region on AWS as one illustration [@mrsaas-assumptions]; another provider would keep the same building blocks. The backup takes two services because of a limit worth knowing: when AWS Backup copies a continuous backup to another account, the copy is a snapshot, and point-in-time restore stays behind in the first account [@mrsaas-aws-backup-copy]. The change log therefore takes a path of its own, described in @sec-change_log.

```diagram
type: deployment
id: fig-aws
title: "EU primary region on AWS (illustration)"
orientation: landscape
alt: "Global DNS on Route 53 sends EU tenants to an Application Load Balancer with AWS WAF in the EU primary region; the records API and the workers run on Fargate, share an SQS work queue and an Aurora tenant database, and the database sends daily snapshots through AWS Backup and a change log to S3 with Object Lock in a separate account."
relation_labels: technology
icon_theme: aws
elements:
  - {id: dns, kind: container, label: "Global DNS", technology: "Route 53", description: "Health-checked routing", icon: aws/route-53, at: [0, 0]}
  - {id: edge, kind: container, label: "EU edge", technology: "Application Load Balancer with AWS WAF", description: "Terminates TLS", icon: aws/elastic-load-balancing, at: [0, 1]}
  - {id: api, kind: container, label: "EU records API", technology: "Fargate", description: "Serves EU tenants", icon: aws/fargate, at: [0, 2]}
  - {id: queue, kind: queue, label: "EU work queue", technology: "Amazon SQS", icon: aws/sqs, at: [1, 2]}
  - {id: workers, kind: container, label: "EU workers", technology: "Fargate", description: "Imports and exports", icon: aws/fargate, at: [1, 3]}
  - {id: db, kind: database, label: "EU tenant database", technology: "Aurora PostgreSQL", icon: aws/aurora, at: [0, 3]}
  - {id: vault, kind: database, label: "EU backup vault", technology: "AWS Backup and S3 Object Lock", description: "Separate account and keys", icon: aws/backup, at: [0, 4]}
nodes:
  - {id: region, label: "EU primary region", technology: "AWS region", icon: aws/region, contains: [edge, api, queue, workers, db]}
  - {id: backup-account, label: "Isolated backup account", technology: "AWS account", icon: aws/account, contains: [vault]}
relations:
  - {from: dns, to: edge, label: "EU tenants", technology: "HTTPS 443"}
  - {from: edge, to: api, label: "Requests", technology: "HTTPS"}
  - {from: api, to: db, label: "Reads and writes", technology: "PostgreSQL 5432"}
  - {from: api, to: queue, label: "Long jobs", technology: "SQS API"}
  - {from: workers, to: queue, label: "Takes jobs", technology: "SQS API"}
  - {from: workers, to: db, label: "Writes results", technology: "PostgreSQL 5432"}
  - {from: db, to: vault, label: "Backups", technology: "Daily, log 5 min"}
```

## The change log {#sec-change_log}

The 15-minute recovery point for UK records rests on this log, so its mechanism is part of the architecture. A managed database such as Aurora does not hand its write-ahead log to customers as files. The log is therefore a logical one. A capture task in the application plane reads committed row changes from a logical replication slot. Every five minutes it writes them, with their commit positions, as one file to storage in the backup account that cannot be changed or deleted before it expires; on AWS, S3 with Object Lock. The task's role can add files there, but cannot read or delete them [@mrsaas-assumptions].

A restore takes the last daily snapshot and applies the changes from just before it. Changes are applied by primary key, so one that the snapshot already holds does no harm. Logical changes leave some things out [@mrsaas-postgres-logical], and each gap needs a rule:

| Gap | Rule |
| :--- | :--- |
| Schema changes are not in the log | Every migration is in the code repository and writes its number to a table that is captured. Replay stops at that row, runs the migration and goes on |
| Sequence values are not in the log | After the replay, each sequence is set above the highest key in its table |
| Large objects are not captured, and rows without a primary key cannot be matched | Neither is allowed for tenant records; the build checks it |
| The slot does not survive a failover or a restore | Capture starts again on the new primary with a new slot and a new snapshot. Until the snapshot has been copied, the vault has no point-in-time restore for newer writes |
| A stopped capture task goes unnoticed, and the database keeps its log until the disk is full | A heartbeat row every minute; an alert when the newest one in the vault is 10 minutes old |

The restore drill proves the mechanism: it replays a day that contains a schema migration, compares row counts and checksums per table with production at the same position, and reads the data loss from the last heartbeat row.

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

- **EU records run active-passive with a warm standby.** Active-active would improve regional continuity but complicates writes, identity, replication and failover; active-passive keeps one writer at the cost of recovery delay [@mrsaas-handbook-a2]. The total cost of ownership compares the two.
- **UK records restore from backup.** If the UK application plane or its account is lost, it is rebuilt from code in a clean account in the same region and the database is restored to a point in time.
- **The loss of the whole UK region is accepted.** The provider has one UK region and UK records may not leave the UK, so no recovery time can be promised. From the first quarter of 2027 a daily copy outside the region keeps the records safe and lets a tenant ask for an export [@mrsaas-assumptions].
- **Backups live in a separate account.** Replication also replicates corruption and accidental deletion; only isolated backups protect against those [@mrsaas-handbook-12-4-2].

| Decision | Alternatives rejected | Consequence accepted |
| :--- | :--- | :--- |
| Warm standby for EU records | Active-active; backup and restore | Up to five minutes of EU data lost on failover, written into tenant contracts |
| Restore from backup for UK records | A standby in an EU region (breaks residency); a second provider's UK region (a second platform to build and run) | A UK RTO of four hours, which the last drill missed; no RTO if the whole region is lost |
| Pooled tenants with a tenant filter in the data access layer | A database per tenant | Isolation depends on code and tests, not only on separate stores |
| Backups in a separate account | Backups beside production | A second account to run, with its own keys and access reviews |
| Control plane apart | Tenant management inside each application plane | Two sets of services to deploy; onboarding waits when the control plane is down |

# Quality Attributes {#sec-quality_attributes}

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
| Recovery, UK records | Logical change log copied every 5 minutes (@sec-change_log); plane rebuilt from infrastructure code; keys and secrets restored first |
| Tenant isolation | Tenant identifier taken from the signed-in identity, never from the request; filter enforced in the data access layer; cross-tenant test in every build |
| Control-plane independence | Application plane keeps a cached copy of the tenant configuration in its region; no synchronous call to the control plane on the request path |
| Overload | Imports and exports go through a work queue with its own capacity limit; interactive requests are served first |

# Residency of Every Copy {#sec-residency}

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

# Variations and Options {#sec-variations_and_options}

- **Active-active for EU records**, when the business tier needs near-zero RTO and RPO and accepts multi-region write conflicts [@mrsaas-handbook-12-4-2].
- **A second UK region**, when UK tenants buy a higher recovery tier; it repeats the EU pattern.
- **A silo deployment** for a tenant whose contract requires dedicated resources; it uses the same building blocks in its own network.

# Constraints {#sec-constraints}

- One cloud provider; the regions and their names are illustrative.
- Tenant records never leave their home jurisdiction, the EU or the UK, including in replicas and backups. The configuration of UK tenants is held in the EU control plane; it contains options and no records, and UK contracts say so.
- Tenant-specific behaviour is limited to declared configuration options.

# Conformance {#sec-conformance}

A regional deployment conforms when it realises every ABB with the listed SBBs, passes the isolation tests, and has a recorded drill for its recovery tier since its last significant change. A deployment that differs needs a dispensation from the architecture review board.

| Check | Evidence |
| :--- | :--- |
| Every ABB realised | The SBB coverage table above, for the region |
| Isolation | Cross-tenant test results from the last release |
| Residency | The residency table signed for the region |
| Recovery | A drill record for the region's tier since its last significant change |
| Control-plane independence | Result of the test that stops the control plane under traffic |
| Built from code | The region rebuilt in staging from the repository in the last six months |

# Adding a Region {#sec-adding_a_region}

A new region, for example for tenants in another jurisdiction, follows these steps: agree its residency rules and recovery tier with the data protection officer and the tenant success lead; build it from the same infrastructure code; add its row to the residency table; add its tenants to global DNS; run its recovery drill before the first tenant moves in. The control plane does not move: it manages the new region the way it manages the others.

# Known Limitations {#sec-known_limitations}

- UK records have no standby, so their recovery depends on a rebuild; the last drill missed its objective.
- The loss of the whole UK region has no recovery time. Tenants wait for the provider, and from 2027 can receive an export of records at most 24 hours old.
- Isolation in a pooled database rests on code and tests; a tenant needing physical separation takes the silo variation.
- The design assumes the provider's regions fail independently; a provider-wide fault is not covered by any regional strategy.

# Governance {#sec-governance}

The architecture review board reviews this reference architecture at each planned review and whenever a drill misses its objective. Changes to recovery tiers go through the BCDR plan first.
