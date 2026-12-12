# Business Continuity and Disaster Recovery Plan: Tenant Records Platform

*Recovery tiers per capability, strategies and drill results*

2026-12-03
<a id="sec-scope_and_context"></a>

# Scope and Context

This plan covers the tenant records platform described in its reference architecture: the control plane in the EU primary region, the EU and UK application planes, the EU warm standby, global DNS routing and the isolated backup account. Tenants' own identity providers are dependencies outside the plan; the plan records them but does not recover them.

The platform serves regulated tenants with defined RTO and RPO, tenant isolation and auditability requirements, and its recovery objectives count only when measured rather than asserted [1]. Every objective, period and drill result in this plan is illustrative.

The plan is written for three readers: the on-call engineer who runs a recovery, the head of reliability engineering who owns the drills, and tenants' auditors who ask for evidence. It does not cover the product's features or a second cloud provider.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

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
| Loss of the UK region | UK records | Low | High | Restore from the isolated backups into a rebuilt region |
| Corruption or deletion replicated to the standby | EU records | Medium | High | Immutable backups in a separate account |
| Control plane outage | Tenant management | Medium | Medium | Application plane keeps serving without it |
| Backup credentials compromised with production | All | Low | High | Separate account, credentials and keys |

The risk register carries these threats with their scores, owners and treatments.

<a id="sec-scenarios"></a>

## Scenarios and responses

| Scenario | Detected by | Response | Expected outcome |
| :--- | :--- | :--- | :--- |
| EU primary region lost | Health checks fail across zones; provider status | EU regional failover to the warm standby | EU tenants served within 1 h, losing at most 5 min |
| UK region lost | Same, in the UK | Rebuild the UK region from code; restore from the isolated backup | UK tenants served within 4 h, losing at most 15 min |
| Ransomware or mass deletion | Integrity alerts; unexpected deletion rates | Isolate production credentials; restore the affected tenants from the last clean backup | Data back to the last clean point; failover would copy the damage |
| Control plane down | Tenant management health check | Restore from backup; tenants keep working | Onboarding and changes resume within 8 h |
| Global DNS misconfiguration | Synthetic checks from outside the provider | Roll back the routing configuration from version control | Routing restored within 15 min |
| Backup account credentials suspected | Access alert on the backup account | Rotate the backup account's credentials and keys; verify backup integrity | Backups trusted again; no restore needed |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

The strategies follow the handbook's recovery spectrum: backup and restore recovers in hours with hours of data loss; a warm standby recovers in minutes with seconds to minutes of loss; active-active approaches zero for both at the highest cost and needs conflict handling for writes in several regions [2].

- **EU records service: warm standby.** A scaled-down API and an asynchronous replica run in the EU secondary region and are promoted on failover. Active-active was rejected for now; the total cost of ownership compares the two.
- **UK records service: backup and restore.** The UK region has no standby. A regional loss is recovered from the isolated backups into a rebuilt UK region; continuous log backups allow a point-in-time restore, which bounds data loss to minutes rather than a day. UK data never leaves the UK.
- **Tenant management: backup and restore.** Its outage does not stop running tenants, since the application plane must keep serving existing tenants when the control plane is unavailable [3]; only onboarding and changes wait.
- **Imports and exports: backup and restore.** Jobs are resubmitted from the queue's source records after recovery.

Replication protects against the loss of a region but also copies corruption and accidental deletion. Only the isolated, immutable backups protect against those [2]. [Figure 1](#fig-db-focus) shows the EU tenant database with both paths: the asynchronous replica in the secondary region and the daily backup to the isolated account.

<a id="fig-db-focus"></a>

![The EU tenant database is written by the EU records API, the EU workers and the onboarding workflow; it replicates asynchronously to the EU replica database in the EU secondary region and sends a daily snapshot copy to the backup vault in the isolated backup account.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: EU tenant database and its copies

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Declaration.** The incident commander declares a regional disaster when the EU primary region cannot serve tenants and the provider gives no recovery time inside the EU records RTO. The declaration starts the clock that the drill records measure.

| Time from first alert | Step |
| :--- | :--- |
| 0 min | On-call engineer acknowledges and opens an incident |
| 10 min | Incident commander joins; checks the provider's status and the scope of the failure |
| 15 min | Decision: wait for the provider, or declare. With no provider recovery time inside the hour, declare |
| 15–55 min | Failover runbook below |
| 60 min | Recovery announced; RTO and RPO recorded |

Waiting for the provider is the default only when the provider names a recovery time inside the objective; last spring's five-hour outage shows why the decision has a deadline [4].

**EU regional failover.** [Figure 2](#fig-failover) shows the procedure, which runs from code: promote the replica, scale out the standby, move EU tenants in DNS, and run tenant smoke tests before announcing recovery.

<a id="fig-failover"></a>

![The on-call engineer promotes the EU replica database, scales out the EU standby API, points EU tenants to the standby through global DNS and runs tenant smoke tests, recording the measured RTO and RPO.](draft_files/diagram-2.svg)

Figure 2. Sequence diagram: EU regional failover

**Restore from backup.** For the UK region, tenant management and imports: rebuild the region from infrastructure code, restore identity configuration, keys and secrets first, then the databases from the latest immutable backup, then the services in dependency order. A restore order that leaves out identity, keys and secrets fails at the first login [2].

| Step | UK restore target | Measured in the last drill |
| :--- | :--- | :--- |
| Rebuild network and accounts from code | 45 min | 50 min |
| Restore identity configuration, keys and secrets | 30 min | 1 h 40 min, partly by hand |
| Restore the database to a point in time | 1 h 30 min | 1 h 55 min |
| Deploy services in dependency order | 30 min | 35 min |
| Tenant smoke tests; move UK tenants in DNS | 30 min | 20 min |
| Total | 3 h 45 min | 5 h 20 min: failed |

The step that failed the drill is the manual restoration of keys and secrets; the risk register records it as debt with a dated treatment [4].

**Data lost at failover.** After an EU failover, the promoted replica's last replicated position is recorded. Writes after that position are lost; the platform lists, per tenant, the records whose last change falls in the gap, and the tenant success lead sends each affected tenant its list, so its staff know what to re-enter.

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
| Within 5 working days | Head of reliability engineering | Incident report, for tenants' DORA incident reporting |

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

Each capability has a drill that measures its recovery time and data loss; backups that have never been restored are unverified recovery plans [2]. The latest results are below.

<a id="tbl-bcdr-tests"></a>**Table 9.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| EU records service | 2026-11-18 | Pass |
| Global DNS routing | 2026-11-18 | Pass |
| Tenant management | 2026-09-23 | Pass |
| UK records service | 2026-10-07 | Fail |
| Imports and exports | 2026-09-23 | Pass |

The UK restore drill failed: rebuilding the region and restoring the database took longer than the 4-hour objective (illustrative). The risk register tracks the treatment, and the drill is repeated after it.

| Drill | Date | Objective | Measured | Result |
| :--- | :--- | :--- | :--- | :--- |
| EU regional failover | 2026-11-18 | RTO 1 h, RPO 5 min | 41 min, 38 s of writes lost | Pass |
| Global DNS failover | 2026-11-18 | RTO 15 min | 6 min | Pass |
| UK region restore | 2026-10-07 | RTO 4 h, RPO 15 min | 5 h 20 min, 9 min of writes lost | Fail on RTO |
| Tenant management restore | 2026-09-23 | RTO 8 h, RPO 1 h | 3 h 10 min, 22 min lost | Pass |
| Imports and exports restore | 2026-09-23 | RTO 24 h | 4 h | Pass |

The measured figures are illustrative [4]. The next UK restore drill is planned for 2027-02-17, after the treatment.

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The plan is reviewed after every drill, after any incident that invoked it, and when a capability changes tier, region or dependency. The drill records, with measured times, are kept as the evidence auditors ask for.

Tier 1 capabilities are drilled twice a year and the others once [4]. A failed drill is reported to the CTO within a week, with a treatment and a date for the repeat; tenants' auditors receive the failed result with the treatment, not only the passes.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 11.7.4: Control plane and tenant lifecycle*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch11-application-architecture.qmd
4. DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.
