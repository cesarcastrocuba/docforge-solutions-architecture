# Capability Map: Multi-Tenant Case Management

*What the product and its tenant management must be able to do, and how mature each capability is*

2026-12-03
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

The map lists what the business must be able to do to serve about 800 tenants with self-service onboarding, a measurable margin per tier and single-tenant recovery [1]. It covers the product's case work and the capabilities that manage tenants. Maturity runs from 1 (initial) to 5 (optimised); the scores and owners are illustrative.

The map is written for the CTO and the head of platform, who decide where the programme invests first. A capability is what the business must be able to do, regardless of which team or application does it; the application portfolio says which applications realise each one.

| Level | Meaning in this map |
| :--- | :--- |
| 1 Initial | Done by hand or not at all; results depend on who does it |
| 2 Repeatable | Scripted or documented, but not tested end to end |
| 3 Defined | Automated, tested, with an owner and a measure |
| 4 Managed | Measured against an objective and reported |
| 5 Optimised | Improved from its measures without being asked |

This document follows BIZBOK Guide (Business Architecture Guild) and [TOGAF Standard, 10th Edition](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-capability_map"></a>

# Capability Map

[Figure 1](#fig-capability-map) shows the four level 1 capabilities with their children, coloured by maturity.

<a id="fig-capability-map"></a>

![Elements: Crypto-shredding (capability). Boundaries: Case work, Case intake, Case search, Reporting and export, Tenant lifecycle, Onboarding, Tier change, Offboarding, Tenant isolation, Tenant context, Fair capacity, Data residency, Service operations, Ring rollout, Single-tenant restore, Usage metering.](draft_files/diagram-1.svg)

Figure 1. Capability map diagram: The case-management product, its control plane and its operations

<a id="sec-capability_definitions"></a>

# Capability Definitions

| Level | ID | Capability | Parent | Heat | Owner | Applications |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | case-work | Case work | — | 4 | Product lead | Case Manager |
| 1 | tenant-lifecycle | Tenant lifecycle | — | 2 | Platform lead | Tenant Registry, Onboarding Workflow |
| 1 | tenant-isolation | Tenant isolation | — | 3 | Security lead | Identity Gateway, Key Service |
| 1 | service-ops | Service operations | — | 2 | Operations lead | Stamp Deployer, Usage Meter |
| 2 | case-intake | Case intake | Case work | 4 | Product lead | Case Manager |
| 2 | case-search | Case search | Case work | 3 | Product lead | Case Manager, Search Service |
| 2 | reporting | Reporting and export | Case work | 2 | Product lead | Report Builder, Export Workers |
| 2 | onboarding | Onboarding | Tenant lifecycle | 2 | Platform lead | Onboarding Workflow |
| 2 | tier-change | Tier change | Tenant lifecycle | 1 | Platform lead | Onboarding Workflow |
| 2 | offboarding | Offboarding | Tenant lifecycle | 1 | Platform lead | Tenant Registry |
| 2 | context | Tenant context | Tenant isolation | 3 | Security lead | Identity Gateway |
| 2 | fair-capacity | Fair capacity | Tenant isolation | 2 | Platform lead | Identity Gateway |
| 2 | residency | Data residency | Tenant isolation | 3 | Security lead | Tenant Registry |
| 2 | ring-rollout | Ring rollout | Service operations | 3 | Operations lead | Stamp Deployer |
| 2 | tenant-restore | Single-tenant restore | Service operations | 1 | Operations lead | Restore Tool |
| 2 | metering | Usage metering | Service operations | 2 | Finance lead | Usage Meter |
| 3 | crypto-shred | Crypto-shredding | Offboarding | 1 | Security lead | Key Service |

| Level | Capabilities | Average heat |
| ---: | ---: | ---: |
| 1 | 4 | 2.8 |
| 2 | 12 | 2.2 |
| 3 | 1 | 1.0 |

<a id="sec-heat_map_analysis"></a>

# Heat Map Analysis

Case work is the most mature column: it is the product customers buy, and it has had most of the investment. Reporting and export is its weakest part, because large reports run on the same capacity as the case API.

Tenant lifecycle is the least mature. Onboarding is a set of scripts, and tier change, offboarding and crypto-shredding have never been designed end to end; the handbook asks for onboarding as a resumable workflow and offboarding with deletion evidence [2]. Single-tenant restore is at level 1: today a restore rewinds every tenant in the pooled database.

<a id="sec-target_maturity"></a>

## Target maturity

| Capability | Today | Target | Why the target | Measure that shows it |
| :--- | ---: | ---: | :--- | :--- |
| Onboarding | 2 | 4 | Growth without a person per tenant | Operator time per new Standard tenant: none |
| Tier change | 1 | 3 | Business tenants moving to Regulated | A tier change run as a workflow, tested |
| Offboarding | 1 | 3 | Contracts require deletion evidence | Deletion certificate per offboarded tenant |
| Crypto-shredding | 1 | 3 | Regulated tenants' keys destroyed at exit | Key destruction logged and verified |
| Fair capacity | 2 | 4 | One tenant must not slow the rest | Noisy-tenant load test; throttling reported monthly |
| Single-tenant restore | 1 | 4 | Recover one tenant without rewinding all | Quarterly measured restore within objective |
| Usage metering | 2 | 3 | Margin per tier | Cost to serve per tier reported monthly |
| Reporting and export | 2 | 3 | Heavy exports off the interactive path | Exports on their own pool; API latency kept during exports |

Targets above 3 are set only where the brief names a measurable objective; elsewhere level 3 is enough [3].

<a id="sec-application_mapping"></a>

# Application Mapping

The applications named in the map are assessed in the application portfolio. Three capabilities at level 1 or 2 depend on applications that the portfolio marks for migration: onboarding, single-tenant restore and usage metering.

<a id="sec-recommendations"></a>

# Recommendations

1. Raise onboarding and offboarding to level 3 first: the control plane is the precondition for self-service growth.
2. Raise single-tenant restore to level 3 with a quarterly measured exercise [1].
3. Raise fair capacity to level 3 with quotas per tier and a noisy-tenant load test.
4. Raise usage metering to level 3 so the board can judge tier prices on cost to serve.
5. Leave case intake and case search where they are: they are mature enough, and investing there does not move any objective in the brief.

The order follows dependency as well as gap: tier change and offboarding reuse the onboarding workflow, and crypto-shredding needs per-tenant keys, which arrive with the first regulated stamp. The map is reviewed each quarter with the scores re-assessed by each owner and challenged by the review board.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7: Multi-tenant architecture*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch11-application-architecture.qmd
3. DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.
