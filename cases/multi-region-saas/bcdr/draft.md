# Business Continuity and Disaster Recovery Plan: Tenant Records Platform

*Recovery tiers per capability, strategies and drill results*

2026-12-04
<a id="sec-scope_and_context"></a>

# Scope and Context

This plan covers the tenant records platform described in its reference architecture: the control plane in the EU primary region, the EU and UK application planes, the EU warm standby, global DNS routing and the isolated backup account. Tenants' own identity providers are dependencies outside the plan; the plan records them but does not recover them.

The platform serves regulated tenants with defined RTO and RPO, tenant isolation and auditability requirements, and its recovery objectives count only when measured rather than asserted [1]. Every objective, period and drill result in this plan is illustrative [2].

The plan is written for three readers: the on-call engineer who runs a recovery, the head of reliability engineering who owns the drills, and tenants' auditors who ask for evidence. It does not cover the product's features or a second cloud provider.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-recovery_clock"></a>

## The recovery clock

Contracts, this plan and the drill records count the same way [2]:

- **RTO** runs from the first alert until the smoke tests have passed and tenants are moved. It includes the time to decide. The first alert fires after three failed checks from outside the provider, 20 seconds apart, and the contract says that this first minute is not counted.
- **RPO** is the age of the newest write that is missing after recovery, counted back from the moment the service stopped.

A drill starts with a simulated alert, and the incident commander decides from the same facts as in a real event. A drill that started at the declaration would hide up to 15 minutes that tenants spend waiting.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

The analysis sets a recovery tier per capability rather than one tier for the platform, because the capabilities differ in write-consistency needs and cost [1].

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| EU records service | Tier 1 | 4h | 1h | 5m | Warm standby |
| Global DNS routing | Tier 1 | 4h | 15m | 0m | Multi-site |
| Tenant management | Tier 2 | 24h | 8h | 1h | Backup and restore |
| UK records service | Tier 2 | 24h | 4h | 15m | Backup and restore |
| Imports and exports | Tier 3 | 72h | 24h | 24h | Backup and restore |

<a id="sec-risk_assessment"></a>

# Risk Assessment

| Threat | Capabilities | Likelihood | Impact | Main control |
| :--- | :--- | :--- | :--- | :--- |
| Loss of the EU primary region | EU records, tenant management | Low | High | Warm standby in the EU secondary region |
| Loss of the UK application plane or its account | UK records | Low | High | Restore from the isolated backups into a clean account in the UK region |
| Loss of the whole UK region | UK records | Low | High | None inside the region; accepted, with a copy outside the region from 2027 |
| Corruption or deletion replicated to the standby | EU records | Medium | High | Immutable backups in a separate account |
| Control plane outage | Tenant management | Medium | Medium | Application plane keeps serving without it |
| Backup credentials compromised with production | All | Low | High | Separate account, credentials and keys |

The risk register carries these threats with their scores, owners and treatments.

<a id="sec-scenarios"></a>

## Scenarios and responses

| Scenario | Detected by | Response | Expected outcome |
| :--- | :--- | :--- | :--- |
| EU primary region lost | Health checks fail across zones; provider status | EU regional failover to the warm standby | EU tenants served within 1 h, losing at most 5 min |
| UK application plane or account lost, region available | Same, in the UK | Rebuild the plane from code in a clean account; restore from the UK vault | UK tenants served within 4 h, losing at most 15 min |
| Whole UK region lost | Provider status; every UK check fails | Wait for the provider; tell tenants the same day; from 2027, offer exports from the copy outside the region | No recovery time promised; an export within 5 working days, records at most 24 h old |
| Ransomware or mass deletion | Integrity alerts; unexpected deletion rates | Isolate production credentials; restore the affected tenants to the last clean point | Data back to the last clean point, which may be older than the RPO; failover would copy the damage |
| Control plane down | Tenant management health check | Restore from backup; tenants keep working | Onboarding and changes resume within 8 h |
| Global DNS misconfiguration | Synthetic checks from outside the provider | Roll back the routing configuration from version control | Routing restored within 15 min |
| Backup account credentials suspected | Access alert on the backup account | Rotate the backup account's credentials and keys; verify backup integrity | Backups trusted again; no restore needed |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

The strategies follow the handbook's recovery spectrum: backup and restore recovers in hours with hours of data loss; a warm standby recovers in minutes with seconds to minutes of loss; active-active approaches zero for both at the highest cost and needs conflict handling for writes in several regions [3].

- **EU records service: warm standby.** A scaled-down API and an asynchronous replica run in the EU secondary region and are promoted on failover. Active-active was rejected for now; the total cost of ownership compares the two.
- **UK records service: backup and restore.** The UK region has no standby. A lost plane is rebuilt in a clean account in the same region. The change log, copied to the UK vault every five minutes, allows a point-in-time restore, which bounds data loss to minutes rather than a day; the reference architecture says how the log is captured and what it leaves out. UK data never leaves the UK, so the loss of the whole region is outside this strategy: the CEO accepted that risk (risk register R-13), and the contract states it.
- **Tenant management: backup and restore.** Its outage does not stop running tenants, since the application plane must keep serving existing tenants when the control plane is unavailable [4]; only onboarding and changes wait. Its configuration store is backed up every hour, which is its RPO.
- **Imports and exports: backup and restore.** Jobs are resubmitted from the queue's source records after recovery.

Replication protects against the loss of a region but also copies corruption and accidental deletion. Only the isolated, immutable backups protect against those [3]. [Figure 1](#fig-db-focus) shows the EU tenant database with both paths: the asynchronous replica in the secondary region, and the daily snapshot and change log in the isolated account.

<a id="fig-db-focus"></a>

![The EU tenant database is written by the EU records API, the EU workers and the onboarding workflow; it replicates asynchronously to the EU replica database in the EU secondary region and sends a daily snapshot and a change log every five minutes to the EU backup vault in the isolated backup account.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: EU tenant database and its copies

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Declaration.** The incident commander declares a regional disaster when the EU primary region cannot serve tenants and the provider gives no recovery time inside the EU records RTO. By then the clock has been running since the first alert ([The recovery clock](#sec-recovery_clock)), so the decision has a deadline of its own.

| Time from first alert | Step |
| :--- | :--- |
| 0 min | On-call engineer acknowledges and opens an incident |
| 10 min | Incident commander joins; checks the provider's status and the scope of the failure |
| 15 min | Decision: wait for the provider, or declare. With no provider recovery time inside the hour, declare |
| 15–55 min | Failover runbook below |
| By 60 min | Recovery announced; RTO and RPO recorded |

The same 15 minutes apply to the loss of the UK plane. A routing error needs no declaration: its RTO is 15 minutes, so the on-call engineer rolls the change back at once.

Waiting for the provider is the default only when the provider names a recovery time inside the objective; the five-hour outage of April 2025 shows why the decision has a deadline [2].

**EU regional failover.** [Figure 2](#fig-failover) shows the procedure, which runs from code: fence the old primary, promote the replica, scale out the standby, run tenant smoke tests, and only then move EU tenants in DNS.

Fencing comes first because a region that looks lost may still be running. If it kept accepting writes after the promotion, two databases would hold different records for the same tenant. The step revokes the old primary's write credentials and closes its edge. If the region does not answer, promotion goes on, and the fence stays pending: the old region gets no traffic until it has been applied and checked.

<a id="fig-failover"></a>

![The on-call engineer blocks writes on the old EU primary, promotes the EU replica database, scales out the EU standby API, runs tenant smoke tests on it, and then points EU tenants to the standby through global DNS, recording the measured RTO and RPO.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: EU regional failover

**Restore from backup.** For UK records, tenant management and imports: rebuild the plane from infrastructure code in a clean account, restore identity configuration, keys and secrets first, then the databases from the latest snapshot and the change log, then the services in dependency order. A restore order that leaves out identity, keys and secrets fails at the first login [3].

| Step, from the first alert | UK restore target | Measured, 7 October 2026 | With keys and secrets automated | With both treatments |
| :--- | ---: | ---: | ---: | ---: |
| Assess and declare | 15 min | 15 min | 15 min | 15 min |
| Rebuild network and accounts from code | 45 min | 50 min | 50 min | 50 min |
| Restore identity configuration, keys and secrets | 30 min | 1 h 40 min, partly by hand | 30 min | 30 min |
| Restore the database to a point in time | 1 h 15 min | 1 h 40 min | 1 h 40 min | 1 h 15 min |
| Deploy services in dependency order | 30 min | 35 min | 35 min | 35 min |
| Tenant smoke tests; move UK tenants in DNS | 30 min | 20 min | 20 min | 20 min |
| Total | 3 h 45 min | 5 h 20 min: failed | 4 h 10 min: would fail | 3 h 45 min |

The manual restoration of keys and secrets is the largest delay, but not the only one: automating it alone would still miss the objective by ten minutes. The second treatment restores the database on a larger instance and applies the change log by several workers, each with its own set of tenants. Both are in the risk register as T-01 with a date [2]. The last two columns are estimates; the February drill will measure them. Even with both, the margin is 15 minutes. If the drill uses it up, the next step is to keep the UK network and accounts built in advance, which would take most of the first 50 minutes away.

**Replay of the change log.** The log holds row changes only. The restore starts from the last snapshot, applies the changes in commit order from just before it, runs each schema migration where the log marks it, and sets every sequence above the highest key in use. The newest heartbeat row in the restored database gives the measured data loss. In a drill, row counts and checksums per table are also compared with production at the same log position.

**Data lost at failover.** After an EU failover, the promoted replica's last replicated position is recorded. Writes after that position are lost. The list of them cannot come from the lost database, so the API sends an audit entry for each write, with the record's identifier and no content, to a log in the EU secondary region by a path separate from replication. UK writes go to such a log in the UK vault of the backup account. The platform compares that log with the promoted database and lists, per tenant, the records to check; the tenant success lead sends each affected tenant its list, so its staff know what to re-enter. Entries from the last second may be missing too, and the message says so.

**Return to normal.** Fail back to the EU primary region in a planned window, after the replica there has caught up, using the same procedure in reverse.

<a id="sec-roles_and_communication"></a>

# Roles and Communication

| Role | Responsibility |
| :--- | :--- |
| Incident commander | Declares the disaster, decides failover and failback |
| On-call engineer | Runs the recovery procedure and records the measured times |
| Tenant success lead | Tells affected tenants, by region, when service stops and resumes |
| Head of reliability engineering | Owns this plan and the drill calendar |
| Chief information security officer | Leads the response when the scenario is an attack |
| Data protection officer | Confirms every restore stays in the tenant's home jurisdiction |

Tenants learn about a failover through the status page and the contact their contract names; regulated tenants also receive the measured RPO, so they know which records to re-enter.

| When | Who | Message |
| :--- | :--- | :--- |
| Within 15 min of the first alert | Status page | Service degraded, investigating |
| At declaration | Tenant success lead to each affected tenant | Failover started, expected recovery time |
| At recovery | Status page and tenant contacts | Service restored; measured RTO |
| Within 24 h | Tenant success lead to regulated tenants | Measured RPO and the list of records in the gap |
| Within 5 working days | Head of reliability engineering | Incident report. Financial tenants report major incidents to their authorities within hours under DORA, so they get the facts known at each step above, not only this report |

<a id="sec-dependencies"></a>

# Dependencies

| Dependency | Used for | If it fails during recovery |
| :--- | :--- | :--- |
| Cloud provider control plane | Promoting the replica, scaling, rebuilding | Failover may stall; the provider's regional independence is assumed |
| Global DNS | Moving tenants | Multi-site DNS with a second provider for health checks |
| Infrastructure code repository and pipeline | Rebuilding a region | A mirror of the repository and pipeline outside the primary region |
| Tenants' identity providers | Tenant logins | Outside the plan; recorded per tenant |

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

Each capability has a drill that measures its recovery time and data loss; backups that have never been restored are unverified recovery plans [3]. The latest results are below.

<a id="tbl-bcdr-tests"></a>**Table 9.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| EU records service | 2026-11-18 | Pass |
| Global DNS routing | 2026-11-18 | Pass |
| Tenant management | 2026-09-23 | Pass |
| UK records service | 2026-10-07 | Fail |
| Imports and exports | 2026-09-23 | Pass |

The UK restore drill failed: rebuilding the plane and restoring the database took longer than the 4-hour objective. The risk register tracks the treatment, and the drill is repeated after it. All times count from the first alert and include the decision.

| Drill | Date | Objective | Measured | Result |
| :--- | :--- | :--- | :--- | :--- |
| EU regional failover, first run | 2026-09-09 | RTO 1 h, RPO 5 min | 58 min (15 to decide, 43 to fail over), 50 s of writes lost | Pass, with 2 min to spare |
| EU regional failover | 2026-11-18 | RTO 1 h, RPO 5 min | 41 min (13 to decide, 28 to fail over), 38 s of writes lost | Pass |
| Global DNS failover | 2026-11-18 | RTO 15 min | 6 min | Pass |
| UK records restore | 2026-10-07 | RTO 4 h, RPO 15 min | 5 h 20 min, 9 min of writes lost | Fail on RTO |
| Tenant management restore | 2026-09-23 | RTO 8 h, RPO 1 h | 3 h 10 min, 22 min lost | Pass |
| Imports and exports restore | 2026-09-23 | RTO 24 h | 4 h | Pass |

The first EU run needed 43 minutes for a runbook planned at 40, because the API scaled out in two steps; the second scaled it at once. The measured figures are illustrative [2]. The next UK restore drill is planned for 2027-02-17, after the treatment.

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every drill, after any incident that invoked it, and when a capability changes tier, region or dependency. The drill records, with measured times, are kept as the evidence auditors ask for.

Tier 1 capabilities are drilled twice a year and the others once [2]. A failed drill is reported to the CTO within a week, with a treatment and a date for the repeat; tenants' auditors receive the failed result with the treatment, not only the passes.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7.4: Control plane and tenant lifecycle*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch11-application-architecture.qmd
