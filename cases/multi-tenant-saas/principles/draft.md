---
title: "Architecture Principles: Multi-Tenant Case Management"
subtitle: "The rules every design for the case-management product is reviewed against"
doc_type: principles
scope: "The B2B case-management product: application plane, control plane and deployment stamps"
owner: "Architecture review board"
language: en
date: "2026-12-03"
data:
  principles: "data/principles.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Architecture review board"
  reviewers:
    - "Product engineering leads"
    - "Security engineering"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Architecture review board"
      changes: "First approved version"
---

# Purpose and Scope {#sec-purpose}

The product serves about 800 tenants, most of them small, and about twenty regulated customers with contractual data-location and isolation terms [@mtsaas-handbook-a7]. These principles apply to every service of the application plane, the control plane and the deployment stamps, whether a team builds a new service or changes one that runs.

Each statement is a rule a design review can test; the rationale names the risk it removes, and the implications say what compliance costs.

<!-- standards -->

# Principles {#sec-principles}

The principles condense the handbook's guidance on multi-tenant architecture [@mtsaas-handbook-11-7] into rules for this product. The table is generated from the data file, so every document quotes the same wording.

<!-- principles -->

# Standards and Guidelines {#sec-standards}

| Standard | Scope | Status |
| :--- | :--- | :--- |
| Tenancy decision record | Every layer that stores or moves tenant data | Mandatory |
| Tenant context in event metadata | Every event and background job | Mandatory |
| Row-level policy or tenant-scoped credential | Every pooled store | Mandatory |
| Quota per tier at the entry point | Every public API and report operation | Mandatory |
| Ring rollout | Every release | Guideline |

: Standards that make the principles testable {#tbl-standards}

# Exceptions and Waivers Process {#sec-exceptions}

1. The team asks for a waiver naming the principle, the service, the reason and the duration.
2. The review board assesses the residual risk with security engineering and records the decision.
3. A waiver has an expiry date and an owner; an expired waiver is a finding until the team complies.

A waiver of P-02 for a pooled store is not granted: a store that cannot enforce tenant scope holds dedicated data only.

# Governance and Review {#sec-governance}

The architecture review board owns these principles and reviews them when a new tier, a new regulation or a repeated waiver changes the risk. The cross-tenant test suite, the noisy-tenant load test, the control-plane outage test and the quarterly single-tenant restore are the evidence each review looks at [@mtsaas-handbook-a7].
