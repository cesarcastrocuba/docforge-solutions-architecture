---
title: "Tenancy Model per Layer and Quotas per Tier"
doc_type: rfc
rfc_id: 1
status: "review"
authors:
  - "Principal architect"
reviewers:
  - "Security engineering"
  - "Platform team"
created: "2026-12-03"
review_until: "2026-12-17"
language: en
---

# Summary {#sec-summary}

This RFC sets which resources each tier shares and which it has to itself, layer by layer, and the quotas each tier gets. It replaces the single shared deployment with pooled stamps for Standard and Business tenants and dedicated-data stamps for Regulated tenants (illustrative tiers).

<!-- standards -->

# Motivation {#sec-motivation}

The tenancy model is the largest single determinant of isolation strength, unit cost, operational effort and onboarding speed, and it is expensive to change after tenant data exists [@mtsaas-handbook-11-7]. About twenty regulated customers have contractual data-location and isolation terms [@mtsaas-handbook-a7], which one shared database cannot meet, while a stack per tenant would not pay for the other 780.

# Proposal and Detailed Design {#sec-proposal}

| Layer | Standard | Business | Regulated |
| :--- | :--- | :--- | :--- |
| Stateless compute | Pooled | Pooled | Pooled within its stamp |
| Case database | Pooled, row-level policies | Pooled, row-level policies | Dedicated, in the contract's region |
| Encryption keys | Per stamp | Per stamp | Per tenant |
| Search index | Pooled, tenant-filtered | Pooled, tenant-filtered | Dedicated |
| Export workers | Pooled pool, separate from the API | Pooled pool | Pool within the stamp |
| Stamp | Pooled stamp | Pooled stamp | Regulated stamp |

: Tenancy per layer and tier {#tbl-tenancy}

A verified application-tenant context comes from the identity token and the tenant registry, and it is carried through requests, events and background jobs [@mtsaas-handbook-a7].

Quotas apply at the identity gateway and on report generation (illustrative values):

| Tier | API requests per second | Concurrent reports |
| :--- | ---: | ---: |
| Standard | 50 | 1 |
| Business | 200 | 3 |
| Regulated | 500 | 3 |

: Quotas per tier {#tbl-quotas}

A request over its quota gets a clear rejection rather than letting the shared resource saturate [@mtsaas-handbook-11-7]. Heavy exports run on a separate worker pool [@mtsaas-handbook-a7].

# Alternatives Considered {#sec-alternatives_considered}

- **Pool everything.** Lowest unit cost, but it cannot meet the regulated customers' data-location and isolation terms.
- **Silo every tenant.** Strongest isolation, but the highest unit cost and hundreds of instances to deploy and upgrade [@mtsaas-handbook-11-7].
- **Bridge, decided per layer and tier (proposed).** Pooled compute everywhere, dedicated data only where contracts require it.

# Drawbacks and Risks {#sec-drawbacks_and_risks}

Pooling keeps the unit cost low, at the price of continuous proof of isolation and more complex single-tenant recovery, which uses point-in-time extraction into a side store [@mtsaas-handbook-a7]. Separate stamps add fleet operations that the Regulated tier's price must cover.

# Migration and Rollout {#sec-migration_and_rollout}

1. Turn on row-level policies in the current database in report-only mode, then enforcing.
2. Move the current deployment behind the identity gateway as the first pooled stamp.
3. Build the first regulated stamp and move regulated tenants one at a time, each move a tested data move.
4. Turn on quotas per tier, starting with the internal ring.

# Security and Privacy {#sec-security_and_privacy}

A query without tenant context fails rather than returning data. Producers declare the tenant of each event and are checked against it. Per-tenant keys on regulated stamps support crypto-shredding at offboarding.

# Open Questions {#sec-open_questions}

- Whether Business tenants may buy a dedicated search index without a full regulated stamp.

# Decision Record {#sec-decision_record}

In review until 17 December 2026; the architecture review board decides then and records the outcome in an ADR. Once accepted, the tenancy per layer is the record the principles ask for, and a store added later needs its row in @tbl-tenancy before it ships.

# References {#sec-references}

The handbook's Appendix A.7 and section 11.7 cited above; the architecture vision and the principles of this case.
