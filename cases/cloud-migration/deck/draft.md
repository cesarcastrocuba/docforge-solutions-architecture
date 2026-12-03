---
title: "The claims service moves to Azure in three waves, one workload at a time"
subtitle: "Cloud-to-cloud migration: the options, the waves, the cost and the exit plan"
author: "Claims platform architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-03"
topic: "Moving the claims service from AWS to Azure"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Programme board · claims platform consolidation
# The claims service moves to Azure in three waves, one workload at a time
The options, the waves, the cost and the exit plan

Note:
Three parts: why the service moves and how deep each change is, how the waves move it, and what it costs and what could stop it. Every figure in this deck is illustrative.

---

<!-- layout: section -->
# Why the service moves, and how deep each change is
One cloud for the group, an option per workload

---

<!-- layout: cards -->
Kicker: 1 · Drivers
# The group consolidates on one cloud; DORA asks for an exit plan

## One cloud
- The group runs on Azure West Europe
- Claims is the last large service on AWS

## Exit strategy
- Claims handling is a critical function
- DORA requires an exit strategy, Article 28(8) [@cloudmig-handbook-18-2-4]

## Operating burden
- The API, database and batch run on VMs
- Managed services remove their patching

Note:
The ADR records the decision and the options rejected: staying on AWS, and moving every virtual machine as it is.

---

<!-- layout: comparison -->
Kicker: 1 · Options
# Four workloads are replatformed; the reporting server is retired

| Workload | Option | Target |
| :--- | :--- | :--- |
| Claims API {.highlight} | Replatform | Managed containers |
| Claims database {.highlight} | Replatform | Managed PostgreSQL |
| Document store {.highlight} | Replatform | Blob storage |
| Nightly batch {.highlight} | Replatform | Scheduled container jobs |
| Web front end | Rehost | The same virtual machines on Azure |
| Reporting server | Retire | The group's reporting service |

Note:
The handbook asks for an option per workload rather than one answer for the whole estate [@cloudmig-handbook-18-1-1]. The front end is rehosted because it holds no state and changes rarely.
---

<!-- layout: section -->
# How the waves move it
A pilot first, then the core, then the front end

---

<!-- layout: content -->
Kicker: 2 · Waves
# By the end of June 2027, no workload is left on AWS

```diagram
type: units
id: fig-waves
title: "Claims workloads per cloud after each wave"
alt: "Today all six workloads run on AWS. After wave 1 five run on AWS and one on Azure; after wave 2 two on AWS and four on Azure; after wave 3 five on Azure and one is retired."
unit: "one workload"
note: "illustrative"
steps: ["Today", "Wave 1", "Wave 2", "Wave 3"]
series:
  - {label: "AWS", counts: [6, 5, 2, 0]}
  - {label: "Azure", counts: [0, 1, 4, 5]}
  - {label: "Retired", counts: [0, 0, 0, 1]}
```

Note:
Wave 1 moves the nightly batch: low risk, and it exercises the whole path [@cloudmig-assumptions]. Wave 2 moves the database, the documents and the API together, because the API's latency to the database decides where it runs [@cloudmig-assumptions]. Wave 3 moves the front end and switches off the reporting server [@cloudmig-assumptions].

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: 2 · Target
# In the target, every workload runs in Azure West Europe

```diagram
type: deployment
id: fig-deck-target
title: "Claims service target"
alt: "In the target the claims handler uses the web front end in Azure West Europe; the front end calls the claims API on managed containers, which uses managed PostgreSQL and blob storage; the nightly batch runs as scheduled container jobs."
orientation: landscape
spacing: compact
relation_labels: technology
model: ../model/claims.yaml
view: {as_of: target, level: 3}
```

Note:
The view is drawn from the same model as the migration plan's today, transition and target views.

---

<!-- layout: cards -->
Kicker: 2 · Cut-over
# Each wave cuts over in four hours and loses no claim

## Before
- Continuous replication during the parallel run
- One rehearsal with a copy of production

## In the window
- Final sync, then counts and checksums
- Four hours, then continue or roll back [@cloudmig-assumptions]

## After
- Four weeks of parallel run
- AWS kept until the wave is accepted

Note:
The plan never skips the parallel run to protect a date: the date follows the evidence.

---

<!-- layout: section -->
# What it costs and what could stop it
Five years of cost, and the risks the register tracks

---

<!-- layout: comparison -->
Kicker: 3 · Cost
# Over five years the move costs EUR 48,000 more; consolidation decides it

| Scenario | Five-year cost | One-off cost | Run cost a year |
| :--- | :--- | :--- | :--- |
| Stay on AWS | EUR 2,280,000 [@cloudmig-assumptions] | None | EUR 456,000 [@cloudmig-assumptions] |
| Consolidate on Azure {.highlight} | EUR 2,328,400 [@cloudmig-assumptions] | EUR 468,400 [@cloudmig-assumptions] | EUR 372,000 [@cloudmig-assumptions] |

Note:
The one-off cost includes six months of running both estates. After the move the service saves EUR 84,000 a year, so run cost alone pays the move back in the sixth year [@cloudmig-assumptions]. The case rests on one cloud, one operating model and one exit plan, which the ADR records; the board reviews the TCO with measured cost after the core wave.
---

<!-- layout: closing -->
# Decision for the board: approve the pilot wave
The highest risks: the document copy, a longer parallel run, and an untested exit from Azure

Note:
The risk register tracks each with an owner and an effectiveness measure. The exit plan exports the data every quarter and restores one export a year outside Azure.
