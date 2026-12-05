---
title: Cloud-to-cloud migration of a claims service
summary: An insurer moves its claims service from AWS to Azure after a merger, workload by workload, with an exit plan that DORA requires.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
  section: "18.1.4, 18.2.3, 18.2.4"
---
# Cloud-to-cloud migration of a claims service

A European insurer runs its claims service on AWS in Ireland. After a merger, the
group consolidates on Azure West Europe, where its other systems run. The claims
service is the last large service on AWS, and it supports a critical function, so
the move has to be planned workload by workload, priced honestly and leave an exit
plan behind.

## The problem

The service has six workloads: a web front end, the claims API, a PostgreSQL
claims database of about 600 GB, a document store of about 4 TB, a nightly batch
and a legacy reporting server. Moving them all at once would put every claim at
risk in one weekend; moving them one by one breaks the API if it ends up far from
its database. Staying is cheaper on run cost alone, so the business case cannot
rest on savings. And as a financial entity the insurer needs an exit strategy for
the services behind its critical functions (DORA, Article 28(8)).

The handbook asks for an assessment before any workload moves: an option per
workload, the dependencies that decide which workloads move together, a
multi-year business case that includes the months of running both estates, and
waves that begin with a low-risk workload that exercises the whole path.

## What the plan must meet

| Need | How the documents answer it |
| --- | --- |
| One cloud for the group | The ADR decides to consolidate on Azure |
| No claim lost at cut-over | Continuous replication, a final sync and checksums inside a four-hour window |
| A way back | AWS keeps running until each wave is accepted; changes replicate back during the parallel run |
| An honest business case | A five-year TCO with both estates priced |
| An exit plan | Quarterly exports in open formats, one restore a year outside Azure |

## The solution, step by step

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
   every day, and is signed by the owner of each workload.
4. **Price it honestly.** Over five years the move costs about EUR 48,000 more
   than staying, out of about EUR 2.3 million: EUR 468,400 once, then EUR 84,000
   saved a year. The case is one cloud, one operating model and one exit plan,
   not run cost.

## Trade-offs accepted

- Both estates run for six months, and each extra month adds EUR 38,000 of AWS.
- Managed services deepen the dependency on Azure; the exit plan keeps the data
  in open formats and tests a restore outside Azure once a year.
- The rehosted front end keeps its manual patching, recorded as technical debt
  to revisit after wave 3.

## Risks the documents track

| Risk | Mitigation |
| --- | --- |
| The copy of the documents takes longer than planned | Bulk copy weeks before wave 2; only changes move in the window |
| An undocumented dependency on the reporting server | Read its connection logs for a month before wave 3 |
| Both estates run longer than six months | A fixed rollback point and a decision date for each wave |

## Views

A migration is about where things run, so this case draws deployment views, not
C4 structure: the service's building blocks do not change, their placement does.

| View | Diagram | Where |
| --- | --- | --- |
| Today | The six workloads on AWS eu-west-1 | Migration plan, Baseline |
| Transition | Each AWS item linked to the Azure item that replaces it | Migration plan, Waves and Schedule |
| Target | The service on Azure West Europe | Migration plan, Target |
| Units | Workloads on each cloud after each wave | Stakeholder deck |

## Tech stack of the design

| Concern | Today on AWS (eu-west-1) | Target on Azure (West Europe) |
| --- | --- | --- |
| Claims API | Virtual machines | Managed containers |
| Claims data | PostgreSQL, about 600 GB | Managed PostgreSQL |
| Documents | Object store, about 4 TB | Blob storage |
| Nightly batch | Virtual machines | Scheduled container jobs |
| Front end | Virtual machines | Virtual machines, rehosted |
| Link during the move | — | A private link between the two clouds |

## Documents

| Document | What it answers |
| --- | --- |
| Migration plan | Which option each workload takes, and how three waves move it with today, transition and target views |
| Architecture decision record | Why the service consolidates on Azure by replatforming, and what was rejected |
| Total cost of ownership | What staying costs against moving, over five years, including both estates |
| Risk register | What could stop the migration, scored and treated |
| Stakeholder deck | The case in ten slides, full and condensed |

## Source

Derived from Sections 18.1.1, 18.1.4, 18.2.3 and 18.2.4 of the *Solutions Architecture
Handbook* by Franz César Castro Cuba, release v6.0.3, under CC BY-SA 4.0. The handbook gives the
method, not this scenario: the scenario and every figure are listed in `assumptions.yaml` and
marked illustrative.
