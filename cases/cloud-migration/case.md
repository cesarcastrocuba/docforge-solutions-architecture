---
title: Cloud-to-cloud migration of a claims service
summary: An insurer moves its claims service from AWS to Azure after a merger, workload by workload, with an exit plan that DORA requires.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
  section: "18.1.4, 18.2.3, 18.2.4"
---

# Cloud-to-cloud migration of a claims service

A European insurer runs its claims service on AWS in Ireland. After a merger, the group
consolidates on Azure West Europe, where its other systems run. The service has six
workloads: a web front end, the claims API, the claims database, a document store, a nightly
batch and a legacy reporting server.

The handbook asks for an assessment before any workload moves: an option per workload, the
dependencies that decide which systems move together, a business case over several years that
includes the period of running both estates, and waves that begin with a low-risk workload. As
a financial entity, the insurer also needs an exit strategy for the services that support its
critical functions (DORA, Article 28(8)).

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
