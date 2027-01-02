# Tenancy Model per Layer and Quotas per Tier
<a id="sec-summary"></a>

# Summary

This RFC sets which resources each tier shares and which it has to itself, layer by layer, and the quotas each tier gets. It replaces the single shared deployment with pooled stamps for Standard and Business tenants and dedicated-data stamps for Regulated tenants (illustrative tiers), and it says how today's 800 tenants get there.

This document follows [IETF RFC structure](https://www.ietf.org/standards/rfcs/), [PEP 1 proposal lifecycle](https://peps.python.org/pep-0001/), [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-motivation"></a>

# Motivation

The tenancy model is the largest single determinant of isolation strength, unit cost, operational effort and onboarding speed, and it is expensive to change after tenant data exists [1]. About twenty regulated customers have contractual data-location and isolation terms [2], which one shared database cannot meet, while a stack per tenant would not pay for the other 780.

Three incidents and losses of the last year show the cost of the current model [3]:

- a year-end export by one Business tenant slowed every tenant for an afternoon, because exports share workers with interactive requests and nothing limits a tenant's share;
- one tenant's accidental deletion could only have been undone by rewinding every tenant's data;
- three regulated deals were lost because the product could not show a dedicated database in the customer's region.

The RFC is written for the engineers who build the change and for the architecture review board, which decides it. The architecture vision gives the business case; this RFC gives the design.

<a id="sec-proposal"></a>

# Proposal and Detailed Design

<a id="tbl-tenancy"></a>**Table 1.** Tenancy per layer and tier

| Layer | Standard | Business | Regulated |
| :--- | :--- | :--- | :--- |
| Stateless compute | Pooled | Pooled | Pooled within its stamp |
| Case database | Pooled, row-level policies | Pooled, row-level policies | Dedicated, in the contract's region |
| Encryption keys | Per stamp | Per stamp | Per tenant |
| Search index | Pooled, tenant-filtered | Pooled, tenant-filtered | Dedicated |
| Export workers | Pooled pool, separate from the API | Pooled pool | Pool within the stamp |
| Stamp | Pooled stamp | Pooled stamp | Regulated stamp |

For a regulated tenant, a dedicated database means a database server of its own. Azure's managed PostgreSQL applies a customer-managed key to a whole server, and only when the server is created [4]. Two tenants on one server would share a key. A regulated stamp therefore runs up to ten database servers.

A verified application-tenant context comes from the identity token and the tenant registry, and it is carried through requests, events and background jobs [2].

<a id="sec-tenant_context"></a>

## Tenant context

| Path | Where the context comes from | How it is enforced |
| :--- | :--- | :--- |
| API request | The identity gateway resolves the token's tenant in the registry and adds a signed tenant header | The service rejects a request without it; every database transaction sets the tenant before its first query |
| Event | The producer stamps the tenant on the envelope | The broker subscription checks the producer is allowed to publish for that tenant |
| Background job | The job record carries the tenant that scheduled it | The worker sets the transaction's tenant from the job, never from its payload |
| Search | The service asks for a short-lived search credential for the request's tenant | The search service itself adds the credential's tenant filter to every query, and refuses a query without a credential |

Row-level policies in the pooled database compare each row with the transaction's tenant. A query that forgot its filter sees only its own tenant's rows, and a query with no tenant set gets an error, for the reason the third detail below gives. This moves isolation from code review to the store, which is what the principles ask for.

Four details decide whether the policies protect anything in PostgreSQL:

- **The application does not own the tables.** The owner of a table bypasses its policies unless the table says `FORCE ROW LEVEL SECURITY`; the design sets it and also gives the application a role that owns nothing and cannot bypass policies.
- **The tenant is set per transaction.** `SET LOCAL` ends with the transaction. A session setting would survive in the connection pool and serve the next tenant.
- **A missing tenant is an error, also on a reused connection.** Reading the setting without a default is not enough. PostgreSQL raises an error only until a connection first uses the setting. After the transaction that set it ends, the setting is an empty string, and a query without a tenant returns no rows, which looks like "no cases". The policies therefore call the function below, which refuses both.
- **The policy also checks writes.** `WITH CHECK` refuses a row written for another tenant. PostgreSQL would apply the read rule to writes if the clause were missing; the design states it, so that a later change to the read rule cannot loosen the write rule.

```sql
CREATE FUNCTION app.current_tenant() RETURNS text
LANGUAGE plpgsql STABLE AS $$
DECLARE t text := current_setting('app.tenant', true);
BEGIN
  IF t IS NULL OR t = '' THEN
    RAISE EXCEPTION 'no tenant set for this transaction';
  END IF;
  RETURN t;
END $$;

CREATE POLICY tenant_rows ON cases
  USING      (tenant_id = (SELECT app.current_tenant()))
  WITH CHECK (tenant_id = (SELECT app.current_tenant()));
```

The `SELECT` around the call lets PostgreSQL run the function once per statement instead of once per row. One test guards the third detail: on one pooled connection, a transaction with a tenant commits, and the next query, without a tenant, has to fail.

<a id="sec-single_tenant_recovery"></a>

## Single-tenant recovery

A pooled tenant is restored by restoring the database to a point in time in a side store, extracting that tenant's rows, and writing them back inside the tenant's own context. A regulated tenant's dedicated database is restored directly. The objectives are illustrative [3]: RTO 4 h and RPO 15 min pooled; RTO 1 h and RPO 5 min regulated. A quarterly restore of one tenant measures both. The extraction tool reads one tenant's rows, in every table that holds tenant data, and writes them somewhere else under policies. The same tool moves a tenant to another stamp and produces the export at offboarding.

<a id="sec-offboarding"></a>

## Offboarding

| Tier | What is deleted | When the data is gone |
| :--- | :--- | :--- |
| Standard, Business | The tenant's rows, search documents and files, by the table list the extraction tool uses | When the last backup that holds them expires, 35 days later |
| Regulated | The tenant's database and index, then its keys | The database at once, its backups after 35 days, and any copy that was missed when the key can no longer be recovered, 90 days after its deletion |

A pooled tenant shares its stamp's key with up to 200 others, so destroying a key cannot delete one tenant. A deleted key is not gone at once either: the managed database asks for a key vault that keeps deleted keys recoverable, so that nobody can destroy the data by mistake [4]. The deletion certificate therefore states two dates for a regulated tenant, the expiry of the last backup and the final loss of the key, and one date for a pooled tenant.

<a id="sec-stamps_and_rings"></a>

## Stamps and rings

A pooled stamp is load-tested to 250 tenants and filled to 200; a regulated stamp holds up to 10 [3]. Releases go ring by ring: the internal stamp, one pooled stamp, the other pooled stamps, then the regulated stamps, with a day's watch between rings.

A stamp is created from code in about ten working days. The head of platform orders the next one before the last is full, by a rule for each kind [3]:

| Kind | Places after the moves | The next stamp is ordered when | Region |
| :--- | :--- | :--- | :--- |
| Pooled | About 20: four stamps filled to 200 have 800 places for today's 780 tenants | Fewer than 20 places are left, which the tenants signed during 2027 are likely to cause before the split ends | West Europe |
| Regulated | None: two stamps of 10 hold the 20 tenants of today | A regulated contract enters negotiation. The contract allows 20 working days for onboarding, twice what the stamp needs | The one the contract names |

A full regulated stamp costs about EUR 90,000 a year to run: about EUR 30,000 for what its tenants share and about EUR 6,000 for each of ten database servers. A regulated tenant pays about EUR 500,000 a year on average, so the first tenant on a new stamp covers it [3]. Business tenants that move up to Regulated count as new regulated contracts.

Quotas apply at the identity gateway and on report generation (illustrative values):

<a id="tbl-quotas"></a>**Table 5.** Quotas per tier

| Tier | API requests per second | Concurrent reports |
| :--- | ---: | ---: |
| Standard | 50 | 1 |
| Business | 200 | 3 |
| Regulated | 500 | 3 |

A request over its quota gets a clear rejection rather than letting the shared resource saturate [1]. Heavy exports run on a separate worker pool [2].

<a id="sec-alternatives_considered"></a>

# Alternatives Considered

- **Pool everything.** Lowest unit cost, but it cannot meet the regulated customers' data-location and isolation terms.
- **Silo every tenant.** Strongest isolation, but the highest unit cost and hundreds of instances to deploy and upgrade [1].
- **Schema per tenant in one database.** Better separation than a column, but 800 schemas make every migration 800 migrations, and it still cannot place a regulated tenant's data in another region.
- **Bridge, decided per layer and tier (proposed).** Pooled compute everywhere, dedicated data only where contracts require it.

| Option | Meets regulated terms | Unit cost | Operations | Single-tenant restore |
| :--- | :--- | :--- | :--- | :--- |
| Pool everything | No | Lowest | One deployment | Extraction only |
| Silo every tenant | Yes | Highest | About 800 deployments | Direct |
| Schema per tenant | Location no; isolation partly | Low | 800 schemas per migration | Per schema |
| Bridge per layer and tier | Yes | Low for 780, high for 20 | Several stamps | Extraction for pooled, direct for regulated |

<a id="sec-drawbacks_and_risks"></a>

# Drawbacks and Risks

Pooling keeps the unit cost low, at the price of continuous proof of isolation and more complex single-tenant recovery, which uses point-in-time extraction into a side store [2]. Separate stamps add fleet operations that the Regulated tier's price must cover.

- **Row-level policies cost performance.** Every query gains a predicate; the load test of a pooled stamp must show the API's response time is kept.
- **Extraction restore is slower and harder.** It needs a side store and a tested extraction for every table that holds tenant data; a table added without it breaks the restore.
- **The database trusts the application to name the tenant.** Any code that can run its own SQL can also change the setting. The policies catch a forgotten filter, not an injected statement, so parameterised queries and the yearly penetration test stay necessary.
- **Two kinds of stamps double some work.** Releases, monitoring and capacity planning run for both; the rings keep them on one release.
- **About 605 tenants have to move.** Each move is a data migration. The regulated ones are planned one by one; the pooled ones go in batches, at night in the tenant's time zone.
- **The current stamp stays over its tested size until the split ends.** The quotas come before the moves, and the split is the exit measure of the vision's third phase.

<a id="sec-migration_and_rollout"></a>

# Migration and Rollout

The current database holds about 800 tenants, and a pooled stamp is tested to 250. The rollout therefore protects the current deployment first and then splits it.

1. Turn on row-level policies in the current database. PostgreSQL cannot run a policy in a report-only mode, so a week of sampled production queries is replayed against a restored copy with the policies on. The queries that fail or return fewer rows are the ones to fix.
2. Move the current deployment behind the identity gateway as the first pooled stamp, and turn on quotas per tier, starting with the internal tenants.
3. Build the tool that moves one tenant. Build the regulated stamps and move the 20 regulated tenants one at a time.
4. Create three new pooled stamps. New tenants start there; about 585 tenants move in batches of 5, 20 and then 50, which leaves about 195 on each stamp.

| Step | Done when | Rollback |
| :--- | :--- | :--- |
| Replay on a restored copy | A week of sampled queries gives the same results with the policies on | None needed: production is not touched |
| Policies on in production | Cross-tenant tests pass on every path; a query without a tenant fails on a reused connection; response times kept | Disable the policies table by table; the code's own filters stay in place |
| Gateway in front of the current deployment | All traffic through it for a week | Route around the gateway |
| Quotas enforcing | Internal tenants for a week, then every tier; the gateway first counts what it would reject | Back to counting only |
| First regulated stamp, first tenant moved | Tenant's data verified; its restore drill passed | Tenant moved back; the source is kept until verified |
| Pooled tenants split over four stamps | No stamp above 200 tenants | A batch moves back; its source rows are kept for 14 days |

A move stops the tenant's writes for minutes: the tool copies the rows while the tenant works, then stops writes, copies the changes, compares counts and checksums per table, and changes the tenant's stamp in the registry.

<a id="sec-security_and_privacy"></a>

# Security and Privacy

A query without tenant context gets an error, never data. Producers declare the tenant of each event and are checked against it. Per-tenant keys on regulated stamps let offboarding make every remaining copy of a tenant's data unreadable by destroying its keys.

Cross-tenant tests run in every build through each path in the tenant context table: a request, an event, a job and a search for tenant A must never return tenant B's data. A penetration test each year targets isolation. The tenant registry is the most sensitive store: it maps identities to tenants, so its changes are made only by the control plane and audited.

<a id="sec-open_questions"></a>

# Open Questions

- Whether Business tenants may buy a dedicated search index without a full regulated stamp.
- Who decides when a stamp is full. The table in [Stamps and rings](#sec-stamps_and_rings) proposes the head of platform, on the load test; finance would decide on the cost.
- Whether regulated tenants may choose their release ring.

<a id="sec-decision_record"></a>

# Decision Record

In review until 17 December 2026; the architecture review board decides then and records the outcome in an ADR. Once accepted, the tenancy per layer is the record the principles ask for, and a store added later needs its row in [Table 1](#tbl-tenancy) before it ships.

<a id="sec-references"></a>

# Related Documents

The architecture vision gives the business case and the phases, the principles give the rules this design is reviewed against, and the application portfolio says which applications change.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7: Multi-tenant architecture*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.7: Multi-tenant SaaS, end-to-end design*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
3. DocForge solutions architecture examples (2026). *Multi-tenant SaaS case: illustrative assumptions (cases/multi-tenant-saas/assumptions.yaml)*.
4. Microsoft (2026). *Azure Database for PostgreSQL: Data encryption at rest, customer-managed key requirements*. https://learn.microsoft.com/en-us/azure/postgresql/security/security-data-encryption
