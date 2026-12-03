---
title: "Risk Register: Claims Service Migration"
doc_type: risk-register
subtitle: "Risks, assumptions, dependencies and technical debt of the move from AWS to Azure"
initiative: "Claims platform consolidation"
version: "1.0.0"
status: active
owner: "Claims platform architecture"
review_date: "2026-12-03"
scale: 5
language: en
date: "2026-12-03"
data:
  items: "data/items.csv"
document_control:
  version: "1.0.0"
  status: "Review"
  owner: "Claims platform architecture"
  reviewers:
    - "Programme manager"
    - "Data team lead"
  approvers:
    - "Head of claims IT"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Claims platform architecture"
      changes: "Register for the three waves, ready for review"
---

# Context and Scope {#sec-context_and_scope}

The register covers the migration of the claims service from AWS to Azure in three waves, from January to June 2027, as the migration plan describes [@cloudmig-assumptions]. It records what could stop a wave, lose data, or keep both estates running longer than planned, and the exit strategy the service needs once it runs on one provider [@cloudmig-handbook-18-2-4]. The group's landing zone and the claims process are out of scope.

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Risks and technical debt are scored from 1 to 5 on two dimensions. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without handlers noticing, to 5, claims lost or a regulatory breach. The score is their product; DocForge's bands are high from 15, medium from 6 to 14 and low up to 5. Assumptions and dependencies are not scored; they carry an owner, a due date and a status.

Every score is a judgement for this example, not a measurement [@cloudmig-assumptions].

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

<!-- raid-log -->

# Risks {#sec-risks}

<!-- risk-matrix -->

<!-- risk-register -->

The handbook's pitfall is to treat the plan as a schedule: teams skip the parallel run to protect a date and find the gap in production [@cloudmig-handbook-18-1-4]. R-01, R-02 and R-04 are the risks that pitfall would turn into incidents.

# Assumptions {#sec-assumptions}

- **A-01** The group's landing zone serves the claims service from wave 1. If it does not, wave 1 waits, and R-02 grows.
- **A-02** Egress from AWS costs about EUR 400. It is small against the run cost, so a change does not alter the TCO's answer.

# Issues {#sec-issues}

None yet: the programme starts in January 2027.

# Dependencies {#sec-dependencies}

- **D-01** The private link between the two clouds, provided by the group cloud platform team, carries the pilot batch's queries in wave 1 and the replication in wave 2.

# Technical Debt {#sec-technical_debt}

- **T-01** The front end is rehosted as it is, so its virtual machines still need manual patching and scaling. The debt is retained: the front end holds no state and changes rarely, and the team revisits it after wave 3.

# Treatment Plan {#sec-treatment_plan}

| Item | Treatment | Effectiveness measure |
| :--- | :--- | :--- |
| R-01 | Bulk copy weeks before wave 2; only changes are copied in the window | The rehearsal copies the last changes inside one hour |
| R-02 | A fixed rollback point and a decision date for each wave | No wave passes its decision date undecided |
| R-03 | Read the reporting server's connection logs for a month before wave 3 | Every reader has a named replacement |
| R-04 | Continuous replication, a final sync and checksums in the window | Row counts and checksums match before the switch |
| R-05 | Avoided: the API, the database and the documents move together in wave 2 | Closed when the wave 2 plan was agreed |
| R-06 | Quarterly export in open formats; one restore a year outside Azure | A restore outside Azure, with its duration recorded |

R-06 follows the handbook: the evidence of portability is an exercised export and a named alternative, not a design principle [@cloudmig-handbook-18-2-4].

# Monitoring and Review {#sec-monitoring_and_review}

The programme manager reviews the register at every wave gate and every week during a parallel run, and reports high risks to the programme board. An item closes only with the evidence named in its effectiveness measure.
