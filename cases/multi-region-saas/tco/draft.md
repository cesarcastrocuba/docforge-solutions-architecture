---
title: "Total Cost of Ownership: EU Records Recovery Strategy"
doc_type: tco
subtitle: "Warm standby against active-active for the EU records service"
currency: "EUR"
horizon_years: 5
discount_rate: 8.0
scenarios:
  - "Warm standby"
  - "Active-active"
language: en
date: "2026-12-03"
data:
  costs: "data/costs.csv"
  benefits: "data/benefits.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Finance business partner"
    - "Head of reliability engineering"
  approvers:
    - "Chief technology officer"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Principal architect"
      changes: "First approved version"
---

# Executive Summary {#sec-executive_summary}

The EU records service needs a regional recovery strategy. Two are compared over five years: a warm standby in the EU secondary region, and active-active across both EU regions. Active-active costs more than twice as much, and the extra outage cost it avoids is smaller than the extra cost. The recommendation is the warm standby, reviewed if tenants require a shorter recovery point.

Every amount in this document is illustrative. The handbook compares recovery strategies by relative cost only: backup and restore is the cheapest, warm standby medium, active-active the highest [@mrsaas-handbook-12-4-2].

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

- **In scope:** the costs that differ between the two strategies for the EU records service: capacity in the EU secondary region, replication traffic, the engineering to build the strategy, and the drills that prove it.
- **Out of scope:** the EU primary region, the UK region and the control plane, which are the same in both scenarios.
- **Benefit:** the outage cost each strategy avoids, estimated from the recovery time and data loss it allows.
- The amounts, the horizon and the discount rate are illustrative and listed in the case's assumptions.

# Cost Model {#sec-cost_model}

Costs are in euros, over five years, discounted at 8% (illustrative). Engineering to build the strategy is capital expenditure; capacity, traffic and drills are operating expenditure.

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

- **Warm standby** keeps a scaled-down API and an asynchronous replica running and promotes them on failover. Recovery takes minutes and loses seconds to minutes of data [@mrsaas-handbook-12-4-2].
- **Active-active** runs the secondary region at full capacity and writes in both regions. Recovery time and data loss approach zero, but multi-region writes require conflict handling [@mrsaas-handbook-12-4-2], which is most of its engineering cost.

# Benefits and ROI {#sec-benefits_and_roi}

Both strategies avoid the cost of a long EU outage. Active-active avoids more, because it removes the failover time and the records lost to asynchronous replication, but the difference is smaller than its extra cost over the horizon.

# Sensitivity and Risks {#sec-sensitivity_and_risks}

- If tenants require a recovery point near zero, the avoided outage cost of active-active rises and the comparison has to be repeated.
- The active-active engineering estimate carries the most uncertainty: writes, identity, replication and failover all become harder [@mrsaas-handbook-a2].
- If the two EU regions do not fail independently (risk register A-01), neither strategy delivers its benefit.

# Recommendation {#sec-recommendation}

Adopt the warm standby for the EU records service. Revisit active-active when a tenant tier requires a shorter recovery point, or when a drill shows that the warm standby misses its recovery objective.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv` and `data/benefits.csv`. The recovery objectives they assume are in the BCDR plan.
