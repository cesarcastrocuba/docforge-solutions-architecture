# Cloud-to-cloud migration of a claims service

This is the brief the client hands to the solutions architect in October 2026. The handbook gives
the method (Sections 18.1 and 18.2); the scenario and every figure are illustrative
and listed in `assumptions.yaml`. Figures added for this brief are marked
*(assumed)*.

## 1. Client and background

Norvane Insurance Group is a European property and casualty insurer formed in June
2025 by the merger of two insurers *(assumed)*. Together they hold about
1.4 million policies in four countries and handle about 210,000 claims a year
*(assumed)*. The larger partner ran its systems on Azure West Europe; the smaller
one, whose claims platform the group kept because it was newer, ran on AWS in
Ireland (eu-west-1).

Since the merger the group has moved finance, policy administration and its data
platform onto Azure. The claims service is the last large service on AWS. It is
used every day by about 400 claims handlers and by the customer portal, where
customers file and follow claims *(assumed)*.

The group IT organisation has a cloud platform team that runs the Azure landing
zone, a claims product team of nine engineers, and a central security and risk
function that reports to the chief risk officer *(assumed)*.

## 2. Business context and drivers

- **One cloud, one operating model.** Two clouds mean two sets of skills, two
  security baselines, two landing zones, two monitoring stacks and two support
  contracts. The board approved consolidation on Azure as part of the merger
  integration programme.
- **Regulation.** As a financial entity, Norvane must hold an exit strategy for
  every ICT service that supports a critical or important function (DORA,
  Regulation (EU) 2022/2554, Article 28(8)). Claims handling is such a function. The current AWS setup has
  no tested exit plan, which internal audit raised as a finding *(assumed)*.
- **Contract timing.** The AWS enterprise agreement inherited from the smaller
  insurer renews in July 2027 *(assumed)*; the move should finish before a
  renewal locks in another term. The Data Act (Regulation (EU) 2023/2854, Article 29)
  also helps: from 12 January 2027 a provider may no longer charge a customer for
  switching, so the bulk copies start after that date. They are made under a
  switching request. Data sent while both clouds run in parallel may still be charged at cost (Article 34).
- **Not savings.** Run cost on Azure is lower, but the move costs more than it
  saves within five years. The business case is consolidation and compliance,
  and the board wants that said plainly.

## 3. Current state

| Workload | Today on AWS eu-west-1 | Notes |
| --- | --- | --- |
| Web front end | Virtual machines behind a load balancer | Stateless; serves handlers and the customer portal |
| Claims API | Virtual machines | Latency-sensitive to the database: several queries per request |
| Claims database | PostgreSQL, about 600 GB | The system of record for claims |
| Document store | Object store, about 4 TB | Photos, reports and letters attached to claims |
| Nightly batch | Virtual machines | Reserves, payments file and regulatory extracts |
| Reporting server | A legacy reporting server | Being replaced by the group's reporting service |

The service costs about EUR 38,000 a month on AWS. Monitoring and on-call run on a
separate toolset from the rest of the group. Patching of the virtual machines is
manual and runs late every quarter *(assumed)*. There is no complete dependency
map: the reporting server is known to be read by at least two other systems, but
nobody is sure which *(assumed)*.

## 4. The problem

Moving all six workloads at once would put every open claim at risk in one
weekend. Moving them one by one can break the API if it ends up in a different
cloud from its database, because each request makes several round trips to it.
Nor can the data be copied inside a cut-over window: over the 200 Mbit/s reserved on
the private link, 4 TB of documents takes about two days at full rate *(assumed)*.

Staying is cheaper on run cost alone, so a plan that promises savings would not
survive the steering committee's review. The group also needs an exit plan for the new
provider, and the supervisor expects to see it tested.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Consolidate | Claims workloads left on AWS | Zero by end of June 2027 |
| No data loss | Claims and documents missing or different after cut-over | Zero, checked by checksums and daily totals |
| Short interruptions | Cut-over window per wave | 4 hours or less |
| A way back | Rollback possible until each wave is accepted | For every wave |
| Honest economics | Five-year TCO including both estates, presented to the steering committee | Before wave 1 |
| Exit plan | Quarterly export in open formats; one restore outside Azure a year | First export by 30 September 2027, first restore by 31 December 2027 |

## 6. Scope

**In scope:** the six workloads, the private link between the clouds during the
move, the data migration and its validation, the parallel run, monitoring on the
group's toolset, the exit plan for the target, and the decommissioning of the AWS
account.

**Out of scope:** changing the claims application's functions; the group's
reporting service (already live); the customer portal's design; renegotiating the
Azure enterprise agreement.

**Phases:** assessment and decision (this brief's deliverables), then three waves
from January to June 2027, then decommissioning.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Group CIO (sponsor) | Consolidation on time; one operating model | Chairs the steering committee; approves the plan and the budget (A) |
| Chief risk officer | DORA compliance; an exit plan that works | Approves the exit plan (A); consulted on the risk register (C) |
| Head of claims operations | No claim lost; handlers keep working | Accepts each wave for the business (A) |
| Head of claims IT | A service the team can run after the move | Owns the claims workloads and the exit plan (R) |
| Claims product owner | The application keeps its behaviour | Signs each workload's acceptance (R) |
| Programme manager | Waves on their dates, or moved openly | Runs the gates and the risk register (R) |
| Data team lead | Every claim and document accounted for | Runs replication, copies and checks (R) |
| Cloud platform lead | A landing zone ready for managed services | Owns the target platform and the private link (R) |
| Claims platform team lead | Workloads that run and perform on the target | Leads the replatforming, the schema check and the load test (R) |
| Claims reporting lead | Every report still produced after wave 3 | Finds each reader of the reporting server and its replacement (R) |
| Group security lead | The group baseline on the new estate | Signs the security gate before each wave (A) |
| Claims test team | Handlers' journeys still work after each switch | Runs the smoke tests in each window (R) |
| Solutions architect | A plan that reduces risk wave by wave | Writes the documents (R) |
| Finance business partner | A business case the board can defend | Consulted on the TCO (C) |
| Internal audit | Evidence that the finding is closed | Informed (I) |

## 8. Requirements

**Functional:** the claims service behaves the same for handlers and customers
after each wave; documents stay linked to their claims; the nightly batch
produces the same outputs.

**Quality requirements, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Integrity | No claim or document lost or altered at cut-over |
| 2 | Recoverability | Each wave can be rolled back until it is accepted |
| 3 | Availability | Each cut-over fits a 4-hour window |
| 4 | Performance | API response times on Azure no worse than on AWS |
| 5 | Portability | Data exportable in open formats and restorable outside Azure |

## 9. Constraints

- **Regulatory:** DORA exit strategy, contract terms and register entry for critical
  functions; data stays in the EU.
- **Technical:** the API must run in the same cloud as its database; the
  documents are too large to copy in a cut-over window.
- **Organisational:** a claims team of nine engineers, with the platform team's
  support; cut-overs only on weekends outside month-end *(assumed)*.
- **Timeline:** finished before the AWS agreement renews in July 2027.
- **Budget:** the one-off cost and six months of running both estates, as priced
  in the TCO.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the plan most:

- Managed PostgreSQL on Azure supports the database's extensions and version.
- The private link between the clouds sustains the bulk copy of 4 TB within the
  weeks before wave 2.
- The group's reporting service covers every report the legacy server produces.

Open questions for the steering committee:

1. Who signs the exit plan's yearly restore test, and where does it run?
2. If wave 2 slips, does the group extend AWS month by month, at EUR 38,000 a
   month, or accept a shorter parallel run?
3. Which systems read the reporting server today? (The plan reads its connection
   logs through March 2027 to find out.)

## 11. What is asked of the architect

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Migration plan | Claims and platform teams, head of claims operations | How each workload moves, and when a wave is accepted |
| ADR: consolidate on Azure by replatforming | Architecture board | Which target and which option per workload |
| Five-year TCO | Finance, CIO | Whether the group funds the move knowing it costs more than staying |
| Risk register | Chief risk officer, steering committee | Which risks the programme accepts and who owns them |
| Stakeholder deck | Steering committee | Approve the plan, the budget and the exit plan |

Review gates: the ADR and the TCO before the budget request; the migration plan and
the risk register before wave 1; a go/no-go before every wave.

| Document or event | Date |
| --- | --- |
| Brief | October 2026 |
| ADR accepted; TCO, migration plan and risk register at version 1.1.0 | 5 December 2026 |
| Steering committee | 10 December 2026 |
| Wave 1 window; decision | 23 January 2027; 26 February 2027 |
| Wave 2 window; decision | 20 March 2027; 23 April 2027 |
| Wave 3 window; decision | 22 May 2027; 25 June 2027 |
| AWS account closed; last AWS copy deleted | End of June 2027; 23 September 2027 |
| First exit export; first restore outside Azure | By 30 September 2027; by 31 December 2027 |

## How the documents answer the brief

1. **Choose an option per workload.** The API, the database, the documents and
   the batch are replatformed to managed services; the front end, which holds no
   state, is rehosted; the reporting server is retired because the group's
   reporting service replaces it.

   | Workload | Option | Wave | Target |
   | --- | --- | --- | --- |
   | Nightly batch | Replatform | 1 | Scheduled container jobs |
   | Claims API | Replatform | 2 | Managed containers |
   | Claims database | Replatform | 2 | Managed PostgreSQL, continuous replication then a final sync |
   | Document store | Replatform | 2 | Blob storage, copied in bulk then kept in sync |
   | Web front end | Rehost | 3 | The same virtual machines on Azure |
   | Reporting server | Retire | 3 | Switched off; the group's reporting service takes over |

2. **Move in three waves, January to June 2027.** Wave 1, the pilot, moves the
   nightly batch: low risk, and it exercises the pipeline, the network link,
   monitoring and the rollback. Wave 2 moves the database, the documents and the
   API together, because the API's latency to its data decides where it can run.
   Wave 3 rehosts the front end and switches off the reporting server.
3. **Accept a wave only on evidence.** Every wave is rehearsed on a copy of
   production, runs in parallel for four weeks with the claims totals compared
   every day, and is signed by the owner of each workload. Those totals show that no claim
   is lost, not that the API calculates the same, so the wave 2 rehearsal also replays a
   recorded day of requests on both platforms. In wave 1 only the Azure
   batch writes to the claims database; the AWS batch repeats the run on a restored
   copy, because two batches on one database would post every reserve twice.
4. **Show the extra cost.** Over five years the move costs about EUR 48,000 more
   than staying, out of about EUR 2.3 million: EUR 468,400 once, then EUR 84,000
   saved a year. The group pays that for one cloud, one operating model and one
   exit plan. At a 5% discount rate the extra cost is about EUR 82,400.
5. **Leave AWS with a copy in hand.** Closing the account ends access to its snapshots, so
   a write-once copy of the database and the documents goes to a separate Azure
   subscription and stays there for 90 days after the last acceptance.

## Trade-offs accepted

- Both estates run for six months, and each extra month adds EUR 38,000 of AWS.
- Managed services deepen the dependency on Azure; the exit plan keeps the data
  in open formats and tests a restore outside Azure once a year.
- The rehosted front end keeps its manual patching, recorded as technical debt
  to revisit after wave 3.
- Between waves 2 and 3 the front end on AWS calls the API in Azure, so every page
  depends on the private link for two months. A second path with a tested failover
  treats that risk (R-14).

## What happened next

The steering committee approved the plan and the budget on 10 December 2026, and the
chief risk officer approved the exit plan. The finance business partner had asked for one
line more in the TCO: how much operating time the group would have to get back for the
move to cost nothing. The answer, about 13% of one engineer's time, or EUR 12,100 a
year, went into the minutes as a figure to measure in 2028 *(assumed)*.

The committee also answered two open questions. The chief risk officer signs the yearly
restore test, which runs in a temporary account on AWS. If wave 2 slips, the group
extends AWS month by month and does not shorten the parallel run. Who reads the
reporting server is still unknown until the connection logs are read in March.

The pilot found its first defect on its third night, 26 January 2027. The regulatory
extract from Azure held the same rows as the one from AWS in a different order, because
the container image sorted names by another locale. A comparison of totals would have
passed; the byte-for-byte check did not. The team fixed the image the next day and started
the count again, and 20 identical nights were complete on 16 February, ten days before
the decision date. The locale is now set in the image that the claims API uses too
*(assumed)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| Deployment, today | The six workloads on AWS | Migration plan |
| Deployment, target | The five that remain, on Azure | Migration plan, stakeholder deck |
| Transition | Each AWS workload and what replaces it | Migration plan |
| Units | Workloads per cloud after each wave | Stakeholder deck |

The three deployment views come from one model, `model/claims.yaml`, so a workload has
the same name in each.

## Tech stack of the design

| Concern | Today on AWS (eu-west-1) | Target on Azure (West Europe) |
| --- | --- | --- |
| Claims API | Virtual machines | Managed containers |
| Claims data | PostgreSQL, about 600 GB | Managed PostgreSQL |
| Documents | Object store, about 4 TB | Blob storage |
| Nightly batch | Virtual machines | Scheduled container jobs |
| Front end | Virtual machines | Virtual machines, rehosted |
| Link during the move | — | A private link between the two clouds, 200 Mbit/s reserved |
| Copy of the old data | Snapshots, until the account closes | Write-once storage in a separate subscription, 90 days |


## Provenance

Derived from Sections 18.1 (with 18.1.1, 18.1.4 and 18.1.5), 18.2.3 and 18.2.4 of the *Solutions
Architecture Handbook* by Franz César Castro Cuba, release v6.14.0, under CC BY-SA
4.0. The handbook gives the method, not this scenario: Norvane Insurance Group, its
people and every figure are fictitious and listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Security architecture cases*: [Security guardrails for the first cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html)
- *Data architecture cases*: [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html)

## Documents

- [Consolidate the claims service on Azure, choosing the option per workload](adr/0001-azure-consolidation/draft.md)
- [The claims service moves to Azure in three waves, each with a way back](deck/draft.md)
- [Migration Plan: Claims Service](migration-plan/draft.md)
- [Risk Register: Claims Service Migration](risk-register/draft.md)
- [Total Cost of Ownership: Claims Service](tco/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/chapters/ch18-architecture-evolution-and-economics.html), section 18.1.4, 18.1.5, 18.2.3, 18.2.4.
