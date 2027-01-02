# Migration Plan: Claims Service

*Moving the claims service from AWS to Azure in three waves*

2026-12-05
<a id="sec-context_and_scope"></a>

# Context and Scope

After a merger, the insurer's group consolidates on Azure West Europe, where its other systems run, and the claims service still runs on AWS in Ireland [1]. This plan moves it. It follows the assessment the handbook asks for before any workload moves: an option per workload, the dependencies that decide which workloads move together, and waves that begin with a low-risk workload that exercises the whole path [2]. The decision to consolidate is recorded in the ADR, and its cost over five years in the TCO.

In scope: the six workloads of the claims service, their data, and the cut-over of each wave. Out of scope: changes to the claims process, and the group's Azure landing zone, which already serves its other systems.

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

[Figure 1](#fig-today) shows the service today. Claims handlers use a web front end that calls the claims API; the API keeps claims in a PostgreSQL database of about 600 GB and documents in an object store of about 4 TB. A nightly batch updates the database, and a legacy reporting server reads it [1].

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Platform | AWS eu-west-1, about EUR 38,000 a month | The group's contracts and operations are on Azure |
| Data | Database 600 GB, documents 4 TB | Size sets the copy time: 4 TB takes about two days at the 200 Mbit/s reserved on the private link |
| Regulation | Claims handling is a critical function | DORA requires an exit strategy for the services that support it [3] |

<a id="fig-today"></a>

![Today the claims handler uses the web front end on AWS in Ireland; the front end calls the claims API, which reads and writes the claims database and stores documents in the document store; the nightly batch updates the database and the reporting server reads it.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Claims service today

<a id="sec-target"></a>

# Target

[Figure 2](#fig-target) shows the target in Azure West Europe. The API, the database, the documents and the batch move to managed services with limited code change; the front end moves as it is; the reporting server is not moved [1].

<a id="fig-target"></a>

![In the target the claims handler uses the web front end in Azure West Europe; the front end calls the claims API on managed containers, which uses managed PostgreSQL and blob storage; the nightly batch runs as scheduled container jobs. There is no reporting server.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Claims service target

A wave is accepted when its workloads serve production from Azure, their checks pass, and the parallel run of four weeks shows no unexplained difference [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

Each workload takes one of the seven options [4]. Replatforming removes the operating burden of the virtual machines for the API, the database, the documents and the batch; the front end is rehosted because it holds no state and changes rarely; the reporting server is retired because the group already has a reporting service.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Nightly batch | Replatform | 1 | Low | Claims platform team | Scheduled container jobs on Azure | — |
| WL-02 | Claims API | Replatform | 2 | High | Claims platform team | Managed containers on Azure | WL-03, WL-04 |
| WL-03 | Claims database (PostgreSQL 600 GB) | Replatform | 2 | High | Data team | Managed PostgreSQL with continuous replication then a final sync | — |
| WL-04 | Document store (4 TB) | Replatform | 2 | Medium | Data team | Blob storage copied in bulk then kept in sync | — |
| WL-05 | Web front end | Rehost | 3 | Low | Claims platform team | The same virtual machines on Azure | WL-02 |
| WL-06 | Legacy reporting server | Retire | 3 | Low | Claims reporting lead | Switched off; reports move to the group's reporting service | WL-03 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 1 | 16.7% |
| Retain | 0 | 0.0% |
| Rehost | 1 | 16.7% |
| Relocate | 0 | 0.0% |
| Repurchase | 0 | 0.0% |
| Replatform | 4 | 66.7% |
| Refactor | 0 | 0.0% |
| **Total** | **6** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

[Figure 3](#fig-transition) shows what moves: each AWS item has a dotted line to the Azure item that replaces it, and the reporting server has none.

<a id="fig-transition"></a>

![The transition view shows both clouds, without the claims handler; the front end, the API, the database, the document store and the batch on AWS each move to their counterpart in Azure West Europe; the reporting server is retired without a counterpart.](draft_files/diagram-3.svg)

Figure 3. Deployment diagram: Claims service transition

Three waves run from January to June 2027 [1]. Wave 1, the pilot, moves the nightly batch: it is low risk, and it exercises the whole path, from the pipeline and the network link to monitoring and the rollback. Wave 2 moves the core: the database, the documents and the API together, because the API's latency to the database decides where it can run. Wave 3 moves the front end and switches off the reporting server.

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Nightly batch | 1 |
| 2 | WL-02 — Claims API; WL-03 — Claims database (PostgreSQL 600 GB); WL-04 — Document store (4 TB) | 3 |
| 3 | WL-05 — Web front end; WL-06 — Legacy reporting server | 2 |

<a id="sec-wave_criteria"></a>

## Entry and exit criteria

A wave starts only when its entry criteria hold, and it is accepted only when its exit criteria do. The dates are the plan; the criteria decide [2].

| Wave | Window | Entry criteria | Exit criteria (acceptance) | Decision date |
| :--- | :--- | :--- | :--- | :--- |
| 1 Pilot: nightly batch | Weekend of 2027-01-23 | Landing zone confirmed (A-01); private link live, with its second path and a tested failover (D-01, R-14); Azure contract terms and register entry in place (D-03); security baseline passed (R-11); rehearsal passed | 20 consecutive nightly runs with outputs identical to AWS; alerts seen on the group toolset; rollback rehearsed | 2027-02-26 |
| 2 Core: database, documents, API | Weekend of 2027-03-20 | Wave 1 accepted; bulk document copy complete and in sync; schema checked against the target (A-03); load test p95 no worse than AWS; rehearsal passed inside 4 hours, with the API replay equal on both platforms; residual of R-04 accepted in writing by 2027-03-12 | Four-week parallel run with daily claims totals matching; no lost or altered claim; p95 on Azure no worse than AWS; owners' signatures | 2027-04-23 |
| 3 Front end and retirement | Weekend of 2027-05-22 | Wave 2 accepted; every reader of the reporting server has a replacement (R-03); group reporting checked at one month-end | Front end serves handlers and the portal from Azure for four weeks; reporting server switched off with no complaint for one month-end | 2027-06-25 |

<a id="sec-dependencies"></a>

# Dependencies

- From wave 1 to wave 2 the batch runs in Azure against the database in AWS, over a private link between the two clouds. A nightly job tolerates the added latency; the API does not, so it moves with the database in wave 2.
- The API depends on the database and the documents, so all three cut over in one window.
- From wave 2 to wave 3 the front end on AWS calls the API in Azure over the same link. One call per page crosses the link, instead of the several queries per call that keep the API beside its database.
- The reporting server reads the database on AWS until wave 3, so reverse replication keeps that copy current until wave 3 is accepted.
- The reporting server is switched off only after the group's reporting service shows the same reports for one month-end.
- The group's Azure landing zone, identity and network are ready; the group cloud platform team confirms that before wave 1 [2].
- Alerts and dashboards move to the group's monitoring toolset before wave 2 (D-02 in the risk register), so the parallel run is watched from one place.

<a id="sec-data_migration"></a>

# Data Migration

The two large data sets move by different methods, because their size and rate of change differ.

| Data set | Method | Before the window | In the window | Validation |
| :--- | :--- | :--- | :--- | :--- |
| Claims database, about 600 GB | Continuous logical replication to managed PostgreSQL | Initial load from 2027-03-01; schema frozen from 1 March until reverse replication stops at the acceptance of wave 3 (25 June 2027); replication lag watched daily | Stop writes, wait for lag to reach zero, set the sequences ahead on the target | Row counts per table; checksums of every table the day before, and of rows changed since in the window; claims totals by status and by month |
| Documents, about 4 TB | Bulk copy, then changes only | Bulk copy from 2027-02-08; daily sync of new and changed files | Sync of the last changes | Object counts and total size; checksums of a 1% random sample and of every file changed in the last week; every document a claim names is in the target's inventory |
| Batch outputs | Produced on Azure, rerun on AWS to compare | Wave 1 parallel runs | — | Byte-for-byte comparison of the payments file and the regulatory extracts |

PostgreSQL's logical replication copies rows. It does not copy schema changes or the current value of sequences, so the schema is frozen while it runs and the runbook sets the sequences before the first write on Azure.

In wave 1 the Azure batch is the production run and writes to the claims database. Running the AWS batch on the same database would post every reserve twice. The AWS batch therefore runs an hour later on a copy restored from the snapshot taken just before the Azure run, and its files are compared and then discarded.

The bulk copy starts six weeks before wave 2 because 4 TB cannot cross the link inside a cut-over window (R-01). At full rate it needs two days; the six weeks leave room to copy at night only, check every object and repeat what fails. The rehearsal measures the last delta copy; if it takes more than an hour, the window is not safe and wave 2 waits.

<a id="sec-cutover"></a>

# Cutover

Each wave cuts over in a window of four hours, and no data is lost at cut-over: the database replicates to Azure from 1 March, and the last changes cross inside the window after writes have stopped [1]. Cut-overs run on weekends outside month-end [1]. The wave 2 runbook is the longest; its times count from the start of the window:

| Time (h) | Step | Owner | Go/no-go check |
| :--- | :--- | :--- | :--- |
| −48:00 | Go/no-go meeting: entry criteria, rehearsal result, staffing | Programme manager | All entry criteria met |
| −2:00 | Freeze deployments; hold the nightly batch; confirm replication lag under one minute | Data team lead | Lag under one minute; no batch running |
| +0:00 | Show the maintenance page; make the AWS database read-only | Claims platform team | No writes in the last five minutes |
| +0:15 | Wait for replication lag to reach zero; stop replication; set the sequences on Azure | Data team lead | Lag zero; every sequence ahead of its table |
| +0:45 | Sync the last document changes | Data team lead | Delta copy complete |
| +1:15 | Compare row counts, checksums of changed rows and document counts | Data team lead | Every check matches |
| +1:45 | Turn on reverse replication to AWS, database and documents; point the front end and the batch at Azure | Claims platform team | API healthy on Azure; a test row arrives on AWS |
| +2:00 | Smoke tests by the claims test team; claims totals check | Claims product owner | Every smoke test passes |
| +3:00 | Decision: continue or roll back | Head of claims operations | Smoke tests and totals pass |
| +3:15 | Remove the maintenance page; release the batch for the night; watch error rates and p95 | Claims platform team | Error rate and p95 normal for 30 minutes |
| +4:00 | Window closes; handover to on-call | Programme manager | — |

Waves 1 and 3 follow the same shape with fewer steps: wave 1 moves no live data, and wave 3 moves only stateless virtual machines and switches the reporting server off.

<a id="sec-rollback"></a>

# Rollback

Every wave keeps its AWS workloads ready, unchanged, until the wave is accepted. Inside the window, rolling back means pointing the front end back at AWS. After the window, changes to claims made in Azure replicate back to AWS, and new and changed documents are copied back every 15 minutes, so a rollback during the parallel run loses no claim and no photo.

| Wave | Rollback until | How | Time to roll back |
| :--- | :--- | :--- | :--- |
| 1 | Acceptance on 2027-02-26 | Point the AWS batch schedule back at the claims database; disable the Azure jobs | Before the next nightly run |
| 2 | Acceptance on 2027-04-23 | Inside the window: point the front end back at AWS. During the parallel run: stop writes, let the database and the documents catch up, set the sequences on AWS, point the front end and the batch back | Inside the window: 30 minutes. During the parallel run: under 2 hours |
| 3 | Acceptance on 2027-06-25 | Point DNS back at the AWS front end, which calls the API in Azure; restart the reporting server on the AWS copy of the database | Under 1 hour |

After acceptance the plan no longer promises a rollback: a defect found later is fixed forward (R-09). A copy of the AWS data stays readable for 90 days after the last acceptance, to compare a claim if someone doubts it.

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

Each wave is rehearsed once in a test environment with a copy of production data before its window. Acceptance needs the checks of the wave to pass, the claims totals to match every day between the database in Azure and the copy that reverse replication keeps on AWS, and the owner of each workload to sign the acceptance record [2]. The daily totals prove that replication loses nothing. They cannot prove that the claims service calculates correctly on Azure, because the AWS copy receives what Azure wrote. The wave 2 rehearsal covers that: one recorded working day of API requests, writes included, is replayed on both platforms from the same database snapshot [1]. A calculation that this day does not contain stays unproven, so the claims product owner chooses a day with payments and reserve changes. The handbook warns against skipping the parallel run to protect a date; if a check fails, this plan moves the date [5].

| Check | When | Pass condition |
| :--- | :--- | :--- |
| Claims totals by status and month | Every day of the parallel run | Equal on both platforms |
| API p95 response time | Load test before wave 2; daily during the parallel run | No worse than on AWS |
| Batch outputs | Every night in wave 1 | Byte-for-byte equal |
| API replay | Wave 2 rehearsal, by 5 March 2027 | Same answers and same resulting claims on both platforms, except generated identifiers and times |
| Document links | After the final sync | Every claim's documents resolve |
| Security baseline | Before each wave | Group baseline checks pass (R-11) |

<a id="sec-decommissioning"></a>

# Decommissioning

The AWS workloads of a wave are switched off after its acceptance, following the handbook's retirement steps [6]. The database is the exception: it stays until wave 3 is accepted, because the reporting server reads it. The AWS account closes at the end of June 2027, and closing it ends access to every snapshot in it, so the team first:

1. writes a last PostgreSQL dump and a copy of the documents to write-once storage in a separate Azure subscription that the claims team cannot change, and checks both against the source;
2. exports the account's audit logs for the retention period the group requires;
3. revokes every access key and cancels the private link;
4. records the account owner's confirmation that nothing else runs there.

The retained copy is deleted on 23 September 2027, 90 days after the last acceptance, and the deletion is recorded.

<a id="sec-risks"></a>

# Risks

The risk register lists and scores fourteen risks. The three that shape this plan, with the register's scores (likelihood × impact):

| Risk | Score | Mitigation |
| :--- | :--- | :--- |
| R-01 The copy of the documents overruns the window | 3 × 4 = 12 | Bulk copy weeks before wave 2; only changes are copied in the window |
| R-02 Both estates run longer than six months | 3 × 4 = 12 | Each wave has a fixed rollback point and a decision date |
| R-04 Claims lost at cut-over | 2 × 5 = 10 | Continuous replication, a schema freeze, a final sync and checksums; residual accepted in writing by 2027-03-12 |

<a id="sec-communication"></a>

# Communication

| Audience | What they hear | When | Channel | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Steering committee | Wave status, open high risks and risks with impact 5, next gate | Weekly; at each go/no-go | Written note and meeting | Programme manager |
| Claims handlers | Window dates, what changes for them, who to call | Two weeks before each window, and on the day | Team briefings and e-mail | Head of claims operations |
| Customers using the portal | Planned maintenance | One week before each wave 2 and 3 window | Portal banner | Claims product owner |
| Systems reading the reporting server | Switch-off date and replacement | Six weeks before wave 3 | Direct contact with each owner | Claims reporting lead |
| Internal audit and risk | Exit plan evidence | After the first restore test | Report | Head of claims IT |

<a id="sec-exit_plan"></a>

# Exit Plan

DORA asks a financial entity for an exit strategy for each ICT service that supports a critical function (Article 28(8)) [3]. For Azure it works like this: every quarter the claims data is exported as PostgreSQL dumps and original files, and once a year one export is restored in a test environment outside Azure. This migration is the group's first exercise of such an exit, from AWS.

| Element | Content |
| :--- | :--- |
| Protected boundary | Data formats: PostgreSQL dumps, documents as original files, the API's contract |
| Export | Quarterly, to storage the group controls outside the provider; first by 2027-09-30 |
| Tested restore | Yearly, in a temporary account at the named alternative; first by 2027-12-31. Its duration is recorded |
| Restore test terms | Masked or contracted: the AWS test account is covered by DORA Article 30 terms and the register of information before the first restore [3] |
| Named alternative | AWS eu-west-1, the setup this plan leaves: its deployment scripts, sizes and runbooks are archived with the programme records |
| Contract terms | Return of data, help during the transition and the period for it, checked in the Azure agreement against DORA Article 30 and Data Act Article 25 before wave 1 (D-03) [7] |
| Regulatory record | The service and its critical function in the group's register of information; the supervisor informed of the planned use, as DORA Article 28(3) asks |
| Estimated effort | About 2,000 hours and six months, as for this migration; replaced by the measured hours after wave 3 |
| Triggers | The provider ends a service the claims platform uses, fails the group's requirements twice in a year, or the supervisor asks for it |
| Owner | Head of claims IT; the chief risk officer approves the plan and every yearly result |

The handbook accepts two proofs of portability: an exercised export and a named alternative [8]. Until the first restore, this plan has only the second.

# References

1. DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1.4: Cloud migration assessment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
3. European Union (2022). *Regulation (EU) 2022/2554 (DORA): ICT third-party risk, Articles 28 to 30*. https://eur-lex.europa.eu/eli/reg/2022/2554/oj
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1.1: Modernization options*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1: Modernization and Migration, common pitfall and decision table*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1.5: Decommissioning and Retirement*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
7. European Union (2023). *Regulation (EU) 2023/2854 (Data Act): switching between data processing services, Articles 23 to 31 and 34*. https://eur-lex.europa.eu/eli/reg/2023/2854/oj
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.2.4: Portability and vendor lock-in*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
