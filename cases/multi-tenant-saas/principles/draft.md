---
title: "Architecture Principles: Multi-Tenant Case Management"
subtitle: "The rules every design for the case-management product is reviewed against"
doc_type: principles
scope: "The B2B case-management product: application plane, control plane and deployment stamps"
owner: "Architecture review board"
language: en
date: "2026-12-05"
data:
  principles: "data/principles.yaml"
document_control:
  version: "1.1.0"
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
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Architecture review board"
      changes: "Review question, evidence and failing example per principle; tensions between principles; waiver register; measures"
---

# Purpose and Scope {#sec-purpose}

The product serves about 800 tenants, most of them small, and about twenty regulated customers with contractual data-location and isolation terms [@mtsaas-handbook-a7]. These principles apply to every service of the application plane, the control plane and the deployment stamps, whether a team builds a new service or changes one that runs.

Each statement is a rule a design review can test; the rationale names the risk it removes, and the implications say what compliance costs.

<!-- standards -->

# Principles {#sec-principles}

The principles condense the handbook's guidance on multi-tenant architecture [@mtsaas-handbook-11-7] into rules for this product. The principles below are generated from the data file and grouped by TOGAF domain (business, data, application, technology), so every document quotes the same wording.

<!-- principles -->

# Applying the Principles {#sec-applying}

## How a review tests each principle {#sec-review_tests}

For each principle, the table gives the question the reviewer asks, the evidence that answers it, and an example of a design that fails it:

| Principle | Review question | Evidence | A design that fails |
| :--- | :--- | :--- | :--- |
| P-01 | Which tier shares this store, and which has its own? | The store's row in the RFC's tenancy table | A new cache shared by every tier, with no entry |
| P-02 | What happens to a query that forgets the tenant? | A test that omits the filter and gets only its own tenant's rows, and one that sets no tenant and gets an error | A reporting job that connects with an all-tenant credential |
| P-03 | What stops one tenant using all of this? | The quota per tier and the noisy-tenant load test | A bulk import endpoint with no rate limit |
| P-04 | Does a request for an existing tenant call the control plane? | The control-plane outage test under traffic | The API reading tier limits from the control plane on every call |
| P-05 | Is this behaviour a declared option or a branch? | The option in the configuration schema | A flag checked against one tenant's identifier in code |
| P-06 | Which tested path delivers what the contract promises? | The data-location record, restore drill or cost report | A contract clause promising a restore time never measured |

## How the principles pull against each other {#sec-tensions}

- **P-03 against P-05.** Fair capacity tempts teams to give a large tenant special limits in code. The answer is a tier, or a declared quota option, not a branch.
- **P-02 against cost.** Enforcing tenant context in every store adds a predicate to every query; the load test of a pooled stamp measures that cost.
- **P-06 against sales.** A promise the product cannot yet keep is a sale lost now or a breach later. Sales offers only what a tested path delivers; the roadmap moves the path forward.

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

The product did not start from these principles, so today's design breaks some of them. The current pooled database relies on filters in the code and fails P-02. It is listed as a gap, not waived: the row-level policies of phase 1 close it by 2027-06-30, and until then no new store may join it. Two other gaps have waivers with an end date:

| Waiver | Principle | Service | Reason | Expires | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| W-01 | P-03 | Case API and exports | No limit per tenant until the identity gateway enforces quotas, in phase 1 | 2027-06-30 | Head of platform |
| W-02 | P-06 | Contracts of four Regulated tenants | They promise a restore time for one tenant that has never been measured; no new contract may promise it until the first drill passes | 2027-12-31 | Head of site reliability |

The gap and the waivers are illustrative [@mtsaas-assumptions]. The review board reports open waivers to the CTO each quarter.

# Governance and Review {#sec-governance}

The architecture review board owns these principles and reviews them when a new tier, a new regulation or a repeated waiver changes the risk. The cross-tenant test suite, the noisy-tenant load test, the control-plane outage test and the quarterly single-tenant restore are the evidence each review looks at [@mtsaas-handbook-a7].

| Measure | Principle | Reported |
| :--- | :--- | :--- |
| Cross-tenant test failures | P-02 | Every build; zero to release |
| Tenants throttled, and other tenants' objectives during it | P-03 | Monthly |
| Tenant requests failed during the control-plane outage test | P-04 | Each test; zero to pass |
| Open waivers and their age | All | Quarterly |
| Single-tenant restore time against objective | P-06 | Quarterly |

A new team goes through the review table with a reviewer in its first design review.
