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
date: "2026-12-02"
diagram_style: "outline"
data:
  findings: "data/findings.csv"
document_control:
  version: "1.0.0"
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
---

# Executive Summary {#sec-executive_summary}

The design keeps the ERP's limits away from the customer: orders are accepted into the order service's store and published through an outbox, and a single ERP adapter is the only component allowed to call the ERP [@erp-handbook-a6]. The review found two critical issues, both in the adapter: a drain after an ERP outage can exceed the agreed rate limit, and a redelivered order could be written twice. Neither changes the architecture, but both must close before cut-over. Severities, owners and due dates are a judgement for this example [@erp-assumptions].

# Scope and Method {#sec-scope_and_method}

The review followed the SEI Architecture Tradeoff Analysis Method (ATAM). Quality attributes use the ISO/IEC 25010:2023 vocabulary. The review covered the order service, the ERP adapter, reconciliation and the iPaaS partner flows; it did not cover the ERP itself or the online store's front end.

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

# Quality Attribute Utility Tree {#sec-quality_attribute_utility_tree}

- **Reliability**
  - *Outage drain*: after an ERP outage the backlog drains within the agreed rate limit. Priority: high.
  - *Exactly-once effect*: a redelivered order is written to the ERP once. Priority: high.
  - *Poison documents*: a malformed partner document never blocks other documents. Priority: medium.
- **Security**
  - *Partner isolation*: a leaked credential reaches one partner flow only. Priority: high.
- **Maintainability**
  - *Mapping change*: a mapping change reaches production through test environments. Priority: high.
- **Portability**
  - *Exit*: mappings and interface definitions can be exported and rebuilt elsewhere. Priority: low.

# Scenarios Analysed {#sec-scenarios_analysed}

| Scenario | Attribute | Stimulus | Response | Measure |
| :--- | :--- | :--- | :--- | :--- |
| S-01 | Reliability | The ERP is down for several hours | Orders wait in the outbox, then drain | Drain within the agreed rate limit |
| S-02 | Reliability | The adapter receives an order twice | The ERP holds one order | One ERP order per order identifier |
| S-03 | Maintainability | A partner changes its document format | The mapping changes in test first | No direct edit in production |
| S-04 | Reliability | A partner sends a malformed document | It goes to the dead-letter path | An owner is alerted |

: Scenarios used in the review {#tbl-scenarios}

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

# Sensitivity Points and Trade-offs {#sec-sensitivity_points_and_trade_offs}

- **Sensitivity point**: the adapter's drain rate. Raising it shortens the backlog after an outage but risks the ERP's stability.
- **Trade-off**: the iPaaS reduces delivery time for partner connectivity, but mappings become platform-specific and per-transaction pricing grows with volume [@erp-handbook-a6].
- **Trade-off**: stock shown in the store is approximate while orders wait; the business accepts availability bands in exchange for an always-open store.

# Recommendations {#sec-recommendations}

1. Cap the adapter's drain rate in configuration and test a long ERP outage before cut-over.
2. Write idempotently to the ERP using the order identifier.
3. Keep mappings in version control and promote them through environments.
4. Give each partner flow its own identity.
5. Exercise the exit plan once before go-live.

# Action Plan {#sec-action_plan}

| Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- |
| Cap and test the drain rate | Order team | 2027-03-31 | Open |
| Idempotent ERP writes | Order team | 2027-03-31 | In progress |
| Mapping promotion pipeline | Integration team | 2027-02-28 | Open |
| One identity per partner flow | Platform team | 2027-02-28 | Open |
| Export mappings and interfaces | Integration architecture | 2027-06-25 | Open |

: Actions agreed in the review {#tbl-actions}

# Annexes {#sec-annexes}

The scenario worksheets and the migration plan's views used in the review are kept with the review record.
