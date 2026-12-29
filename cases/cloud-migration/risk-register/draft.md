---
title: "Risk Register: Claims Service Migration"
doc_type: risk-register
subtitle: "Risks, assumptions, dependencies and technical debt of the move from AWS to Azure"
initiative: "Claims platform consolidation"
version: "1.1.0"
status: active
owner: "Claims platform architecture"
review_date: "2026-12-05"
scale: 5
language: en
date: "2026-12-05"
data:
  items: "data/items.csv"
document_control:
  version: "1.1.0"
  status: "Review"
  owner: "Claims platform architecture"
  reviewers:
    - "Programme manager"
    - "Data team lead"
  approvers:
    - "Group CIO"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Claims platform architecture"
      changes: "Register for the three waves, ready for review"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Claims platform architecture"
      changes: "Fourteen risks written as cause, event and consequence; triggers, dated actions and residual scores; categories; new assumptions, an issue and a dependency"
---

# Context and Scope {#sec-context_and_scope}

The register covers the migration of the claims service from AWS to Azure in three waves, from January to June 2027, as the migration plan describes [@cloudmig-assumptions]. It records what could stop a wave, lose data, or keep both estates running longer than planned, and the exit strategy the service needs once it runs on Azure [@cloudmig-handbook-18-2-4]. The group's landing zone and the claims process are out of scope.

It is written for the steering committee and the chief risk officer, who decide which risks the programme accepts, and for the owners named against each entry, who carry out the treatments. Each risk is written as cause, event and consequence, so the treatment can aim at the cause and the trigger can watch for the event.

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Risks and technical debt are scored from 1 to 5 on two dimensions. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without handlers noticing, to 5, claims lost or a breach the supervisor sanctions. The score is their product. The programme's bands: high 15–25, medium 6–14, low 1–5. No risk is high today; the steering committee also hears every risk with impact 5. Assumptions, issues and dependencies are not scored; they carry an owner, a due date and a status.

Every score is a judgement for this example, not a measurement [@cloudmig-assumptions].

The programme's appetite, agreed with the chief risk officer: no residual risk may stay high once a wave starts, and any residual risk with impact 5 needs the head of claims operations to accept it in writing [@cloudmig-assumptions].

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

<!-- raid-log -->

# Risks {#sec-risks}

<!-- risk-matrix -->

<!-- risk-register -->

The handbook's pitfall is to treat the plan as a schedule: teams skip the parallel run to protect a date and find the gap in production [@cloudmig-handbook-18-1]. R-01, R-02 and R-04 are the risks that pitfall would turn into incidents.

## Categories {#sec-categories}

| Category | Risks |
| :--- | :--- |
| Data integrity | R-01, R-04 |
| Schedule and cost | R-02, R-12, R-13 |
| Technical | R-05, R-07, R-08 |
| Dependencies | R-03, R-14 |
| Operational | R-09, R-10 |
| Security and compliance | R-06, R-11 |

# Assumptions {#sec-assumptions}

- **A-01** The group's landing zone serves the claims service from wave 1. If it does not, wave 1 waits, and R-02 grows.
- **A-02** AWS charges no egress for the switch, made under a Data Act switching request after 12 January 2027, when switching charges end (Articles 25 and 29) [@cloudmig-data-act]. Data sent during the parallel run may still be charged at cost (Article 34). At list price all 4.6 TB would cost about EUR 400 (R-12).
- **A-03** Managed PostgreSQL supports the claims schema's extensions and version. The schema is checked against the target by 12 February 2027, three weeks before the wave 2 rehearsal; if it fails, R-07 becomes an issue.
- **A-04** The group's reporting service produces every report the legacy server does. The claims reporting lead compares the two report lists before wave 3.

# Issues {#sec-issues}

- **I-01** There is no complete dependency map for the reporting server. Its connection logs are read from 1 to 31 March 2027, a month that includes one month-end, and the two systems already known are asked first (R-03).

# Dependencies {#sec-dependencies}

- **D-01** The private link between the two clouds, provided by the group cloud platform team, carries the pilot batch's queries in wave 1, the replication in wave 2 and the front end's calls to the API until wave 3. Its failure is R-14.
- **D-02** The claims service's alerts and dashboards move to the group's monitoring toolset before wave 2, so the parallel run is watched from one place.
- **D-03** Before claims data reaches Azure, the group's agreement holds the terms DORA asks for a critical function, and the group has informed its supervisor of the planned use [@cloudmig-dora].

# Technical Debt {#sec-technical_debt}

- **T-01** The front end is rehosted as it is, so its virtual machines still need manual patching and scaling. The debt is retained: the front end holds no state and changes rarely, and the team revisits it after wave 3.

# Treatment Plan {#sec-treatment_plan}

Each treatment names its actions with dates, the trigger that says the risk is materialising, and the residual score expected once the actions are done (likelihood × impact).

| Item | Actions and dates | Trigger | Residual |
| :--- | :--- | :--- | :--- |
| R-01 | Start the bulk copy by 2027-02-08; copy only changes in the window; rehearse the delta copy by 2027-03-05 | The rehearsal's delta copy takes more than one hour | 1 × 4 = 4 |
| R-02 | Fix a rollback point and a decision date for each wave; report slippage weekly to the steering committee | A wave's decision date passes undecided | 2 × 3 = 6 |
| R-03 | Read the reporting server's connection logs from 2027-03-01 to 2027-03-31; name a replacement for each reader by 2027-04-30 | A reader without a replacement on 2027-05-08, two weeks before wave 3 | 1 × 3 = 3 |
| R-04 | Continuous replication, a schema freeze from 2027-03-01, a final sync and checksums in the window; daily claims totals compared during the parallel run | Row counts or checksums differ before the switch | 1 × 5 = 5 |
| R-05 | Avoided: the API, the database and the documents move together in wave 2 | — | Closed |
| R-06 | Quarterly export in open formats, first by 2027-09-30; one restore a year outside Azure, first by 2027-12-31 | A quarterly export missed, or a restore not completed | 2 × 3 = 6 |
| R-07 | Check every extension and the version against the target by 2027-02-12; replace any unsupported one before the rehearsal | An unsupported extension found after 2027-02-12 | 1 × 4 = 4 |
| R-08 | Load test the API on Azure against today's p95 by 2027-03-05; size the database from the test, not from AWS | p95 on Azure above today's in the load test | 1 × 3 = 3 |
| R-09 | Retained: keep a write-once copy of the AWS data in a separate Azure subscription until 2027-09-23; fix forward with the parallel-run test suite | A defect traced to the move after acceptance | 2 × 3 = 6 |
| R-10 | Freeze non-urgent claims features during waves 2 and 3, agreed by the product owner by 2027-01-15 | Feature requests accepted into a wave month | 2 × 2 = 4 |
| R-11 | Run the group baseline checks on the target before each wave, first by 2027-01-20; security lead signs the gate | A failed baseline check at a wave gate | 1 × 4 = 4 |
| R-12 | Ask AWS by 2027-01-31 for the renewal-period price and for any charge on data sent during the parallel run, which the Data Act still allows at cost; recompute the TCO | A quote above today's rate, or a charge the TCO does not hold | 1 × 3 = 3 |
| R-13 | Schedule every cut-over on a weekend outside month-end [@cloudmig-assumptions] | A cut-over date within the last five working days of a month | 1 × 3 = 3 |
| R-14 | A second path, such as an encrypted tunnel over the internet, with a failover tested by 2027-01-20; link alerts on the group toolset | A link alert, or a failover test that fails | 1 × 3 = 3 |

R-06 follows the handbook, which accepts an exercised export and a named alternative as evidence of portability [@cloudmig-handbook-18-2-4].

R-04 is the only open risk whose residual impact stays at 5. The head of claims operations decides on accepting it in writing by 12 March 2027, with the results of the wave 2 rehearsal in hand. Without that signature, wave 2 does not start.

# Monitoring and Review {#sec-monitoring_and_review}

The programme manager reviews the register at every wave gate and every week during a parallel run, and reports high risks and every risk with impact 5 to the steering committee. An item closes only with the evidence named in its trigger or action. A risk whose trigger fires becomes an issue the same day, with the same owner, and the steering committee hears of it at its next meeting or sooner if its impact is 5.
