# The claims service moves to Azure in three waves, each with a way back

*Cloud-to-cloud migration: the options, the waves, the cost and the exit plan*

Claims platform architecture · 2026-12-05
# The claims service moves to Azure in three waves, each with a way back

<sub>STEERING COMMITTEE · CLAIMS PLATFORM CONSOLIDATION</sub>

The options, the waves, the cost and the exit plan

<details>
<summary>Speaker notes</summary>

Three parts: why the service moves and how deep each change is, how the waves move it, and what it costs and what could stop it. Every figure in this deck is illustrative.

</details>

## Why the service moves, and how deep each change is

One cloud for the group, an option per workload

<sub>DRIVERS</sub>

## The group consolidates on one cloud; DORA asks for an exit plan

### One cloud

- The group runs on Azure West Europe
- Claims is the last large service on AWS

### Exit strategy

- Claims handling is a critical function
- DORA requires an exit strategy, Article 28(8)

### Operating burden

- The API, database and batch run on VMs
- Managed services remove their patching

Source: European Union (2022). *Regulation (EU) 2022/2554 (DORA): ICT third-party risk, Articles 28 to 30*. https://eur-lex.europa.eu/eli/reg/2022/2554/oj

<details>
<summary>Speaker notes</summary>

The ADR records the decision and the options rejected: staying on AWS, moving every virtual machine as it is, and rebuilding cloud-native.

</details>

<sub>OPTIONS</sub>

## Four workloads are replatformed; the reporting server is retired

| Workload | Option | Target |
|:--- |:--- |:--- |
| Claims API | Replatform | Managed containers |
| Claims database | Replatform | Managed PostgreSQL |
| Document store | Replatform | Blob storage |
| Nightly batch | Replatform | Scheduled container jobs |
| Web front end | Rehost | The same virtual machines on Azure |
| Reporting server | Retire | The group's reporting service |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1.1: Modernization options*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd

<details>
<summary>Speaker notes</summary>

The handbook asks for an option per workload rather than one answer for the whole estate. The front end is rehosted because it holds no state and changes rarely.

</details>

## How the waves move it

A pilot first, then the core, then the front end

<sub>WAVES</sub>

## By the end of June 2027, no workload is left on AWS

<a id="fig-waves"></a>

![Today all six workloads run on AWS. After wave 1 five run on AWS and one on Azure; after wave 2 two on AWS and four on Azure; after wave 3 five on Azure and one is retired.](draft_files/diagram-1.svg)

Figure 1. Units diagram: Claims workloads per cloud after each wave

Source: DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Wave 1 moves the nightly batch: low risk, and it exercises the whole path. Wave 2 moves the database, the documents and the API together, because the API's latency to the database decides where it runs. Wave 3 moves the front end and switches off the reporting server.

</details>

<sub>TARGET</sub>

## In the target, every workload runs in Azure West Europe

<a id="fig-deck-target"></a>

![In the target the claims handler uses the web front end in Azure West Europe; the front end calls the claims API on managed containers, which uses managed PostgreSQL and blob storage; the nightly batch runs as scheduled container jobs.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: Claims service target

<details>
<summary>Speaker notes</summary>

The view is drawn from the same model as the migration plan's today, transition and target views.

</details>

<sub>CUT-OVER</sub>

## Each wave cuts over in four hours and loses no claim

### Before

- Database replicated from 1 March
- One rehearsal with a copy of production

### In the window

- Final sync, then counts and checksums
- Four hours, then continue or roll back

### After

- Four weeks of parallel run
- Changes copied back to AWS until acceptance

Source: DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

If a check fails, the date moves and the parallel run goes on. During that run claims and documents changed in Azure are copied back to AWS, so going back loses nothing. After acceptance a defect is fixed forward.

</details>

## What it costs and what could stop it

Five years of cost, and the risks the register tracks

<sub>COST</sub>

## Over five years the move costs EUR 48,000 more; consolidation decides it

| Scenario | Five-year cost | One-off cost | Run cost a year |
|:--- |:--- |:--- |:--- |
| Stay on AWS | EUR 2,340,000 | None | EUR 456,000 |
| Consolidate on Azure | EUR 2,388,400 | EUR 468,400 | EUR 372,000 |

Source: DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The one-off cost includes six months of running both estates. No egress charge is expected for the switch, made under a Data Act switching request after 12 January 2027. Data sent during the parallel run may be charged at cost, at most about EUR 400. After the move the service saves EUR 84,000 a year, so run cost alone pays the move back in the sixth year. The case rests on one cloud, one operating model and one exit plan, which the ADR records; the committee reviews the TCO with measured cost after the core wave. Both totals include the exit plan DORA requires, about EUR 12,000 a year whichever provider runs the service. The two options cost the same if consolidation frees about 13% of one engineer's time from year 2.

</details>

<sub>RISKS</sub>

## Three risks decide whether the waves hold their dates

### Document copy (R-01, 3 × 4)

- 4 TB cannot move in a window
- Bulk copy from February; only changes move

### Parallel run (R-02, 3 × 4)

- Each extra month adds AWS cost
- A decision date for every wave

### Claims lost (R-04, 2 × 5)

- Writes arrive until the window opens
- Replication, final sync and checksums

Source: DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The register holds fourteen risks, each with an owner, dated actions, a trigger and a residual score; the scores are likelihood × impact. A delay in any of the three tempts a programme to shorten the parallel run. The plan moves the date instead. The fourth risk for this committee is R-06, an untested exit from Azure (3 × 4): the exit plan you approve today treats it with one restore a year outside Azure.

</details>

<sub>DECISION</sub>

## We ask the committee for three approvals today

### The plan

- Three waves, January to June 2027
- A go/no-go before every wave

### The budget

- One-off cost and six months of both estates
- TCO reviewed after the core wave

### The exit plan

- Quarterly exports, first by September 2027
- Yearly restore at AWS, first by December 2027

Source: DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Approving the plan starts the pilot wave on the weekend of 2027-01-23. The chief risk officer approves the exit plan; the head of claims operations accepts each wave for the business.

</details>

## Decision for the committee: approve the pilot wave

One cloud, one operating model, one exit plan

<details>
<summary>Speaker notes</summary>

The risk register gives each risk an owner, dated actions and a trigger. The first gate is the go/no-go of the pilot wave, two days before its window.

</details>
