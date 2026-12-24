---
title: "Application Portfolio Assessment: Multi-Tenant Case Management"
subtitle: "TIME assessment of the applications that run the product and its tenants"
doc_type: app-portfolio
organisation: "Case-management product company"
version: "1.1.0"
status: "Approved"
owner: "Principal architect"
currency: "EUR"
language: en
date: "2026-12-05"
data:
  applications: "data/applications.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Product engineering leads"
    - "Finance"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Principal architect"
      changes: "First approved version"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Principal architect"
      changes: "Scores set by what runs today; rationale for every score that drives a decision; order of changes with dependencies and cost effect; risks; re-scoring cadence"
---

# Purpose and Scope {#sec-purpose_and_scope}

This assessment covers thirteen applications: eleven that run the case-management product and manage its tenants today, and two in build, the Tenant Registry and the Export Workers. They span the product itself, the control plane, the operations tooling and the metering. It decides which to invest in, migrate, tolerate or eliminate as the tenancy and control plane programme proceeds. Office and HR tools are out of scope. The applications, scores and costs are illustrative.

<!-- standards -->

# Method {#sec-method}

The method follows the Gartner TIME model. Every application is scored from 1 to 5 on business value and on technical fit with the target architecture, and the decision follows from a threshold of 3:

| Business value | Technical fit | TIME decision |
| :--- | :--- | :--- |
| 3 or more | 3 or more | Invest |
| 3 or more | below 3 | Migrate |
| below 3 | 3 or more | Tolerate |
| below 3 | below 3 | Eliminate |

: The rule that derives TIME from the two scores {#tbl-portfolio-rule}

Technical fit is judged against the target: tenant context enforced below the code, per-tier quotas, a control plane apart from the application plane, and per-tenant recovery and metering [@mtsaas-handbook-11-7].

Each owner scored their applications; the review board challenged every score below 3 and every score of 5 in a session with the owners. Annual cost covers hosting, licences and the engineering time spent keeping the application running, not new features [@mtsaas-assumptions]. The two applications in build are scored on their design and carry no annual cost yet.

# Application Catalog {#sec-catalog}

<!-- portfolio-catalog -->

# TIME Assessment {#sec-time_assessment}

<!-- portfolio-time -->

# Cost by Quadrant {#sec-cost_by_quadrant}

<!-- portfolio-cost -->

# Score Rationale {#sec-score_rationale}

The scores that drive a decision other than Invest, with the reason the board accepted:

| Application | Value | Fit | Why the fit is low | Decision |
| :--- | ---: | ---: | :--- | :--- |
| Release Pipeline | 4 | 2 | Deploys one release to one deployment; knows neither stamps nor rings | Migrate |
| Report Builder | 4 | 2 | Runs reports on the API's capacity, with no per-tenant limit | Migrate |
| Onboarding Workflow | 4 | 2 | Not resumable; stops halfway on any error and needs an operator | Migrate |
| Onboarding Scripts | 2 | 1 | Manual, differ per operator, leave tenants configured differently | Eliminate |
| Restore Tool | 4 | 1 | Restores the whole database, rewinding every tenant | Migrate |
| Usage Meter | 3 | 2 | Meters requests only, not storage or job minutes, so cost per tier is unknown | Migrate |
| Billing Spreadsheet Export | 2 | 3 | Works, but only bridges the meter to finance by hand | Tolerate, then retire |

Three applications are in Invest with a fit of 3, exactly at the threshold. The Identity Gateway signs users in for the whole product and has no tenant context or quotas yet; its standard interfaces can carry both, so the decision is to extend it. The Search Service keeps one index for all tenants and relies on the caller to filter it; the same engine can enforce a credential limited to one tenant and can run a separate index for a regulated tenant. The Key Service holds one key for the deployment today and can hold one per tenant.

# Recommendations {#sec-recommendations}

- **Migrate the Report Builder** to run reports on the export worker pool under the per-tenant report quota, so a large report no longer slows the case API.
- **Migrate the Onboarding Workflow** to a resumable workflow that creates identity configuration, resources, keys, quotas and default settings [@mtsaas-handbook-11-7], then **eliminate the Onboarding Scripts**.
- **Migrate the Restore Tool** to point-in-time extraction into a side store, the single-tenant recovery path the design relies on [@mtsaas-handbook-a7].
- **Migrate the Release Pipeline** to create a stamp from code and to release ring by ring.
- **Migrate the Usage Meter** to meter requests, storage and job minutes per tenant, then retire the billing spreadsheet export it feeds.
- **Invest in the Identity Gateway and the Tenant Registry**: they will carry tenant context and quotas, so every other change depends on them.

| Change | Order | Depends on | Effect on annual cost |
| :--- | ---: | :--- | :--- |
| Onboarding Workflow migrated | 1 | Tenant Registry | Higher during the change |
| Onboarding Scripts eliminated | 2 | Onboarding Workflow | About EUR 60,000 a year saved |
| Report Builder migrated | 3 | Export Workers, quotas in the gateway | The Export Workers add their own hosting |
| Release Pipeline migrated | 4 | Tenant Registry | Higher with every stamp it runs |
| Restore Tool migrated | 5 | Release Pipeline, side store for extraction | Small increase for the side store |
| Usage Meter migrated | 6 | Tenant context on every path | Unchanged |
| Billing Spreadsheet Export retired | 7 | Usage Meter | About EUR 18,000 a year saved |

The savings are illustrative [@mtsaas-assumptions]. The main gain is not the saving but the capability: self-service onboarding, single-tenant restore and a known margin per tier.

Risks of these decisions: eliminating the scripts before the workflow handles every tenant shape would strand some tenants on manual steps, so the scripts stay until the workflow has onboarded every tier once; and the Restore Tool's migration needs an extraction for every table that holds tenant data, which product teams must keep up to date. The same extraction moves tenants between stamps, so a missing table would show up in the first move.

# Roadmap Link {#sec-roadmap_link}

The order follows the architecture vision's phases. Onboarding and reports belong to phase 1, the release pipeline and the extraction tool to phase 2, and the restore drill, metering and the billing export to phase 3. Self-service onboarding, single-tenant recovery and a measured margin are the company's three needs [@mtsaas-handbook-a7].

The portfolio is re-scored every six months and after each migration completes. An application moves quadrant only on evidence: a migrated Restore Tool, for example, is re-scored after its first measured single-tenant restore.
