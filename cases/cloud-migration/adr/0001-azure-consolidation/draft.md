# Consolidate the claims service on Azure, choosing the option per workload

2026-12-05
<a id="sec-context"></a>

# Context and Problem Statement

After a merger, the insurer's group runs its systems on Azure West Europe, and the claims service is the last large service on AWS in Ireland [1]. Its six workloads are a web front end, the claims API, a PostgreSQL database of 600 GB, a document store of 4 TB, a nightly batch and a legacy reporting server. Should the service move to Azure, and if so, how deep should the change be for each workload?

The forces:

- **Group strategy.** The board decided to consolidate on one provider during the merger integration; a second cloud doubles skills, baselines, monitoring and contracts.
- **Regulation.** Claims handling is a critical function, so DORA requires an exit strategy for the ICT services behind it, and internal audit has found the current setup has none (assumed, see the case brief).
- **Economics.** Azure run cost is lower, but the move's one-off cost and six months of both estates mean it does not pay back within five years [1].
- **Risk.** The data is large (4 TB of documents) and the API is latency-sensitive to its database, so the depth of change per workload decides how risky each wave is.
- **Capacity.** A claims team of nine engineers must keep the service changing while it moves (assumed, see the case brief).

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- One cloud for the group: one set of contracts, one operating model and one landing zone.
- An exit strategy for the services behind a critical function, which DORA requires (Article 28(8)) [2].
- The operating burden of the virtual machines that run the API, the database and the batch today.
- Cost over five years, including the period of running both estates [3].
- No claim lost at cut-over, and a rollback for every step.

<a id="sec-considered_options"></a>

# Considered Options

- Stay on AWS
- Rehost every workload on Azure
- Consolidate on Azure, choosing the option per workload
- Rebuild the claims service cloud-native on Azure

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Consolidate on Azure, choosing the option per workload", because it is the only option that meets the group driver and also removes the operating burden. The API, the database, the documents and the batch are replatformed to managed services; the front end, which holds no state, is rehosted; the reporting server is retired, because the group's reporting service replaces it. The handbook asks for an option per workload rather than one answer for the whole estate [4].

<a id="sec-consequences"></a>

## Consequences

- Good, because the group runs one cloud, and the claims service gets one exit plan, which DORA requires, instead of one per provider.
- Good, because managed services remove the patching and failover work of the database and the API.
- Bad, because over five years the move costs about EUR 48,000 more than staying, as the TCO shows; run cost alone pays it back only in the sixth year [1].
- Bad, because both estates run for six months, and every month of delay adds the AWS bill.
- Neutral, because the managed services deepen the dependency on Azure; the exit plan keeps the data in open formats and tests a restore outside Azure once a year.

<a id="sec-confirmation"></a>

## Confirmation

The decision is confirmed when wave 3 is accepted and the AWS account is closed, at the end of June 2027. Along the way it is checked against measurable evidence:

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Azure run cost, measured | After wave 2 | At most EUR 34,000 a month, about 10% above the estimate |
| API p95 response time on Azure | Wave 2 parallel run | No worse than on AWS |
| Claims lost or altered at cut-over | Every wave | None |
| Restore of an export outside Azure | By 2027-12-31 | Completed, with its duration recorded |

The exit plan is confirmed by the first restore of an export outside Azure, which the risk register tracks as R-06.

Review trigger: the group's cloud strategy changes, or the Azure run cost measured after wave 2 is above EUR 34,000 a month. The second trigger reopens the design per workload; it does not reopen the consolidation.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Stay on AWS

Keep the claims service where it runs, and keep a second cloud in the group.

- Good, because it costs nothing to move, and over five years it is about EUR 48,000 cheaper.
- Bad, because the group keeps two providers, two operating models and two exit plans.
- Bad, because the virtual machines keep their operating burden.

## Rehost every workload on Azure

Move the virtual machines as they are ("lift and shift").

- Good, because it is the fastest route and changes the least code [4].
- Bad, because the constraints travel with the code: the database and the API keep their patching and failover work.
- Bad, because the reporting server would move too, although nothing in the group needs it.

## Consolidate on Azure, choosing the option per workload

Replatform four workloads, rehost the front end, retire the reporting server.

- Good, because each workload gets the depth of change it is worth.
- Good, because the waves can start with a low-risk pilot that exercises the whole path [3].
- Bad, because replatforming takes more effort than rehosting, about 2,000 hours [1].
- Bad, because managed services deepen the dependency on one provider, which the exit plan must offset.

## Rebuild the claims service cloud-native on Azure

Rewrite the service on Azure-native components, for example functions and a document database, and replace it in one release.

- Good, because the target would be designed for the cloud, with no constraints carried over [4].
- Bad, because the claims service is business-critical and large; the handbook keeps one-release rebuilds for small, well-understood capabilities where a short outage is acceptable [5].
- Bad, because it would not finish before the AWS agreement renews, so the group would pay for a second term while it rebuilds.
- Bad, because a rewrite on provider-specific services makes the DORA exit harder, not easier.

<a id="sec-more_information"></a>

# More Information

The migration plan sets the waves, the cut-over and the rollback; the TCO compares the costs over five years; the risk register tracks what could stop the move. This record settles the architecture. The budget and the start of wave 1 are for the steering committee, on 10 December 2026.

# References

1. DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.
2. European Union (2022). *Regulation (EU) 2022/2554 (DORA): ICT third-party risk, Articles 28 to 30*. https://eur-lex.europa.eu/eli/reg/2022/2554/oj
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1.4: Cloud migration assessment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1.1: Modernization options*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1: Modernization and Migration, common pitfall and decision table*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
