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
  version: "1.0.0"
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
---

# Purpose and Scope {#sec-purpose_and_scope}

The map lists what the business must be able to do to serve about 800 tenants with self-service onboarding, a measurable margin per tier and single-tenant recovery [@mtsaas-handbook-a7]. It covers the product's case work and the capabilities that manage tenants. Maturity runs from 1 (initial) to 5 (optimised); the scores and owners are illustrative.

<!-- standards -->

# Capability Map {#sec-capability_map}

@fig-capability-map shows the four level 1 capabilities with their children, coloured by maturity.

<!-- capability-map -->

# Capability Definitions {#sec-capability_definitions}

<!-- capability-definitions -->

# Heat Map Analysis {#sec-heat_map_analysis}

Case work is the most mature column: it is the product customers buy, and it has had most of the investment. Reporting and export is its weakest part, because large reports run on the same capacity as the case API.

Tenant lifecycle is the least mature. Onboarding is a set of scripts, and tier change, offboarding and crypto-shredding have never been designed end to end; the handbook asks for onboarding as a resumable workflow and offboarding with deletion evidence [@mtsaas-handbook-11-7]. Single-tenant restore is at level 1: today a restore rewinds every tenant in the pooled database.

# Application Mapping {#sec-application_mapping}

The applications named in the map are assessed in the application portfolio. Three capabilities at level 1 or 2 depend on applications that the portfolio marks for migration: onboarding, single-tenant restore and usage metering.

# Recommendations {#sec-recommendations}

1. Raise onboarding and offboarding to level 3 first: the control plane is the precondition for self-service growth.
2. Raise single-tenant restore to level 3 with a quarterly measured exercise [@mtsaas-handbook-a7].
3. Raise fair capacity to level 3 with quotas per tier and a noisy-tenant load test.
