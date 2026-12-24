---
title: "Consolidate the claims service on Azure, choosing the option per workload"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-12-05"
decision_makers:
  - "Claims platform architecture"
  - "Head of claims IT"
  - "Group CIO"
consulted:
  - "Group cloud platform lead"
  - "Data team lead"
  - "Finance business partner, IT"
informed:
  - "Claims operations"
  - "Risk and compliance"
tags:
  - "migration"
  - "cloud"
language: "en"
---

# Context and Problem Statement {#sec-context}

After a merger, the insurer's group runs its systems on Azure West Europe, and the claims service is the last large service on AWS in Ireland [@cloudmig-assumptions]. Its six workloads are a web front end, the claims API, a PostgreSQL database of 600 GB, a document store of 4 TB, a nightly batch and a legacy reporting server. Should the service move to Azure, and if so, how deep should the change be for each workload?

The forces:

- **Group strategy.** The board decided to consolidate on one provider during the merger integration; a second cloud doubles skills, baselines, monitoring and contracts.
- **Regulation.** Claims handling is a critical function, so DORA requires an exit strategy for the ICT services behind it, and internal audit has found the current setup has none (assumed, see the case brief).
- **Economics.** Azure run cost is lower, but the move's one-off cost and six months of both estates mean it does not pay back within five years [@cloudmig-assumptions].
- **Risk.** The data is large (4 TB of documents) and the API is latency-sensitive to its database, so the depth of change per workload decides how risky each wave is.
- **Capacity.** A claims team of nine engineers must keep the service changing while it moves (assumed, see the case brief).

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

- One cloud for the group: one set of contracts, one operating model and one landing zone.
- An exit strategy for the services behind a critical function, which DORA requires (Article 28(8)) [@cloudmig-dora].
- The operating burden of the virtual machines that run the API, the database and the batch today.
- Cost over five years, including the period of running both estates [@cloudmig-handbook-18-1-4].
- No claim lost at cut-over, and a rollback for every step.

# Considered Options {#sec-considered_options}

- Stay on AWS
- Rehost every workload on Azure
- Consolidate on Azure, choosing the option per workload
- Rebuild the claims service cloud-native on Azure

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Consolidate on Azure, choosing the option per workload", because it is the only option that meets the group driver and also removes the operating burden. The API, the database, the documents and the batch are replatformed to managed services; the front end, which holds no state, is rehosted; the reporting server is retired, because the group's reporting service replaces it. The handbook asks for an option per workload rather than one answer for the whole estate [@cloudmig-handbook-18-1-1].

## Consequences {#sec-consequences}

- Good, because the group runs one cloud, and the claims service gets one exit plan, which DORA requires, instead of one per provider.
- Good, because managed services remove the patching and failover work of the database and the API.
- Bad, because over five years the move costs about EUR 48,000 more than staying, as the TCO shows; run cost alone pays it back only in the sixth year [@cloudmig-assumptions].
- Bad, because both estates run for six months, and every month of delay adds the AWS bill.
- Neutral, because the managed services deepen the dependency on Azure; the exit plan keeps the data in open formats and tests a restore outside Azure once a year.

## Confirmation {#sec-confirmation}

The decision is confirmed when wave 3 is accepted and the AWS account is closed, at the end of June 2027. Along the way it is checked against measurable evidence:

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Azure run cost, measured | After wave 2 | At most EUR 34,000 a month, about 10% above the estimate |
| API p95 response time on Azure | Wave 2 parallel run | No worse than on AWS |
| Claims lost or altered at cut-over | Every wave | None |
| Restore of an export outside Azure | By 2027-12-31 | Completed, with its duration recorded |

The exit plan is confirmed by the first restore of an export outside Azure, which the risk register tracks as R-06.

Review trigger: the group's cloud strategy changes, or the Azure run cost measured after wave 2 is above EUR 34,000 a month. The second trigger reopens the design per workload; it does not reopen the consolidation.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Stay on AWS

Keep the claims service where it runs, and keep a second cloud in the group.

- Good, because it costs nothing to move, and over five years it is about EUR 48,000 cheaper.
- Bad, because the group keeps two providers, two operating models and two exit plans.
- Bad, because the virtual machines keep their operating burden.

## Rehost every workload on Azure

Move the virtual machines as they are ("lift and shift").

- Good, because it is the fastest route and changes the least code [@cloudmig-handbook-18-1-1].
- Bad, because the constraints travel with the code: the database and the API keep their patching and failover work.
- Bad, because the reporting server would move too, although nothing in the group needs it.

## Consolidate on Azure, choosing the option per workload

Replatform four workloads, rehost the front end, retire the reporting server.

- Good, because each workload gets the depth of change it is worth.
- Good, because the waves can start with a low-risk pilot that exercises the whole path [@cloudmig-handbook-18-1-4].
- Bad, because replatforming takes more effort than rehosting, about 2,000 hours [@cloudmig-assumptions].
- Bad, because managed services deepen the dependency on one provider, which the exit plan must offset.

## Rebuild the claims service cloud-native on Azure

Rewrite the service on Azure-native components, for example functions and a document database, and replace it in one release.

- Good, because the target would be designed for the cloud, with no constraints carried over [@cloudmig-handbook-18-1-1].
- Bad, because the claims service is business-critical and large; the handbook keeps one-release rebuilds for small, well-understood capabilities where a short outage is acceptable [@cloudmig-handbook-18-1-1].
- Bad, because it would not finish before the AWS agreement renews, so the group would pay for a second term while it rebuilds.
- Bad, because a rewrite on provider-specific services makes the DORA exit harder, not easier.

# More Information {#sec-more_information}

The migration plan sets the waves, the cut-over and the rollback; the TCO compares the costs over five years; the risk register tracks what could stop the move. This record settles the architecture. The budget and the start of wave 1 are for the steering committee, on 10 December 2026.
