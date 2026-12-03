---
title: "Application Portfolio Assessment: Multi-Tenant Case Management"
subtitle: "TIME assessment of the applications that run the product and its tenants"
doc_type: app-portfolio
organisation: "Case-management product company"
version: "1.0.0"
status: "Approved"
owner: "Principal architect"
currency: "EUR"
language: en
date: "2026-12-03"
data:
  applications: "data/applications.csv"
document_control:
  version: "1.0.0"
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
---

# Purpose and Scope {#sec-purpose_and_scope}

This assessment covers the thirteen applications that run the case-management product and manage its tenants: the product itself, the control plane, the operations tooling and the metering. It decides which to invest in, migrate, tolerate or eliminate as the tenancy and control plane programme proceeds. Office and HR tools are out of scope. The applications, scores and costs are illustrative.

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

# Application Catalog {#sec-catalog}

<!-- portfolio-catalog -->

# TIME Assessment {#sec-time_assessment}

<!-- portfolio-time -->

# Cost by Quadrant {#sec-cost_by_quadrant}

<!-- portfolio-cost -->

# Recommendations {#sec-recommendations}

- **Migrate the Report Builder** to run reports on the export worker pool under the per-tenant report quota, so a large report no longer slows the case API.
- **Migrate the Onboarding Workflow** to a resumable workflow that creates identity configuration, resources, keys, quotas and default settings [@mtsaas-handbook-11-7], then **eliminate the Onboarding Scripts**.
- **Migrate the Restore Tool** to point-in-time extraction into a side store, the single-tenant recovery path the design relies on [@mtsaas-handbook-a7].
- **Migrate the Usage Meter** to meter requests, storage and job minutes per tenant, then retire the billing spreadsheet export it feeds.

# Roadmap Link {#sec-roadmap_link}

The migrations follow the architecture vision's next steps: onboarding and the restore path come first, because self-service onboarding and single-tenant recovery are two of the company's three needs [@mtsaas-handbook-a7].
