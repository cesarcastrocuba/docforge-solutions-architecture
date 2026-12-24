---
title: "Architecture Review: Distributor Order Integration"
subtitle: "Order service, ERP adapter and partner flows"
doc_type: "arch-review"
system: "Distributor order integration"
review_date: "2026-12-02"
reviewers:
  - "Lead reviewer (enterprise architecture)"
  - "Security engineering"
  - "ERP operations"
scope: "Order service, ERP adapter, reconciliation and iPaaS partner flows"
method: "atam"
language: "en"
date: "2026-12-05"
diagram_style: "outline"
data:
  findings: "data/findings.csv"
  utility_tree: "data/utility-tree.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Architecture review board"
  reviewers:
    - "Lead reviewer"
    - "Security engineering"
  approvers:
    - "Head of IT"
  history:
    - version: "1.0.0"
      date: "2026-12-02"
      author: "Lead reviewer"
      changes: "Review of the integration design before the first wave"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Lead reviewer"
      changes: "Verdict and conditions; participants and agenda; evidence per scenario; findings on reconciliation ownership, monitoring, iPaaS cost and load; follow-up review"
---

# Executive Summary {#sec-executive_summary}

The design keeps the ERP's limits away from the customer: orders are accepted into the order service's store and published through an outbox, and a single ERP adapter is the only component allowed to call the ERP [@erp-handbook-a6]. The review found two critical issues, both in the adapter: a drain after an ERP outage can exceed the agreed rate limit, and a redelivered order could be written twice. Neither changes the architecture, but both must close before cut-over. Severities, owners and due dates are a judgement for this example [@erp-assumptions].

**Verdict: approved with conditions.** The board approves the design for build. Wave 3 may be built, but may not take a live order until AR-01, AR-02, AR-08 and AR-09 are closed with the evidence the action plan names. Eleven findings in all: two critical, four high, four medium, one low.

| Question the sponsor asked | Answer |
| :--- | :--- |
| Does the store stay open when the ERP is down? | Yes, by design: orders wait in the outbox |
| Is the ERP protected from load? | Not yet: the drain rate is not capped (AR-01) |
| Is any order written twice or lost? | Not once AR-02 closes; reconciliation catches the rest, if it has an owner (AR-08) |
| Can the company leave the iPaaS? | In principle; the exit has not been exercised (AR-07) |

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

The review followed the SEI Architecture Tradeoff Analysis Method (ATAM). Quality attributes use the ISO/IEC 25010:2023 vocabulary. The review covered the order service, the ERP adapter, reconciliation and the iPaaS partner flows; it did not cover the ERP itself or the online store's front end.

| Step | Date | Participants |
| :--- | :--- | :--- |
| Presentation of business drivers | 2026-11-24 | Managing director, finance director, head of customer service |
| Presentation of the architecture | 2026-11-24 | Solutions architect, order team lead, integration team lead |
| Utility tree and scenario ranking | 2026-11-25 | Board with the ERP team lead and the iPaaS owner |
| Analysis of the high-importance scenarios | 2026-11-26 to 2026-11-27 | Board, solutions architect, order team |
| Findings and verdict | 2026-12-02 | Board |

Evidence the board read: the working draft of the migration plan with its target and transition views, the canonical order contract, the adapter's design note and the log of its proof of concept, the iPaaS tenant's mapping list, and the ERP team's note on the load its vendor adapter can take.

The board walked the scenarios below against the migration plan's target view. @fig-adapter-focus shows the part of the estate around the ERP adapter. Findings are recorded in @tbl-review-findings and counted in @tbl-review-summary.

```diagram
type: deployment
id: fig-adapter-focus
title: "Around the ERP adapter"
alt: "The ERP adapter reads the outbox in the order store and submits orders through the vendor adapter, which writes them to the ERP."
orientation: landscape
spacing: compact
relation_labels: technology
model: ../model/erp.yaml
view: {level: 3, focus: adapter}
```

# Business Drivers {#sec-business_drivers}

- **Always open**: the store takes orders when the ERP is down.
- **One system of record**: the ERP keeps inventory and invoices for at least three more years [@erp-handbook-a6].
- **Partner reach**: two logistics partners exchange shipment updates without manual work.
- **Exit**: the company can leave the iPaaS without rebuilding the order path.

# Architectural Approaches {#sec-architectural_approaches}

- **Transactional outbox**: the store records an order and its message together, which serves availability when the ERP is down.
- **Single ERP adapter**: one component calls the ERP, which serves reliability because the rate limit has one place to be enforced.
- **Idempotent writes**: the adapter writes by order identifier, which serves reliability under redelivery.
- **Dead-letter path**: a document that cannot be processed leaves the main flow, which serves reliability.
- **iPaaS for partner connectivity**: managed connectors and mappings, which serve time to deliver partner flows.
- **Canonical order contract outside the iPaaS**: the contract the store and the adapter share, which serves portability.

# Quality Attribute Utility Tree {#sec-quality_attribute_utility_tree}

Each scenario is ranked by its importance to the business and by how hard it is to achieve: high (H), medium (M) or low (L). The review analysed the high-importance scenarios first.

<!-- utility-tree -->

# Scenarios Analysed {#sec-scenarios_analysed}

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

: Scenarios used in the review {#tbl-scenarios}

What the analysis found per scenario:

- **UT-01**: in the proof of concept the adapter read the outbox as fast as it could after a pause. The limit is written in the design as an average, not as a ceiling on the drain. A six-hour outage in the working day holds back about 300 orders. Sent at once, they are fifteen minutes of the ERP's work arriving in seconds (AR-01) [@erp-assumptions]; within the limit, they drain in about fifteen minutes and nobody notices.
- **UT-02**: the outbox relay delivers at least once. The design checks for an existing order only in the adapter's own log, so a crash between the ERP write and the log write would repeat the order (AR-02). The ERP can refuse a repeated external document number, and the design should use that.
- **UT-03**: a malformed document leaves the main flow, but nobody is told and nobody is named to repair it. A shipment update could wait there unseen (AR-05).
- **UT-04**: the design gives both partner flows one iPaaS connection credential (AR-04).
- **UT-05**: two of the existing payroll mappings were edited directly in production last quarter; the same tenant would hold the partner mappings (AR-03).
- **UT-06**: ranked low, so the board only asked for the evidence. Nobody has exported a mapping yet (AR-07), and nobody has priced the platform at three years' volume (AR-10).
- **UT-07**: the acknowledgment never touches the ERP, so the target is plausible, but no load test shows it (AR-11).
- **UT-08**: the design has no alert on outbox age (AR-09).
- **UT-09**: the design names no reader for the reconciliation report (AR-08).

# Findings {#sec-findings}

The findings are ordered by severity. Each names the affected quality attribute, an owner and a recommendation.

<!-- review-findings -->

The summary counts findings by severity and status.

<!-- review-summary -->

# Risks and Non-Risks {#sec-risks_and_non_risks}

**Risks**

- The adapter's drain rate is the one place where the ERP's limits can still reach production.
- Mappings that live only in the iPaaS deepen lock-in with every partner added [@erp-handbook-a6].

**Non-risks**

- The outbox decouples order acceptance from the ERP, so an ERP outage does not stop the store.
- Only the adapter calls the ERP, so the rate limit has one place to be enforced.
- The canonical order contract stays outside the iPaaS.

# Risk Themes {#sec-risk_themes}

- **Load that reaches the ERP** threatens *One system of record*: the drain rate after an outage and a redelivered order both land on the ERP.
- **Platform-specific mappings** threaten *Exit*: every partner added deepens the lock-in, and the exit plan has not been exercised.
- **Shared partner access** threatens *Partner reach*: revoking one leaked credential would stop both partner flows.
- **Unowned operations** threaten *One system of record*: differences and backlogs that nobody watches turn into a second, silent ledger.

# Sensitivity Points and Trade-offs {#sec-sensitivity_points_and_trade_offs}

- **Sensitivity point**: the adapter's drain rate. Raising it shortens the backlog after an outage but risks the ERP's stability. At 20 a minute the longest outage of last year drains in a quarter of an hour, so there is no reason to raise it.
- **Trade-off**: the iPaaS reduces delivery time for partner connectivity, but mappings become platform-specific and per-transaction pricing grows with volume [@erp-handbook-a6].
- **Trade-off**: stock shown in the store is approximate while orders wait; the business accepts availability bands in exchange for an always-open store.

# Recommendations {#sec-recommendations}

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

# Action Plan {#sec-action_plan}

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

: Actions agreed in the review {#tbl-actions}

An action closes with evidence, not a status change: a test report for AR-01, AR-02 and AR-11; a merged pipeline and one promoted mapping for AR-03; the identity list for AR-04; a malformed test document that alerts its owner for AR-05; an alert fired in test for AR-09; a signed ownership table for AR-08.

# Follow-up {#sec-follow_up}

The board meets again on 2027-04-16, before the go/no-go for online orders, to check the evidence for the four conditions. If a condition is open, the first live order waits for it. The architecture contract carries the conditions as commitments of the order team and the finance director, who sign it.

# Annexes {#sec-annexes}

The scenario worksheets and the migration plan's views used in the review are kept with the review record.
