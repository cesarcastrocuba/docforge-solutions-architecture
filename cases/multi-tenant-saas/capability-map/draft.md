---
title: "Capability Map: Multi-Tenant Case Management"
subtitle: "What the product and its tenant management must be able to do, and how mature each capability is"
doc_type: capability-map
scope: "The case-management product, its control plane and its operations"
heat: "maturity"
language: en
date: "2026-12-03"
data:
  capabilities: "data/capabilities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Product engineering leads"
    - "Operations lead"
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
      changes: "Maturity scale defined; target maturity with reasons and measures; recommendations ordered by dependency"
---

# Purpose and Scope {#sec-purpose_and_scope}

The map lists what the business must be able to do to serve about 800 tenants with self-service onboarding, a measurable margin per tier and single-tenant recovery [@mtsaas-handbook-a7]. It covers the product's case work and the capabilities that manage tenants. Maturity runs from 1 (initial) to 5 (optimised); the scores and owners are illustrative.

The map is written for the CTO and the head of platform, who decide where the programme invests first. A capability is what the business must be able to do, regardless of which team or application does it; the application portfolio says which applications realise each one.

| Level | Meaning in this map |
| :--- | :--- |
| 1 Initial | Done by hand or not at all; results depend on who does it |
| 2 Repeatable | Scripted or documented, but not tested end to end |
| 3 Defined | Automated, tested, with an owner and a measure |
| 4 Managed | Measured against an objective and reported |
| 5 Optimised | Improved from its measures without being asked |

<!-- standards -->

# Capability Map {#sec-capability_map}

@fig-capability-map shows the four level 1 capabilities with their children, coloured by maturity.

<!-- capability-map -->

# Capability Definitions {#sec-capability_definitions}

<!-- capability-definitions -->

# Heat Map Analysis {#sec-heat_map_analysis}

Case work is the most mature column: it is the product customers buy, and it has had most of the investment. Reporting and export is its weakest part, because large reports run on the same capacity as the case API.

Tenant lifecycle is the least mature. Onboarding is a set of scripts, and tier change, offboarding and crypto-shredding have never been designed end to end; the handbook asks for onboarding as a resumable workflow and offboarding with deletion evidence [@mtsaas-handbook-11-7]. Single-tenant restore is at level 1: today a restore rewinds every tenant in the pooled database.

## Target maturity {#sec-target_maturity}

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

Targets above 3 are set only where the brief names a measurable objective; elsewhere level 3 is enough [@mtsaas-assumptions].

# Application Mapping {#sec-application_mapping}

The applications named in the map are assessed in the application portfolio. Three capabilities at level 1 or 2 depend on applications that the portfolio marks for migration: onboarding, single-tenant restore and usage metering.

# Recommendations {#sec-recommendations}

1. Raise onboarding and offboarding to level 3 first: the control plane is the precondition for self-service growth.
2. Raise single-tenant restore to level 3 with a quarterly measured exercise [@mtsaas-handbook-a7].
3. Raise fair capacity to level 3 with quotas per tier and a noisy-tenant load test.
4. Raise usage metering to level 3 so the board can judge tier prices on cost to serve.
5. Leave case intake and case search where they are: they are mature enough, and investing there does not move any objective in the brief.

The order follows dependency as well as gap: tier change and offboarding reuse the onboarding workflow, and crypto-shredding needs per-tenant keys, which arrive with the first regulated stamp. The map is reviewed each quarter with the scores re-assessed by each owner and challenged by the review board.
