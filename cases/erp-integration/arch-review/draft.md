# Architecture Review: Distributor Order Integration

*Order service, ERP adapter and partner flows*

2026-12-05
<a id="sec-executive_summary"></a>

# Executive Summary

The design keeps the ERP's limits away from the customer: orders are accepted into the order service's store and published through an outbox, and a single ERP adapter is the only component allowed to call the ERP [1]. The review found two critical issues, both in the adapter: a drain after an ERP outage can exceed the agreed rate limit, and a redelivered order could be written twice. Neither changes the architecture, but both must close before cut-over. Severities, owners and due dates are a judgement for this example [2].

**Verdict: approved with conditions.** The board approves the design for build. Wave 3 may be built, but may not take a live order until AR-01, AR-02, AR-08 and AR-09 are closed with the evidence the action plan names. Eleven findings in all: two critical, four high, four medium, one low.

| Question the sponsor asked | Answer |
| :--- | :--- |
| Does the store stay open when the ERP is down? | Yes, by design: orders wait in the outbox |
| Is the ERP protected from load? | Not yet: the drain rate is not capped (AR-01) |
| Is any order written twice or lost? | Not once AR-02 closes; reconciliation catches the rest, if it has an owner (AR-08) |
| Can the company leave the iPaaS? | In principle; the exit has not been exercised (AR-07) |

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_method"></a>

# Scope and Method

The review followed the SEI Architecture Tradeoff Analysis Method (ATAM). Quality attributes use the ISO/IEC 25010:2023 vocabulary. The review covered the order service, the ERP adapter, reconciliation and the iPaaS partner flows; it did not cover the ERP itself or the online store's front end.

| Step | Date | Participants |
| :--- | :--- | :--- |
| Presentation of business drivers | 2026-11-24 | Managing director, finance director, head of customer service |
| Presentation of the architecture | 2026-11-24 | Solutions architect, order team lead, integration team lead |
| Utility tree and scenario ranking | 2026-11-25 | Board with the ERP team lead and the iPaaS owner |
| Analysis of the high-importance scenarios | 2026-11-26 to 2026-11-27 | Board, solutions architect, order team |
| Findings and verdict | 2026-12-02 | Board |

Evidence the board read: the working draft of the migration plan with its target and transition views, the canonical order contract, the adapter's design note and the log of its proof of concept, the iPaaS tenant's mapping list, and the ERP team's note on the load its vendor adapter can take.

The board walked the scenarios below against the migration plan's target view. [Figure 1](#fig-adapter-focus) shows the part of the estate around the ERP adapter. Findings are recorded in [Table 5](#tbl-review-findings) and counted in [Table 6](#tbl-review-summary).

<a id="fig-adapter-focus"></a>

![The ERP adapter reads the outbox in the order store and submits orders through the vendor adapter, which writes them to the ERP.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Around the ERP adapter

<a id="sec-business_drivers"></a>

# Business Drivers

- **Always open**: the store takes orders when the ERP is down.
- **One system of record**: the ERP keeps inventory and invoices for at least three more years [1].
- **Partner reach**: two logistics partners exchange shipment updates without manual work.
- **Exit**: the company can leave the iPaaS without rebuilding the order path.

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

- **Transactional outbox**: the store records an order and its message together, which serves availability when the ERP is down.
- **Single ERP adapter**: one component calls the ERP, which serves reliability because the rate limit has one place to be enforced.
- **Idempotent writes**: the adapter writes by order identifier, which serves reliability under redelivery.
- **Dead-letter path**: a document that cannot be processed leaves the main flow, which serves reliability.
- **iPaaS for partner connectivity**: managed connectors and mappings, which serve time to deliver partner flows.
- **Canonical order contract outside the iPaaS**: the contract the store and the adapter share, which serves portability.

<a id="sec-quality_attribute_utility_tree"></a>

# Quality Attribute Utility Tree

Each scenario is ranked by its importance to the business and by how hard it is to achieve: high (H), medium (M) or low (L). The review analysed the high-importance scenarios first.

<a id="tbl-review-utility-tree"></a>**Table 3.** Quality attribute utility tree

| Quality attribute | Refinement | ID | Scenario | Importance | Difficulty |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Reliability** | Outage drain | UT-01 | After an ERP outage the backlog drains within the agreed rate limit | H | M |
|  | Exactly-once effect | UT-02 | A redelivered order is written to the ERP once | H | H |
|  | Poison documents | UT-03 | A malformed partner document never blocks other documents | M | L |
|  | Observability | UT-08 | An outbox older than 15 minutes alerts the on-call engineer within 5 minutes | H | L |
| **Security** | Partner isolation | UT-04 | A leaked credential reaches one partner flow only | H | M |
| **Maintainability** | Mapping change | UT-05 | A mapping change reaches production through test environments | H | M |
| **Portability** | Exit | UT-06 | Mappings and interface definitions can be exported and rebuilt elsewhere | L | H |
| **Performance efficiency** | Acknowledgment | UT-07 | At three times today's peak the store acknowledges an order within two seconds without the ERP | H | L |
| **Functional suitability** | Reconciliation | UT-09 | Every nightly difference between the order store and the ERP has an owner the next morning | H | M |

<a id="sec-scenarios_analysed"></a>

# Scenarios Analysed

<a id="tbl-scenarios"></a>**Table 4.** Scenarios used in the review

| Scenario | Attribute | Stimulus | Response | Measure |
| :--- | :--- | :--- | :--- | :--- |
| UT-01 | Reliability | The ERP is down for several hours | Orders wait in the outbox, then drain | Drain within the agreed rate limit |
| UT-02 | Reliability | The adapter receives an order twice | The ERP holds one order | One ERP order per order identifier |
| UT-03 | Reliability | A partner sends a malformed document | It goes to the dead-letter path | An owner is alerted |
| UT-04 | Security | A partner credential leaks | Only that partner's flow is exposed | One flow revoked, the other runs |
| UT-05 | Maintainability | A partner changes its document format | The mapping changes in test first | No direct edit in production |
| UT-06 | Portability | The company leaves the iPaaS | Mappings and interfaces are exported and rebuilt elsewhere | One mapping rebuilt on another tool |
| UT-07 | Performance | Three times today's order peak | The order service acknowledges | Within two seconds, ERP not involved |
| UT-08 | Reliability | The outbox stops draining | On-call is alerted | Within 5 minutes of 15 minutes' age |
| UT-09 | Functional suitability | The nightly reconciliation finds a difference | It is assigned | Owner named the next morning |

What the analysis found per scenario:

- **UT-01**: in the proof of concept the adapter read the outbox as fast as it could after a pause. The limit is written in the design as an average, not as a ceiling on the drain. A six-hour outage in the working day holds back about 300 orders. Sent at once, they are fifteen minutes of the ERP's work arriving in seconds (AR-01) [2]; within the limit, they drain in about fifteen minutes and nobody notices.
- **UT-02**: the outbox relay delivers at least once. The design checks for an existing order only in the adapter's own log, so a crash between the ERP write and the log write would repeat the order (AR-02). The ERP can refuse a repeated external document number, and the design should use that.
- **UT-03**: a malformed document leaves the main flow, but nobody is told and nobody is named to repair it. A shipment update could wait there unseen (AR-05).
- **UT-04**: the design gives both partner flows one iPaaS connection credential (AR-04).
- **UT-05**: two of the existing payroll mappings were edited directly in production last quarter; the same tenant would hold the partner mappings (AR-03).
- **UT-06**: ranked low, so the board only asked for the evidence. Nobody has exported a mapping yet (AR-07), and nobody has priced the platform at three years' volume (AR-10).
- **UT-07**: the acknowledgment never touches the ERP, so the target is plausible, but no load test shows it (AR-11).
- **UT-08**: the design has no alert on outbox age (AR-09).
- **UT-09**: the design names no reader for the reconciliation report (AR-08).

<a id="sec-findings"></a>

# Findings

The findings are ordered by severity. Each names the affected quality attribute, an owner and a recommendation.

<a id="tbl-review-findings"></a>**Table 5.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AR-01 | A drain after an ERP outage can exceed the agreed rate limit | Critical | Reliability | Open | Order team | 2027-04-09 | Cap the adapter at 20 orders in any minute and test a six-hour outage before cut-over |
| AR-02 | A redelivered order can be written to the ERP twice | Critical | Reliability | Open | Order team | 2027-04-09 | Write the order identifier as the ERP's external document number, treat a duplicate answer as success, and test duplicate delivery |
| AR-03 | Mappings can be edited in the production tenant | High | Maintainability | Open | Integration team | 2027-02-26 | Keep mappings in version control and promote them through environments |
| AR-04 | The design gives both partner flows one shared credential | High | Security | Open | Infrastructure team | 2027-03-15 | Give each partner flow its own identity in the managed secret store |
| AR-08 | No one owns a reconciliation difference | High | Functional suitability | Open | Finance director | 2027-03-15 | Name the owner by kind of difference and close each within one working day |
| AR-09 | Outbox age and drain rate are not monitored | High | Reliability | Open | Order team | 2027-04-09 | Alert on outbox age and on the adapter's rate against the agreed limit |
| AR-05 | Malformed partner documents have no owner | Medium | Reliability | Open | Integration team | 2027-03-15 | Route them to a dead-letter path with an alert and a named owner |
| AR-06 | Stock shown in the store is approximate while orders wait | Medium | Functional suitability | Accepted | Product owner | 2027-05-31 | Show availability bands and treat the ERP confirmation as final |
| AR-10 | The iPaaS cost at target volume is not modelled | Medium | Portability | Open | Integration architecture | 2027-04-30 | Price partner and order volumes for three years and set a renegotiation threshold |
| AR-11 | Order acknowledgment time under load is untested | Medium | Performance efficiency | Open | Order team | 2027-04-09 | Load test the order service at three times today's peak without the ERP |
| AR-07 | The exit plan has not been exercised | Low | Portability | Open | Integration team | 2027-05-21 | Export all mappings and interface definitions once before go-live |

The summary counts findings by severity and status.

<a id="tbl-review-summary"></a>**Table 6.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 2 | 0 | 0 | 0 | 2 | 18.2% |
| High | 4 | 0 | 0 | 0 | 4 | 36.4% |
| Medium | 3 | 1 | 0 | 0 | 4 | 36.4% |
| Low | 1 | 0 | 0 | 0 | 1 | 9.1% |
| **Total** | **10** | **1** | **0** | **0** | **11** | **100.0%** |

<a id="sec-risks_and_non_risks"></a>

# Risks and Non-Risks

**Risks**

- The adapter's drain rate is the one place where the ERP's limits can still reach production.
- Mappings that live only in the iPaaS deepen lock-in with every partner added [1].

**Non-risks**

- The outbox decouples order acceptance from the ERP, so an ERP outage does not stop the store.
- Only the adapter calls the ERP, so the rate limit has one place to be enforced.
- The canonical order contract stays outside the iPaaS.

<a id="sec-risk_themes"></a>

# Risk Themes

- **Load that reaches the ERP** threatens *One system of record*: the drain rate after an outage and a redelivered order both land on the ERP.
- **Platform-specific mappings** threaten *Exit*: every partner added deepens the lock-in, and the exit plan has not been exercised.
- **Shared partner access** threatens *Partner reach*: revoking one leaked credential would stop both partner flows.
- **Unowned operations** threaten *One system of record*: differences and backlogs that nobody watches turn into a second, silent ledger.

<a id="sec-sensitivity_points_and_trade_offs"></a>

# Sensitivity Points and Trade-offs

- **Sensitivity point**: the adapter's drain rate. Raising it shortens the backlog after an outage but risks the ERP's stability. At 20 a minute the longest outage of last year drains in a quarter of an hour, so there is no reason to raise it.
- **Trade-off**: the iPaaS reduces delivery time for partner connectivity, but mappings become platform-specific and per-transaction pricing grows with volume [1].
- **Trade-off**: stock shown in the store is approximate while orders wait; the business accepts availability bands in exchange for an always-open store.

<a id="sec-recommendations"></a>

# Recommendations

1. Cap the adapter's drain rate in configuration and test a long ERP outage before cut-over.
2. Write the order identifier as the ERP's external document number, and treat a duplicate answer as success.
3. Keep mappings in version control and promote them through environments.
4. Give each partner flow its own identity.
5. Exercise the exit plan once before go-live.
6. Name an owner for each kind of reconciliation difference.
7. Alert on outbox age and on the adapter's rate.
8. Model the iPaaS cost at three years' volume.
9. Load test order acknowledgment without the ERP.
10. Alert on every dead-lettered partner document, and name who repairs it.

The eleventh finding, AR-06, needs no action beyond the availability bands already in the design: the business has accepted it.

<a id="sec-action_plan"></a>

# Action Plan

<a id="tbl-actions"></a>**Table 7.** Actions agreed in the review

| Finding | Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| AR-01 | Cap and test the drain rate | Order team | 2027-04-09 | Open |
| AR-02 | Idempotent ERP writes | Order team | 2027-04-09 | Open |
| AR-03 | Mapping promotion pipeline | Integration team | 2027-02-26 | Open |
| AR-04 | One identity per partner flow | Infrastructure team | 2027-03-15 | Open |
| AR-05 | Dead-letter alert and named owner | Integration team | 2027-03-15 | Open |
| AR-07 | Export mappings and interfaces | Integration team | 2027-05-21 | Open |
| AR-08 | Reconciliation ownership | Finance director | 2027-03-15 | Open |
| AR-09 | Outbox and rate alerts | Order team | 2027-04-09 | Open |
| AR-10 | iPaaS cost model | Integration architecture | 2027-04-30 | Open |
| AR-11 | Acknowledgment load test | Order team | 2027-04-09 | Open |

An action closes with evidence, not a status change: a test report for AR-01, AR-02 and AR-11; a merged pipeline and one promoted mapping for AR-03; the identity list for AR-04; a malformed test document that alerts its owner for AR-05; an alert fired in test for AR-09; a signed ownership table for AR-08.

<a id="sec-follow_up"></a>

# Follow-up

The board meets again on 2027-04-16, before the go/no-go for online orders, to check the evidence for the four conditions. If a condition is open, the first live order waits for it. The architecture contract carries the conditions as commitments of the order team and the finance director, who sign it.

<a id="sec-annexes"></a>

# Annexes

The scenario worksheets and the migration plan's views used in the review are kept with the review record.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.
