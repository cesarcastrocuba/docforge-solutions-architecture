---
title: "Business Continuity and Disaster Recovery Plan: Tenant Records Platform"
doc_type: bcdr
subtitle: "Recovery tiers per capability, strategies and drill results"
organisation: "Tenant records platform"
version: "1.0.0"
status: Approved
owner: "Head of reliability engineering"
review_date: "2026-12-03"
language: en
date: "2026-12-03"
diagram_style: cloud
data:
  services: "data/services.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of reliability engineering"
  reviewers:
    - "Business continuity committee"
    - "Principal architect"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Head of reliability engineering"
      changes: "First approved version"
---

# Scope and Context {#sec-scope_and_context}

This plan covers the tenant records platform described in its reference architecture: the control plane in the EU primary region, the EU and UK application planes, the EU warm standby, global DNS routing and the isolated backup account. Tenants' own identity providers are dependencies outside the plan; the plan records them but does not recover them.

The platform serves regulated tenants with defined RTO and RPO, tenant isolation and auditability requirements, and its recovery objectives count only when measured rather than asserted [@mrsaas-handbook-a2]. Every objective, period and drill result in this plan is illustrative.

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

The analysis sets a recovery tier per capability rather than one tier for the platform, because the capabilities differ in write-consistency needs and cost [@mrsaas-handbook-a2].

<!-- bcdr-bia -->

# Risk Assessment {#sec-risk_assessment}

| Threat | Capabilities | Likelihood | Impact | Main control |
| :--- | :--- | :--- | :--- | :--- |
| Loss of the EU primary region | EU records, tenant management | Low | High | Warm standby in the EU secondary region |
| Loss of the UK region | UK records | Low | High | Restore from the isolated backups into a rebuilt region |
| Corruption or deletion replicated to the standby | EU records | Medium | High | Immutable backups in a separate account |
| Control plane outage | Tenant management | Medium | Medium | Application plane keeps serving without it |
| Backup credentials compromised with production | All | Low | High | Separate account, credentials and keys |

The risk register carries these threats with their scores, owners and treatments.

# Continuity Strategies {#sec-continuity_strategies}

The strategies follow the handbook's recovery spectrum: backup and restore recovers in hours with hours of data loss; a warm standby recovers in minutes with seconds to minutes of loss; active-active approaches zero for both at the highest cost and needs conflict handling for writes in several regions [@mrsaas-handbook-12-4-2].

- **EU records service: warm standby.** A scaled-down API and an asynchronous replica run in the EU secondary region and are promoted on failover. Active-active was rejected for now; the total cost of ownership compares the two.
- **UK records service: backup and restore.** The UK region has no standby. A regional loss is recovered from the isolated backups into a rebuilt UK region; continuous log backups allow a point-in-time restore, which bounds data loss to minutes rather than a day. UK data never leaves the UK.
- **Tenant management: backup and restore.** Its outage does not stop running tenants, since the application plane must keep serving existing tenants when the control plane is unavailable [@mrsaas-handbook-11-7-4]; only onboarding and changes wait.
- **Imports and exports: backup and restore.** Jobs are resubmitted from the queue's source records after recovery.

Replication protects against the loss of a region but also copies corruption and accidental deletion. Only the isolated, immutable backups protect against those [@mrsaas-handbook-12-4-2]. @fig-db-focus shows the EU tenant database with both paths: the asynchronous replica in the secondary region and the daily backup to the isolated account.

```diagram
type: deployment
id: fig-db-focus
title: "EU tenant database and its copies"
alt: "The EU tenant database is written by the EU records API, the EU workers and the onboarding workflow; it replicates asynchronously to the EU replica database in the EU secondary region and sends a daily snapshot copy to the backup vault in the isolated backup account."
orientation: landscape
spacing: auto
contrast: aa
model: ../model/saas.yaml
view: {focus: eu-db, depth: 1}
```

# Recovery Procedures {#sec-recovery_procedures}

**Declaration.** The incident commander declares a regional disaster when the EU primary region cannot serve tenants and the provider gives no recovery time inside the EU records RTO. The declaration starts the clock that the drill records measure.

**EU regional failover.** @fig-failover shows the procedure, which runs from code: promote the replica, scale out the standby, move EU tenants in DNS, and run tenant smoke tests before announcing recovery.

```diagram
type: sequence
id: fig-failover
title: "EU regional failover"
alt: "The on-call engineer promotes the EU replica database, scales out the EU standby API, points EU tenants to the standby through global DNS and runs tenant smoke tests, recording the measured RTO and RPO."
style: classic
participants:
  - id: oncall
    kind: person
    label: On-call engineer
  - id: dns
    kind: container
    label: Global DNS
  - id: standby
    kind: container
    label: EU standby API
  - id: replica
    kind: container
    label: EU replica database
messages:
  - from: oncall
    to: replica
    label: Promote to primary
  - from: replica
    to: oncall
    label: Promoted, last replicated position
    kind: reply
  - from: oncall
    to: standby
    label: Scale out to full capacity
  - from: standby
    to: oncall
    label: Healthy
    kind: reply
  - from: oncall
    to: dns
    label: Point EU tenants to the standby
  - from: dns
    to: oncall
    label: Routing changed
    kind: reply
  - from: oncall
    to: standby
    label: Run tenant smoke tests
  - from: standby
    to: oncall
    label: Passed, record RTO and RPO
    kind: reply
```

**Restore from backup.** For the UK region, tenant management and imports: rebuild the region from infrastructure code, restore identity configuration, keys and secrets first, then the databases from the latest immutable backup, then the services in dependency order. A restore order that leaves out identity, keys and secrets fails at the first login [@mrsaas-handbook-12-4-2].

**Return to normal.** Fail back to the EU primary region in a planned window, after the replica there has caught up, using the same procedure in reverse.

# Roles and Communication {#sec-roles_and_communication}

| Role | Responsibility |
| :--- | :--- |
| Incident commander | Declares the disaster, decides failover and failback |
| On-call engineer | Runs the recovery procedure and records the measured times |
| Tenant success lead | Tells affected tenants, by region, when service stops and resumes |
| Head of reliability engineering | Owns this plan and the drill calendar |

Tenants learn about a failover through the status page and the contact their contract names; regulated tenants also receive the measured RPO, so they know which records to re-enter.

# Exercising and Testing {#sec-exercising_and_testing}

Each capability has a drill that measures its recovery time and data loss; backups that have never been restored are unverified recovery plans [@mrsaas-handbook-12-4-2]. The latest results are below.

<!-- bcdr-tests -->

The UK restore drill failed: rebuilding the region and restoring the database took longer than the 4-hour objective (illustrative). The risk register tracks the treatment, and the drill is repeated after it.

# Maintenance and Review {#sec-maintenance_and_review}

The plan is reviewed after every drill, after any incident that invoked it, and when a capability changes tier, region or dependency. The drill records, with measured times, are kept as the evidence auditors ask for.
