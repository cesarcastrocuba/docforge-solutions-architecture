# Architecture Principles: Multi-Tenant Case Management

*The rules every design for the case-management product is reviewed against*

2026-12-05
<a id="sec-purpose"></a>

# Purpose and Scope

The product serves about 800 tenants, most of them small, and about twenty regulated customers with contractual data-location and isolation terms [1]. These principles apply to every service of the application plane, the control plane and the deployment stamps, whether a team builds a new service or changes one that runs.

Each statement is a rule a design review can test; the rationale names the risk it removes, and the implications say what compliance costs.

This document follows [TOGAF Standard, 10th Edition, architecture principles](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-principles"></a>

# Principles

The principles condense the handbook's guidance on multi-tenant architecture [2] into rules for this product. The principles below are generated from the data file and grouped by TOGAF domain (business, data, application, technology), so every document quotes the same wording.

## P-05 · One release, declared options

**Domain:** Business

### Statement

All tenants run the same release; tenant-specific behaviour comes only from declared configuration options.

### Rationale

Every custom branch multiplies the test matrix, and version pinning has a cost that someone must pay.

### Implications

Feature options are added to the product, not branched per customer; a pinned version is a priced commercial exception; changes roll out by tenant ring.

### Status

Approved

## P-06 · Per-tenant promises are measured

**Domain:** Data

### Statement

Residency, single-tenant recovery and cost are stated per tenant only where a tested path delivers them.

### Rationale

Contracts promise recovery and residency per customer while shared infrastructure delivers them only for the fleet unless designed otherwise.

### Implications

A data-location record per tenant; a quarterly single-tenant restore with measured time; a cost report by tenant and tier.

### Status

Approved

## P-02 · Tenant context is verified, carried and enforced below the code

**Domain:** Application

### Statement

Work runs only for a verified application tenant, the context travels with requests, events and jobs, and stores enforce it so a missed filter fails closed.

### Rationale

In a pool, isolation is only as strong as the least careful query.

### Implications

Row-level policies or tenant-scoped credentials on every pooled store; producers declare and are checked for the tenant of each event; a query without tenant context returns an error, not data.

### Status

Approved

## P-03 · Every tenant has a stated capacity

**Domain:** Application

### Statement

Quotas and rate limits apply per tenant and per tier at the entry point and on expensive operations, and heavy work runs on its own capacity.

### Rationale

Without per-tenant limits, the largest customer's batch job becomes everyone's incident while the fleet average looks normal.

### Implications

Limits are published per tier; exports run on a separate worker pool; latency, errors and saturation are measured per tenant.

### Status

Approved

## P-01 · Tenancy is decided per layer

**Domain:** Technology

### Statement

Each layer, compute, storage, messaging and keys, records whether it is pooled or dedicated, and for which tier.

### Rationale

The tenancy model is the largest single determinant of isolation strength, unit cost, operational effort and onboarding speed, and it is expensive to change once tenant data exists.

### Implications

A new store or queue cannot ship without its tenancy entry in the tenancy decision record; tiers map to designed paths, never to one-off deployments.

### Status

Approved

## P-04 · The control plane can fail without stopping tenants

**Domain:** Technology

### Statement

Onboarding, configuration, tier changes and offboarding run in a control plane that the application plane does not need in order to serve existing tenants.

### Rationale

A management failure must not interrupt running tenants, and manual lifecycle steps produce tenants that differ in undocumented ways.

### Implications

Onboarding is an idempotent, resumable workflow; tenant configuration is versioned data; a test takes the control plane down under tenant traffic.

### Status

Approved

<a id="sec-applying"></a>

# Applying the Principles

<a id="sec-review_tests"></a>

## How a review tests each principle

For each principle, the table gives the question the reviewer asks, the evidence that answers it, and an example of a design that fails it:

| Principle | Review question | Evidence | A design that fails |
| :--- | :--- | :--- | :--- |
| P-01 | Which tier shares this store, and which has its own? | The store's row in the RFC's tenancy table | A new cache shared by every tier, with no entry |
| P-02 | What happens to a query that forgets the tenant? | A test that omits the filter and gets only its own tenant's rows, and one that sets no tenant and gets an error | A reporting job that connects with an all-tenant credential |
| P-03 | What stops one tenant using all of this? | The quota per tier and the noisy-tenant load test | A bulk import endpoint with no rate limit |
| P-04 | Does a request for an existing tenant call the control plane? | The control-plane outage test under traffic | The API reading tier limits from the control plane on every call |
| P-05 | Is this behaviour a declared option or a branch? | The option in the configuration schema | A flag checked against one tenant's identifier in code |
| P-06 | Which tested path delivers what the contract promises? | The data-location record, restore drill or cost report | A contract clause promising a restore time never measured |

<a id="sec-tensions"></a>

## How the principles pull against each other

- **P-03 against P-05.** Fair capacity tempts teams to give a large tenant special limits in code. The answer is a tier, or a declared quota option, not a branch.
- **P-02 against cost.** Enforcing tenant context in every store adds a predicate to every query; the load test of a pooled stamp measures that cost.
- **P-06 against sales.** A promise the product cannot yet keep is a sale lost now or a breach later. Sales offers only what a tested path delivers; the roadmap moves the path forward.

<a id="sec-standards"></a>

# Standards and Guidelines

<a id="tbl-standards"></a>**Table 2.** Standards that make the principles testable

| Standard | Scope | Status |
| :--- | :--- | :--- |
| Tenancy decision record | Every layer that stores or moves tenant data | Mandatory |
| Tenant context in event metadata | Every event and background job | Mandatory |
| Row-level policy or tenant-scoped credential | Every pooled store | Mandatory |
| Quota per tier at the entry point | Every public API and report operation | Mandatory |
| Ring rollout | Every release | Guideline |

<a id="sec-exceptions"></a>

# Exceptions and Waivers Process

1. The team asks for a waiver naming the principle, the service, the reason and the duration.
2. The review board assesses the residual risk with security engineering and records the decision.
3. A waiver has an expiry date and an owner; an expired waiver is a finding until the team complies.

A waiver of P-02 for a pooled store is not granted: a store that cannot enforce tenant scope holds dedicated data only.

The product did not start from these principles, so today's design breaks some of them. The current pooled database relies on filters in the code and fails P-02. It is listed as a gap, not waived: the row-level policies of phase 1 close it by 2027-06-30, and until then no new store may join it. Two other gaps have waivers with an end date:

| Waiver | Principle | Service | Reason | Expires | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| W-01 | P-03 | Case API and exports | No limit per tenant until the identity gateway enforces quotas, in phase 1 | 2027-06-30 | Head of platform |
| W-02 | P-06 | Contracts of four Regulated tenants | They promise a restore time for one tenant that has never been measured; no new contract may promise it until the first drill passes | 2027-12-31 | Head of site reliability |

The gap and the waivers are illustrative [3]. The review board reports open waivers to the CTO each quarter.

<a id="sec-governance"></a>

# Governance and Review

The architecture review board owns these principles and reviews them when a new tier, a new regulation or a repeated waiver changes the risk. The cross-tenant test suite, the noisy-tenant load test, the control-plane outage test and the quarterly single-tenant restore are the evidence each review looks at [1].

| Measure | Principle | Reported |
| :--- | :--- | :--- |
| Cross-tenant test failures | P-02 | Every build; zero to release |
| Tenants throttled, and other tenants' objectives during it | P-03 | Monthly |
| Tenant requests failed during the control-plane outage test | P-04 | Each test; zero to pass |
| Open waivers and their age | All | Quarterly |
| Single-tenant restore time against objective | P-06 | Quarterly |

A new team goes through the review table with a reviewer in its first design review.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7: Multi-tenant architecture*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd
3. DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.
