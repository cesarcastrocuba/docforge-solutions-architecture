---
title: "Risk Register: Multi-Region Tenant Records Platform"
doc_type: risk-register
subtitle: "Risks, assumptions, issues, dependencies and technical debt of the recovery design"
initiative: "Multi-region tenant records platform"
version: "1.0.0"
status: active
owner: "Principal architect"
review_date: "2026-12-03"
scale: 5
language: en
date: "2026-12-03"
data:
  items: "data/items.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Head of reliability engineering"
    - "Security engineering lead"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Principal architect"
      changes: "First approved version"
---

# Context and Scope {#sec-context_and_scope}

The register covers the recovery and tenancy design of the tenant records platform: the regional application planes, the control plane, the EU warm standby, global DNS routing and the isolated backups. It records what could stop the platform from meeting the recovery objectives in its BCDR plan, which serves regulated tenants with defined RTO and RPO [@mrsaas-handbook-a2]. Commercial and product risks are out of scope.

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Risks and technical debt are scored on two dimensions from 1 to 5. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without tenants noticing, to 5, a missed recovery objective for a regulated tenant. The score is their product; DocForge's bands are high from 15, medium from 6 to 14 and low up to 5. Assumptions, issues and dependencies are not scored; they carry an owner, a due date and a status.

A high risk is accepted only with a named owner and a treatment. Every score is a judgement for this example, not a measurement.

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

<!-- raid-log -->

# Risks {#sec-risks}

<!-- risk-matrix -->

<!-- risk-register -->

The risks follow the threats in the BCDR plan and the trade-off in the reference architecture: active-active improves regional continuity but complicates writes, identity, replication and failover [@mrsaas-handbook-a2].

# Assumptions {#sec-assumptions}

- **A-01** The two EU regions fail independently. If they do not, the warm standby protects nothing and EU records fall back to backup and restore.
- **A-02** Regulated tenants accept the published RPO for EU records. If not, the EU records tier moves towards active-active, at the cost the TCO shows.

# Issues {#sec-issues}

- **I-01** The last UK restore drill took longer than the UK records RTO. The treatment automates the remaining manual rebuild steps (T-01) and repeats the drill.

# Dependencies {#sec-dependencies}

- **D-01** Tenants sign in through their own identity providers. The platform cannot recover them, so the BCDR plan lists them and tenant contracts state the shared responsibility.

# Technical Debt {#sec-technical_debt}

- **T-01** Part of the UK region rebuild is run by hand. It slows the restore and lets the region drift from its code, which is what the handbook's provisioning with infrastructure as code avoids [@mrsaas-handbook-a2].

# Treatment Plan {#sec-treatment_plan}

| Item | Treatment | Effectiveness measure |
| :--- | :--- | :--- |
| R-01 | Regional failover drill after every significant change | Measured RTO and RPO inside the EU objective |
| R-02, I-01, T-01 | Automate the UK rebuild; repeat the restore drill | Measured restore inside the UK objective |
| R-03 | Immutable backups and a restore test of a single tenant | A tenant restored from backup to a chosen point |
| R-04 | Test that stops the control plane under tenant traffic | No tenant request fails during the test |
| R-05 | Separate backup account, credentials and keys | Production credentials cannot read or delete backups |
| R-06 | Retained; reviewed if tenants ask for a shorter RPO | Decision recorded with the TCO |

The measures follow the handbook's evidence: a restore exercise with measured duration and data loss, and an isolated backup copy with an immutability or retention control [@mrsaas-handbook-12-4-2].

# Monitoring and Review {#sec-monitoring_and_review}

The principal architect reviews the register after every drill and every incident that touches recovery, and reports high risks to the chief technology officer. An item closes only with the evidence named in its effectiveness measure.
