# Risk Register: Claims Service Migration

*Risks, assumptions, dependencies and technical debt of the move from AWS to Azure*

2026-12-05
<a id="sec-context_and_scope"></a>

# Context and Scope

The register covers the migration of the claims service from AWS to Azure in three waves, from January to June 2027, as the migration plan describes [1]. It records what could stop a wave, lose data, or keep both estates running longer than planned, and the exit strategy the service needs once it runs on Azure [2]. The group's landing zone and the claims process are out of scope.

It is written for the steering committee and the chief risk officer, who decide which risks the programme accepts, and for the owners named against each entry, who carry out the treatments. Each risk is written as cause, event and consequence, so the treatment can aim at the cause and the trigger can watch for the event.

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Risks and technical debt are scored from 1 to 5 on two dimensions. **Likelihood** runs from 1, remote, to 5, expected unless something changes. **Impact** runs from 1, absorbed without handlers noticing, to 5, claims lost or a breach the supervisor sanctions. The score is their product. The programme's bands: high 15–25, medium 6–14, low 1–5. No risk is high today; the steering committee also hears every risk with impact 5. Assumptions, issues and dependencies are not scored; they carry an owner, a due date and a status.

Every score is a judgement for this example, not a measurement [1].

The programme's appetite, agreed with the chief risk officer: no residual risk may stay high once a wave starts, and any residual risk with impact 5 needs the head of claims operations to accept it in writing [1].

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 1.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 13 | 0 | 1 | 14 |
| Assumption | 4 | 0 | 0 | 4 |
| Issue | 1 | 0 | 0 | 1 |
| Dependency | 3 | 0 | 0 | 3 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **22** | **0** | **1** | **23** |

<a id="tbl-risk-summary-band"></a>**Table 2.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 0 | 0 | 0 |
| Medium | 14 | 0 | 1 | 15 |
| Low | 0 | 0 | 0 | 0 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **14** | **0** | **1** | **15** |

<a id="tbl-raid-assumptions"></a>**Table 3.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | The landing zone is ready | Group cloud platform lead | 2027-01-04 | Open |
| A-02 | No egress charge for the switch | Finance business partner | 2027-01-31 | Open |
| A-03 | The target supports the schema | Claims platform team lead | 2027-02-12 | Open |
| A-04 | Group reporting covers every report | Claims reporting lead | 2027-04-30 | Open |

<a id="tbl-raid-issues"></a>**Table 4.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | No complete dependency map | Solutions architect | 2027-03-31 | Open |

<a id="tbl-raid-dependencies"></a>**Table 5.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Private link between the clouds | Group cloud platform lead | 2027-01-04 | Open |
| D-02 | Group monitoring onboarding | Group cloud platform lead | 2027-02-26 | Open |
| D-03 | Azure contract covers a critical function | Chief risk officer | 2027-01-20 | Open |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-matrix"></a>**Table 6.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | T-01 | — | — | — |
| 3 | — | — | R-03, R-08, R-10 | R-01, R-02, R-06 | — |
| 2 | — | — | R-12, R-13 | R-05, R-07, R-09, R-11 | R-04, R-14 |
| 1 | — | — | — | — | — |

<a id="tbl-risk-register"></a>**Table 7.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-01 | Document copy overruns the window | 12 | Medium |
| R-02 | Both estates run longer than six months | 12 | Medium |
| R-06 | Exit from Azure untested | 12 | Medium |
| R-04 | Claims lost at cut-over | 10 | Medium |
| R-14 | Private link outage while the service spans two clouds | 10 | Medium |
| R-03 | Undocumented dependency on the reporting server | 9 | Medium |
| R-08 | Performance worse on the target | 9 | Medium |
| R-10 | Team capacity overstretched | 9 | Medium |
| R-05 | API split from its database | 8 | Medium |
| R-07 | Database extensions unsupported on the target | 8 | Medium |
| R-09 | Rollback no longer possible after acceptance | 8 | Medium |
| R-11 | Security baseline gap on the new estate | 8 | Medium |
| T-01 | Front end rehosted unchanged | 8 | Medium |
| R-12 | Cost of running both estates underestimated | 6 | Medium |
| R-13 | Cut-over collides with month-end claims peak | 6 | Medium |

<a id="tbl-risk-treatment"></a>**Table 8.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-01 | Reduce | Data team lead | 2027-03-15 | Open |
| R-02 | Reduce | Programme manager | 2027-06-25 | Open |
| R-06 | Reduce | Head of claims IT | 2027-12-31 | Open |
| R-04 | Reduce | Data team lead | 2027-03-15 | Open |
| R-14 | Reduce | Group cloud platform lead | 2027-01-20 | Open |
| R-03 | Reduce | Claims reporting lead | 2027-04-30 | Open |
| R-08 | Reduce | Claims platform team lead | 2027-03-05 | Open |
| R-10 | Reduce | Claims product owner | 2027-01-15 | Open |
| R-05 | Avoid | Claims platform team lead | 2027-03-15 | Closed |
| R-07 | Reduce | Claims platform team lead | 2027-02-12 | Open |
| R-09 | Retain | Head of claims operations | 2027-06-25 | Open |
| R-11 | Reduce | Group security lead | 2027-01-20 | Open |
| T-01 | Retain | Claims platform team lead | 2027-12-31 | Open |
| R-12 | Reduce | Finance business partner | 2027-01-31 | Open |
| R-13 | Avoid | Programme manager | 2027-01-15 | Open |

The handbook's pitfall is to treat the plan as a schedule: teams skip the parallel run to protect a date and find the gap in production [3]. R-01, R-02 and R-04 are the risks that pitfall would turn into incidents.

<a id="sec-categories"></a>

## Categories

| Category | Risks |
| :--- | :--- |
| Data integrity | R-01, R-04 |
| Schedule and cost | R-02, R-12, R-13 |
| Technical | R-05, R-07, R-08 |
| Dependencies | R-03, R-14 |
| Operational | R-09, R-10 |
| Security and compliance | R-06, R-11 |

<a id="sec-assumptions"></a>

# Assumptions

- **A-01** The group's landing zone serves the claims service from wave 1. If it does not, wave 1 waits, and R-02 grows.
- **A-02** AWS charges no egress for the switch, made under a Data Act switching request after 12 January 2027, when switching charges end (Articles 25 and 29) [4]. Data sent during the parallel run may still be charged at cost (Article 34). At list price all 4.6 TB would cost about EUR 400 (R-12).
- **A-03** Managed PostgreSQL supports the claims schema's extensions and version. The schema is checked against the target by 12 February 2027, three weeks before the wave 2 rehearsal; if it fails, R-07 becomes an issue.
- **A-04** The group's reporting service produces every report the legacy server does. The claims reporting lead compares the two report lists before wave 3.

<a id="sec-issues"></a>

# Issues

- **I-01** There is no complete dependency map for the reporting server. Its connection logs are read from 1 to 31 March 2027, a month that includes one month-end, and the two systems already known are asked first (R-03).

<a id="sec-dependencies"></a>

# Dependencies

- **D-01** The private link between the two clouds, provided by the group cloud platform team, carries the pilot batch's queries in wave 1, the replication in wave 2 and the front end's calls to the API until wave 3. Its failure is R-14.
- **D-02** The claims service's alerts and dashboards move to the group's monitoring toolset before wave 2, so the parallel run is watched from one place.
- **D-03** Before claims data reaches Azure, the group's agreement holds the terms DORA asks for a critical function, and the group has informed its supervisor of the planned use [5].

<a id="sec-technical_debt"></a>

# Technical Debt

- **T-01** The front end is rehosted as it is, so its virtual machines still need manual patching and scaling. The debt is retained: the front end holds no state and changes rarely, and the team revisits it after wave 3.

<a id="sec-treatment_plan"></a>

# Treatment Plan

Each treatment names its actions with dates, the trigger that says the risk is materialising, and the residual score expected once the actions are done (likelihood × impact).

| Item | Actions and dates | Trigger | Residual |
| :--- | :--- | :--- | :--- |
| R-01 | Start the bulk copy by 2027-02-08; copy only changes in the window; rehearse the delta copy by 2027-03-05 | The rehearsal's delta copy takes more than one hour | 1 × 4 = 4 |
| R-02 | Fix a rollback point and a decision date for each wave; report slippage weekly to the steering committee | A wave's decision date passes undecided | 2 × 3 = 6 |
| R-03 | Read the reporting server's connection logs from 2027-03-01 to 2027-03-31; name a replacement for each reader by 2027-04-30 | A reader without a replacement on 2027-05-08, two weeks before wave 3 | 1 × 3 = 3 |
| R-04 | Continuous replication, a schema freeze from 2027-03-01, a final sync and checksums in the window; daily claims totals compared during the parallel run | Row counts or checksums differ before the switch | 1 × 5 = 5 |
| R-05 | Avoided: the API, the database and the documents move together in wave 2 | — | Closed |
| R-06 | Quarterly export in open formats, first by 2027-09-30; one restore a year outside Azure, first by 2027-12-31 | A quarterly export missed, or a restore not completed | 2 × 3 = 6 |
| R-07 | Check every extension and the version against the target by 2027-02-12; replace any unsupported one before the rehearsal | An unsupported extension found after 2027-02-12 | 1 × 4 = 4 |
| R-08 | Load test the API on Azure against today's p95 by 2027-03-05; size the database from the test, not from AWS | p95 on Azure above today's in the load test | 1 × 3 = 3 |
| R-09 | Retained: keep a write-once copy of the AWS data in a separate Azure subscription until 2027-09-23; fix forward with the parallel-run test suite | A defect traced to the move after acceptance | 2 × 3 = 6 |
| R-10 | Freeze non-urgent claims features during waves 2 and 3, agreed by the product owner by 2027-01-15 | Feature requests accepted into a wave month | 2 × 2 = 4 |
| R-11 | Run the group baseline checks on the target before each wave, first by 2027-01-20; security lead signs the gate | A failed baseline check at a wave gate | 1 × 4 = 4 |
| R-12 | Ask AWS by 2027-01-31 for the renewal-period price and for any charge on data sent during the parallel run, which the Data Act still allows at cost; recompute the TCO | A quote above today's rate, or a charge the TCO does not hold | 1 × 3 = 3 |
| R-13 | Schedule every cut-over on a weekend outside month-end [1] | A cut-over date within the last five working days of a month | 1 × 3 = 3 |
| R-14 | A second path, such as an encrypted tunnel over the internet, with a failover tested by 2027-01-20; link alerts on the group toolset | A link alert, or a failover test that fails | 1 × 3 = 3 |

R-06 follows the handbook, which accepts an exercised export and a named alternative as evidence of portability [2].

R-04 is the only open risk whose residual impact stays at 5. The head of claims operations decides on accepting it in writing by 12 March 2027, with the results of the wave 2 rehearsal in hand. Without that signature, wave 2 does not start.

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The programme manager reviews the register at every wave gate and every week during a parallel run, and reports high risks and every risk with impact 5 to the steering committee. An item closes only with the evidence named in its trigger or action. A risk whose trigger fires becomes an issue the same day, with the same owner, and the steering committee hears of it at its next meeting or sooner if its impact is 5.

# References

1. DocForge solutions architecture examples (2026). *Cloud migration case: illustrative assumptions (cases/cloud-migration/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.2.4: Portability and vendor lock-in*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 18.1: Modernization and Migration, common pitfall and decision table*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch18-architecture-evolution-and-economics.qmd
4. European Union (2023). *Regulation (EU) 2023/2854 (Data Act): switching between data processing services, Articles 23 to 31 and 34*. https://eur-lex.europa.eu/eli/reg/2023/2854/oj
5. European Union (2022). *Regulation (EU) 2022/2554 (DORA): ICT third-party risk, Articles 28 to 30*. https://eur-lex.europa.eu/eli/reg/2022/2554/oj
