---
title: "Migration Plan: Claims Service"
subtitle: "Moving the claims service from AWS to Azure in three waves"
doc_type: "migration-plan"
program: "Claims platform consolidation"
version: "1.0.0"
status: "Review"
owner: "Claims platform architecture"
start: "2027-01-04"
end: "2027-06-25"
language: "en"
date: "2026-12-03"
diagram_style: "outline"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.0.0"
  status: "Review"
  owner: "Claims platform architecture"
  reviewers:
    - "Claims platform team lead"
    - "Data team lead"
    - "Group cloud platform lead"
  approvers:
    - "Head of claims IT"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Claims platform architecture"
      changes: "Options per workload, waves, cut-over and rollback ready for review"
---

# Context and Scope {#sec-context_and_scope}

After a merger, the insurer's group consolidates on Azure West Europe, where its other systems run, and the claims service still runs on AWS in Ireland [@cloudmig-assumptions]. This plan moves it. It follows the assessment the handbook asks for before any workload moves: an option per workload, the dependencies that decide which workloads move together, and waves that begin with a low-risk workload that exercises the whole path [@cloudmig-handbook-18-1-4]. The decision to consolidate is recorded in the ADR, and its cost over five years in the TCO.

In scope: the six workloads of the claims service, their data, and the cut-over of each wave. Out of scope: changes to the claims process, and the group's Azure landing zone, which already serves its other systems.

<!-- standards -->

# Baseline {#sec-baseline}

@fig-today shows the service today. Claims handlers use a web front end that calls the claims API; the API keeps claims in a PostgreSQL database of about 600 GB and documents in an object store of about 4 TB. A nightly batch updates the database, and a legacy reporting server reads it [@cloudmig-assumptions].

```diagram
type: deployment
id: fig-today
title: "Claims service today"
alt: "Today the claims handler uses the web front end on AWS in Ireland; the front end calls the claims API, which reads and writes the claims database and stores documents in the document store; the nightly batch updates the database and the reporting server reads it."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/claims.yaml
view: {as_of: today, level: 3}
```

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| Platform | AWS eu-west-1, about EUR 38,000 a month | The group's contracts and operations are on Azure |
| Data | Database 600 GB, documents 4 TB | Size sets the copy time and the egress cost |
| Regulation | Claims handling is a critical function | DORA requires an exit strategy for the services that support it [@cloudmig-handbook-18-2-4] |

# Target {#sec-target}

@fig-target shows the target in Azure West Europe. The API, the database, the documents and the batch move to managed services with limited code change; the front end moves as it is; the reporting server is not moved [@cloudmig-assumptions].

```diagram
type: deployment
id: fig-target
title: "Claims service target"
alt: "In the target the claims handler uses the web front end in Azure West Europe; the front end calls the claims API on managed containers, which uses managed PostgreSQL and blob storage; the nightly batch runs as scheduled container jobs. There is no reporting server."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/claims.yaml
view: {as_of: target, level: 3}
```

A wave is accepted when its workloads serve production from Azure, their checks pass, and the parallel run of four weeks shows no unexplained difference [@cloudmig-assumptions].

# Strategy by Workload {#sec-strategy_by_workload}

Each workload takes one of the seven options [@cloudmig-handbook-18-1-1]. Replatforming removes the operating burden of the virtual machines for the API, the database, the documents and the batch; the front end is rehosted because it holds no state and changes rarely; the reporting server is retired because the group already has a reporting service.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

@fig-transition shows what moves: each AWS item has a dotted line to the Azure item that replaces it, and the reporting server has none.

```diagram
type: deployment
id: fig-transition
title: "Claims service transition"
alt: "The transition view shows both clouds, without the claims handler; the front end, the API, the database, the document store and the batch on AWS each move to their counterpart in Azure West Europe; the reporting server is retired without a counterpart."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/claims.yaml
view: {transition: true, level: 3, exclude: [handler], at: {aws-web: [0, 0], aws-api: [0, 1], aws-db: [0, 2], aws-report: [0, 3], aws-docs: [1, 1], aws-batch: [1, 3], az-web: [2, 0], az-docs: [2, 1], az-api: [2, 2], az-db: [2, 3], az-batch: [2, 4]}}
```

Three waves run from January to June 2027 [@cloudmig-assumptions]. Wave 1, the pilot, moves the nightly batch: it is low risk, and it exercises the whole path, from the pipeline and the network link to monitoring and the rollback. Wave 2 moves the core: the database, the documents and the API together, because the API's latency to the database decides where it can run. Wave 3 moves the front end and switches off the reporting server.

<!-- migration-waves -->

# Dependencies {#sec-dependencies}

- During wave 1 the batch runs in Azure against the database in AWS, over a private link between the two clouds. A nightly job tolerates the added latency; the API does not, so it moves with the database in wave 2.
- The API depends on the database and the documents, so all three cut over in one window.
- The reporting server is switched off only after the group's reporting service shows the same reports for one month-end.
- The group's Azure landing zone, identity and network are ready; the group cloud platform team confirms that before wave 1 [@cloudmig-handbook-18-1-4].

# Cutover {#sec-cutover}

Each wave cuts over in a window of four hours, and no data is lost at cut-over: the database replicates continuously during the parallel run, then a final sync runs inside the window [@cloudmig-assumptions]. The wave 2 window runs in this order:

1. Stop writes at the front end and wait for replication to catch up.
2. Run the final sync of the database and the documents, and compare row counts and checksums.
3. Point the front end at the API in Azure.
4. Run the smoke tests and the claims totals check; continue or roll back at the end of the window.

# Rollback {#sec-rollback}

Every wave keeps its AWS workloads running, unchanged, until the parallel run ends. Rolling back means pointing the front end back at AWS inside the window. After the window, changes made in Azure replicate back to AWS until the wave is accepted, so a rollback during the parallel run loses no claim.

# Validation and Acceptance {#sec-validation_and_acceptance}

Each wave is rehearsed once in a test environment with a copy of production data before its window. Acceptance needs the checks of the wave to pass, the claims totals to match between the two platforms every day of the parallel run, and the owner of each workload to sign the acceptance record [@cloudmig-handbook-18-1-4].

# Decommissioning {#sec-decommissioning}

The AWS workloads of a wave are switched off after its acceptance; the data is deleted after the final export is kept with the programme records. The AWS account closes after wave 3, at the end of June 2027.

# Risks {#sec-risks}

The risk register lists and scores the risks of the programme. The three that shape this plan:

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| The copy of the documents takes longer than planned | High | Bulk copy weeks before wave 2; only changes are copied in the window |
| An undocumented dependency on the reporting server | Medium | Read its connection logs for a month before wave 3 |
| Both estates run longer than six months | Medium | Each wave has a fixed rollback point and a decision date |

# Communication {#sec-communication}

The programme board receives a weekly note with the wave, the open risks and the next gate. Claims handlers are told two weeks before each window, and again on the day.

# Exit Plan {#sec-exit_plan}

The exit plan for Azure is the one DORA asks for [@cloudmig-handbook-18-2-4]: the claims data and documents are exported in open formats every quarter, PostgreSQL dumps and the original files, and one export a year is restored in a test environment outside Azure. This migration is itself the first exercise of such an exit, from AWS.
