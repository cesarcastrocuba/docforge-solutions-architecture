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

Three incidents and losses of the last year show the cost of the current model [@mtsaas-assumptions]:

- a year-end export by one Business tenant slowed every tenant for an afternoon, because exports share workers with interactive requests and nothing limits a tenant's share;
- one tenant's accidental deletion could only have been undone by rewinding every tenant's data;
- three regulated deals were lost because the product could not show a dedicated database in the customer's region.

The RFC is written for the engineers who build the change and for the architecture review board, which decides it. The architecture vision gives the business case; this RFC gives the design.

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

## Tenant context {#sec-tenant_context}

| Path | Where the context comes from | How it is enforced |
| :--- | :--- | :--- |
| API request | The identity gateway resolves the token's tenant in the registry and adds a signed tenant header | The service rejects a request without it; the database session sets the tenant before any query |
| Event | The producer stamps the tenant on the envelope | The broker subscription checks the producer is allowed to publish for that tenant |
| Background job | The job record carries the tenant that scheduled it | The worker sets the database session's tenant from the job, never from its payload |
| Search | Every query carries the tenant filter added by the search client library | A query without a filter is refused by the library |

Row-level policies in the pooled database read the session's tenant, so a query that forgot its filter returns nothing instead of every tenant's rows. This moves isolation from code review to the store, which is what the principles ask for.

## Single-tenant recovery {#sec-single_tenant_recovery}

A pooled tenant is restored by restoring the database to a point in time in a side store, extracting that tenant's rows, and writing them back inside the tenant's own context. A regulated tenant's dedicated database is restored directly. The objectives are illustrative [@mtsaas-assumptions]: RTO 4 h and RPO 15 min pooled; RTO 1 h and RPO 5 min regulated. A quarterly restore of one tenant measures both.

## Stamps and rings {#sec-stamps_and_rings}

A pooled stamp is load-tested to 250 tenants and filled to 200; a regulated stamp holds up to 10 [@mtsaas-assumptions]. A new stamp is created from code when the open stamps reach their fill level. Releases go ring by ring: the internal stamp, one pooled stamp, the other pooled stamps, then the regulated stamps, with a day's watch between rings.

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
- **Schema per tenant in one database.** Better separation than a column, but 800 schemas make every migration 800 migrations, and it still cannot place a regulated tenant's data in another region.
- **Bridge, decided per layer and tier (proposed).** Pooled compute everywhere, dedicated data only where contracts require it.

| Option | Meets regulated terms | Unit cost | Operations | Single-tenant restore |
| :--- | :--- | :--- | :--- | :--- |
| Pool everything | No | Lowest | One deployment | Extraction only |
| Silo every tenant | Yes | Highest | About 800 deployments | Direct |
| Schema per tenant | Location no; isolation partly | Low | 800 schemas per migration | Per schema |
| Bridge per layer and tier | Yes | Low for 780, high for 20 | Several stamps | Extraction for pooled, direct for regulated |

# Drawbacks and Risks {#sec-drawbacks_and_risks}

Pooling keeps the unit cost low, at the price of continuous proof of isolation and more complex single-tenant recovery, which uses point-in-time extraction into a side store [@mtsaas-handbook-a7]. Separate stamps add fleet operations that the Regulated tier's price must cover.

- **Row-level policies cost performance.** Every query gains a predicate; the load test of a pooled stamp must show the API's response time is kept.
- **Extraction restore is slower and harder.** It needs a side store and a tested extraction for every table that holds tenant data; a table added without it breaks the restore.
- **Two kinds of stamps double some work.** Releases, monitoring and capacity planning run for both; the rings keep them on one release.
- **Moving a regulated tenant is a data migration.** Each one is planned and tested on its own.

# Migration and Rollout {#sec-migration_and_rollout}

1. Turn on row-level policies in the current database in report-only mode, then enforcing.
2. Move the current deployment behind the identity gateway as the first pooled stamp.
3. Build the first regulated stamp and move regulated tenants one at a time, each move a tested data move.
4. Turn on quotas per tier, starting with the internal ring.

| Step | Done when | Rollback |
| :--- | :--- | :--- |
| Row-level policies in report-only mode | Two weeks with no unexpected cross-tenant query logged | Turn reporting off |
| Policies enforcing | Cross-tenant tests pass on every path | Back to report-only |
| Gateway in front of the current deployment | All traffic through it for a week | Route around the gateway |
| First regulated stamp, first tenant moved | Tenant's data verified; its restore drill passed | Tenant moved back; the source is kept until verified |
| Quotas enforcing | Internal ring for a week, then every ring | Quotas back to report-only |

# Security and Privacy {#sec-security_and_privacy}

A query without tenant context fails rather than returning data. Producers declare the tenant of each event and are checked against it. Per-tenant keys on regulated stamps support crypto-shredding at offboarding.

Cross-tenant tests run in every build through each path in the tenant context table: a request, an event, a job and a search for tenant A must never return tenant B's data. A penetration test each year targets isolation. The tenant registry is the most sensitive store: it maps identities to tenants, so its changes are made only by the control plane and audited.

# Open Questions {#sec-open_questions}

- Whether Business tenants may buy a dedicated search index without a full regulated stamp.
- Whether a stamp's fill level is a technical decision or a cost decision, and who makes it.
- Whether regulated tenants may choose their release ring.

# Decision Record {#sec-decision_record}

In review until 17 December 2026; the architecture review board decides then and records the outcome in an ADR. Once accepted, the tenancy per layer is the record the principles ask for, and a store added later needs its row in @tbl-tenancy before it ships.

# References {#sec-references}

The handbook's Appendix A.7 and section 11.7 cited above; the architecture vision and the principles of this case.
