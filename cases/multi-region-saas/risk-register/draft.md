# Risk Register: Multi-Region Tenant Records Platform

*Risks, assumptions, issues, dependencies and technical debt of the recovery design*

2026-12-04
<a id="sec-context_and_scope"></a>

# Context and Scope

The register covers the recovery and tenancy design of the tenant records platform: the regional application planes, the control plane, the EU warm standby, global DNS routing and the isolated backups. It records what could stop the platform from meeting the recovery objectives in its BCDR plan, which serves regulated tenants with defined RTO and RPO [1]. Commercial and product risks are out of scope.

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Risks and technical debt are scored on two dimensions from 1 to 5. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without tenants noticing, to 5, a missed recovery objective for a regulated tenant. The score is their product; DocForge's bands are high from 15, medium from 6 to 14 and low up to 5. Assumptions, issues and dependencies are not scored; they carry an owner, a due date and a status.

A high risk is accepted only with a named owner and a treatment. Every score is a judgement for this example, not a measurement.

Appetite, agreed with the CTO: the platform accepts no risk to isolation or residency above low once treated, because a single breach ends a regulated tenant's contract; recovery risks may stay medium while a drill shows the objective is met [2]. R-13 has no drill that could show it, so the CEO accepted it in person.

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 1.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 7 | 6 | 1 | 14 |
| Assumption | 4 | 0 | 0 | 4 |
| Issue | 0 | 1 | 0 | 1 |
| Dependency | 2 | 0 | 0 | 2 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **14** | **7** | **1** | **22** |

<a id="tbl-risk-summary-band"></a>**Table 2.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 1 | 0 | 1 |
| Medium | 7 | 5 | 1 | 13 |
| Low | 1 | 0 | 0 | 1 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **8** | **6** | **1** | **15** |

<a id="tbl-raid-assumptions"></a>**Table 3.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | Provider regions fail independently | Principal architect | 2027-06-30 | Open |
| A-02 | Tenants accept the published RPO | Tenant success lead | 2027-03-31 | Open |
| A-03 | Backups in a separate account are out of reach | Security engineering lead | 2027-01-31 | Open |
| A-04 | The UK region rebuild fits the provider's capacity | Head of reliability engineering | 2027-03-31 | Open |

<a id="tbl-raid-issues"></a>**Table 4.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | UK restore drill exceeded its RTO | Head of reliability engineering | 2027-02-28 | In progress |

<a id="tbl-raid-dependencies"></a>**Table 5.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Tenant identity providers | Tenant success lead | 2027-03-31 | Open |
| D-02 | Second health-check provider for DNS | Platform team lead | 2027-01-31 | Open |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-matrix"></a>**Table 6.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | T-01 | — | — |
| 3 | — | — | R-06, R-12 | R-04, R-08, R-09 | R-03 |
| 2 | — | — | — | R-11 | R-01, R-02, R-05, R-07, R-10, R-14 |
| 1 | — | — | — | — | R-13 |

<a id="tbl-risk-register"></a>**Table 7.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-03 | Corruption replicated to the standby | 15 | High |
| R-04 | Control plane outage stops tenants | 12 | Medium |
| R-08 | A copy of the data leaves its home jurisdiction | 12 | Medium |
| R-09 | The failover code drifts from production | 12 | Medium |
| T-01 | Manual and slow steps in the UK rebuild | 12 | Medium |
| R-01 | Loss of the EU primary region | 10 | Medium |
| R-02 | Loss of the UK application plane | 10 | Medium |
| R-05 | Backup credentials compromised with production | 10 | Medium |
| R-07 | One tenant reads another tenant's records | 10 | Medium |
| R-10 | Encryption keys unavailable in the recovery region | 10 | Medium |
| R-14 | The change log misses changes unnoticed | 10 | Medium |
| R-06 | Multi-region writes if active-active is chosen | 9 | Medium |
| R-12 | Drills crowd out the platform team | 9 | Medium |
| R-11 | Provider control plane impaired during a regional outage | 8 | Medium |
| R-13 | Loss of the whole UK region | 5 | Low |

<a id="tbl-risk-treatment"></a>**Table 8.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-03 | Reduce | Data team lead | 2027-01-31 | In progress |
| R-04 | Reduce | Platform team lead | 2027-01-15 | In progress |
| R-08 | Reduce | Data protection officer | 2027-02-28 | Open |
| R-09 | Reduce | Head of reliability engineering | 2027-03-31 | Open |
| T-01 | Reduce | Platform team lead | 2027-02-28 | Open |
| R-01 | Reduce | Head of reliability engineering | 2027-03-31 | In progress |
| R-02 | Reduce | Head of reliability engineering | 2027-02-28 | Open |
| R-05 | Avoid | Security engineering lead | 2026-08-31 | Closed |
| R-07 | Reduce | Principal architect | 2027-03-31 | In progress |
| R-10 | Reduce | Security engineering lead | 2027-01-31 | In progress |
| R-14 | Reduce | Data team lead | 2027-02-28 | In progress |
| R-06 | Retain | Principal architect | 2027-06-30 | Open |
| R-12 | Reduce | Head of reliability engineering | 2027-01-31 | Open |
| R-11 | Retain | Principal architect | 2027-06-30 | Open |
| R-13 | Retain | Chief executive officer | 2027-03-31 | Open |

Each risk is written as cause, event and consequence, so the treatment aims at the cause and the trigger watches for the event.

| Category | Risks |
| :--- | :--- |
| Regional loss | R-01, R-02, R-10, R-11, R-13 |
| Data integrity | R-03, R-05, R-14 |
| Tenancy and residency | R-07, R-08 |
| Control plane | R-04 |
| Operability | R-09, R-12 |
| Design choice | R-06 |

The risks follow the threats in the BCDR plan and the trade-off in the reference architecture: active-active improves regional continuity but complicates writes, identity, replication and failover [1].

<a id="sec-assumptions"></a>

# Assumptions

- **A-01** The two EU regions fail independently. If they do not, the warm standby protects nothing and EU records fall back to backup and restore.
- **A-02** Regulated tenants accept the published RPO for EU records. If not, the EU records tier moves towards active-active, at the cost the TCO shows.
- **A-03** The backup account's credentials, keys and roles cannot be reached from production. A yearly access review and an attempted deletion from production in a test check it.
- **A-04** The provider has capacity in the UK region for a second UK plane during an incident. If it does not, the UK restore cannot meet any RTO, and capacity reservation becomes a treatment.

<a id="sec-issues"></a>

# Issues

- **I-01** The last UK restore drill took longer than the UK records RTO. The treatment automates the remaining manual steps and speeds up the database restore (T-01), because automation alone would leave the drill at 4 hours 10 minutes, and repeats the drill.

<a id="sec-dependencies"></a>

# Dependencies

- **D-01** Tenants sign in through their own identity providers. The platform cannot recover them, so the BCDR plan lists them and tenant contracts state the shared responsibility.
- **D-02** DNS failover relies on health checks from outside the cloud provider, so a provider-wide fault cannot hide a regional loss.

<a id="sec-technical_debt"></a>

# Technical Debt

- **T-01** Part of the UK rebuild is run by hand, and the database restore runs on a standard instance. The first lets the plane drift from its code, which is what the handbook's provisioning with infrastructure as code avoids [1].

<a id="sec-treatment_plan"></a>

# Treatment Plan

| Item | Treatment | Effectiveness measure |
| :--- | :--- | :--- |
| R-01 | Regional failover drill after every significant change | Measured RTO and RPO inside the EU objective |
| R-02, I-01, T-01 | Automate keys and secrets; restore the database on a larger instance; repeat the drill | Measured restore inside the UK objective |
| R-03 | Immutable backups and a restore test of a single tenant | A tenant restored from backup to a chosen point |
| R-04 | Test that stops the control plane under tenant traffic | No tenant request fails during the test |
| R-05 | Separate backup account, credentials and keys | Production credentials cannot read or delete backups |
| R-06 | Retained; reviewed if tenants ask for a shorter RPO | Decision recorded with the TCO |
| R-07 | Tenant filter enforced in the data access layer; a cross-tenant test in every build | Zero cross-tenant reads in the build test and in a yearly penetration test |
| R-08 | Inventory every place data is copied (logs, traces, exports); keep each in the tenant's home jurisdiction | Inventory signed by the data protection officer; no UK record found in EU services |
| R-09 | Run the failover in the staging estate after every significant change; full drill twice a year | Staging failover passes after each change |
| R-10 | Replicate encryption keys to the EU secondary region and to the backup account | A restore reads data with no access to the primary region |
| R-11 | Retained; the provider's regional independence is assumed (A-01) | Reviewed after any provider-wide incident |
| R-12 | Drill calendar agreed with the CTO; drills are planned work, not spare time | No drill slips more than one month |
| R-13 | Retained by the CEO; a daily copy with a UK storage provider outside the region; contract wording that names the case | One tenant's export produced from the copy within 5 working days |
| R-14 | Heartbeat row and lag alert; a migration in every restore drill; row counts and checksums compared | A drill restores a day with a schema change, with no difference from production |

Triggers and residual scores, once the treatments are done:

| Item | Trigger | Residual |
| :--- | :--- | :--- |
| R-01 | A failover drill outside the EU objective | 1 × 5 = 5 |
| R-02 | The repeated UK drill outside 4 hours | 1 × 5 = 5 |
| R-03 | A restore of a single tenant fails or takes more than a day | 2 × 4 = 8 |
| R-04 | A tenant request fails while tenant management is stopped | 1 × 4 = 4 |
| R-06 | A tenant tier asks for a recovery point below five minutes | 3 × 3 = 9, retained |
| R-07 | A cross-tenant test fails | 1 × 5 = 5 |
| R-08 | A UK record found in an EU service | 1 × 4 = 4 |
| R-09 | A staging failover fails | 2 × 3 = 6 |
| R-10 | A restore cannot decrypt without the primary region | 1 × 5 = 5 |
| R-11 | An incident that affects the provider's control plane in several regions | 2 × 4 = 8, retained |
| R-12 | A drill slips more than one month | 2 × 2 = 4 |
| R-13 | The provider announces a second UK region | 1 × 4 = 4 |
| R-14 | The newest heartbeat row in a vault is more than 10 minutes old | 1 × 5 = 5 |

R-05 is closed: the backup account has its own credentials and keys, and an attempt to delete a backup with production credentials was refused in August.

The measures follow the handbook's evidence: a restore exercise with measured duration and data loss, and an isolated backup copy with an immutability or retention control [3].

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The principal architect reviews the register after every drill and every incident that touches recovery, and reports high risks to the chief technology officer. An item closes only with the evidence named in its effectiveness measure.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd
