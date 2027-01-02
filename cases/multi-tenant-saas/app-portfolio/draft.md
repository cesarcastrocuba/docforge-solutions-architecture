# Application Portfolio Assessment: Multi-Tenant Case Management

*TIME assessment of the applications that run the product and its tenants*

2026-12-05
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This assessment covers thirteen applications: eleven that run the case-management product and manage its tenants today, and two in build, the Tenant Registry and the Export Workers. They span the product itself, the control plane, the operations tooling and the metering. It decides which to invest in, migrate, tolerate or eliminate as the tenancy and control plane programme proceeds. Office and HR tools are out of scope. The applications, scores and costs are illustrative.

This document follows [Gartner TIME model](https://www.gartner.com/en/information-technology/glossary/time-tolerate-invest-migrate-eliminate) and [TOGAF Standard, 10th Edition, Application Portfolio Catalog](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-method"></a>

# Method

The method follows the Gartner TIME model. Every application is scored from 1 to 5 on business value and on technical fit with the target architecture, and the decision follows from a threshold of 3:

<a id="tbl-portfolio-rule"></a>**Table 1.** The rule that derives TIME from the two scores

| Business value | Technical fit | TIME decision |
| :--- | :--- | :--- |
| 3 or more | 3 or more | Invest |
| 3 or more | below 3 | Migrate |
| below 3 | 3 or more | Tolerate |
| below 3 | below 3 | Eliminate |

Technical fit is judged against the target: tenant context enforced below the code, per-tier quotas, a control plane apart from the application plane, and per-tenant recovery and metering [1].

Each owner scored their applications; the review board challenged every score below 3 and every score of 5 in a session with the owners. Annual cost covers hosting, licences and the engineering time spent keeping the application running, not new features [2]. The two applications in build are scored on their design and carry no annual cost yet.

<a id="sec-catalog"></a>

# Application Catalog

<a id="tbl-portfolio-catalog"></a>**Table 2.** Application catalog

| ID | Application | Owner | Capability | Lifecycle |
| :--- | :--- | :--- | :--- | :--- |
| billing-export | Billing Spreadsheet Export | Finance systems | metering | active |
| case-manager | Case Manager | Product engineering | case-intake | active |
| export-workers | Export Workers | Platform team | reporting | in build |
| identity-gateway | Identity Gateway | Platform team | context | active |
| key-service | Key Service | Security engineering | crypto-shred | active |
| onboarding-scripts | Onboarding Scripts | Operations team | onboarding | retiring |
| onboarding-workflow | Onboarding Workflow | Platform team | onboarding | active |
| release-pipeline | Release Pipeline | Operations team | ring-rollout | active |
| report-builder | Report Builder | Product engineering | reporting | active |
| restore-tool | Restore Tool | Operations team | tenant-restore | active |
| search-service | Search Service | Product engineering | case-search | active |
| tenant-registry | Tenant Registry | Platform team | residency | in build |
| usage-meter | Usage Meter | Finance systems | metering | active |

<a id="tbl-portfolio-assessment"></a>**Table 3.** Application assessment

| ID | Business value | Technical fit | Annual cost | Users | TIME |
| :--- | :---: | :---: | ---: | ---: | :--- |
| billing-export | 2 | 3 | €18,000.00 | 6 | Tolerate |
| case-manager | 5 | 4 | €310,000.00 | 24,000 | Invest |
| export-workers | 3 | 4 | €0.00 | 0 | Invest |
| identity-gateway | 5 | 3 | €70,000.00 | 24,000 | Invest |
| key-service | 4 | 3 | €45,000.00 | 0 | Invest |
| onboarding-scripts | 2 | 1 | €60,000.00 | 12 | Eliminate |
| onboarding-workflow | 4 | 2 | €25,000.00 | 40 | Migrate |
| release-pipeline | 4 | 2 | €35,000.00 | 12 | Migrate |
| report-builder | 4 | 2 | €120,000.00 | 9,000 | Migrate |
| restore-tool | 4 | 1 | €15,000.00 | 12 | Migrate |
| search-service | 4 | 3 | €85,000.00 | 24,000 | Invest |
| tenant-registry | 5 | 4 | €0.00 | 0 | Invest |
| usage-meter | 3 | 2 | €20,000.00 | 15 | Migrate |

<a id="sec-time_assessment"></a>

# TIME Assessment

<a id="tbl-portfolio-time"></a>**Table 4.** TIME matrix

| Business value / Technical fit | Strong fit (3-5) | Weak fit (1-2) |
| :--- | :--- | :--- |
| High value (3-5) | **Invest**: Case Manager, Export Workers, Identity Gateway, Key Service, Search Service, Tenant Registry | **Migrate**: Onboarding Workflow, Release Pipeline, Report Builder, Restore Tool, Usage Meter |
| Low value (1-2) | **Tolerate**: Billing Spreadsheet Export | **Eliminate**: Onboarding Scripts |

<a id="sec-cost_by_quadrant"></a>

# Cost by Quadrant

<a id="tbl-portfolio-cost"></a>**Table 5.** Annual cost per quadrant

| TIME quadrant | Applications | Annual cost |
| :--- | ---: | ---: |
| Invest | 6 | €510,000.00 |
| Migrate | 5 | €215,000.00 |
| Tolerate | 1 | €18,000.00 |
| Eliminate | 1 | €60,000.00 |
| **Total** | **13** | **€803,000.00** |

<a id="sec-score_rationale"></a>

# Score Rationale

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

<a id="sec-recommendations"></a>

# Recommendations

- **Migrate the Report Builder** to run reports on the export worker pool under the per-tenant report quota, so a large report no longer slows the case API.
- **Migrate the Onboarding Workflow** to a resumable workflow that creates identity configuration, resources, keys, quotas and default settings [1], then **eliminate the Onboarding Scripts**.
- **Migrate the Restore Tool** to point-in-time extraction into a side store, the single-tenant recovery path the design relies on [3].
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

The savings are illustrative [2]. The main gain is not the saving but the capability: self-service onboarding, single-tenant restore and a known margin per tier.

Risks of these decisions: eliminating the scripts before the workflow handles every tenant shape would strand some tenants on manual steps, so the scripts stay until the workflow has onboarded every tier once; and the Restore Tool's migration needs an extraction for every table that holds tenant data, which product teams must keep up to date. The same extraction moves tenants between stamps, so a missing table would show up in the first move.

<a id="sec-roadmap_link"></a>

# Roadmap Link

The order follows the architecture vision's phases. Onboarding and reports belong to phase 1, the release pipeline and the extraction tool to phase 2, and the restore drill, metering and the billing export to phase 3. Self-service onboarding, single-tenant recovery and a measured margin are the company's three needs [3].

The portfolio is re-scored every six months and after each migration completes. An application moves quadrant only on evidence: a migrated Restore Tool, for example, is re-scored after its first measured single-tenant restore.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7: Multi-tenant architecture*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd
2. DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
