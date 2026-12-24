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
date: "2026-03-20"
data:
  costs: "data/costs.csv"
  benefits: "data/benefits.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Principal architect"
  reviewers:
    - "Finance business partner"
    - "Head of reliability engineering"
  approvers:
    - "Chief executive officer"
  history:
    - version: "1.0.0"
      date: "2026-03-06"
      author: "Principal architect"
      changes: "First approved version"
    - version: "1.1.0"
      date: "2026-03-20"
      author: "Principal architect"
      changes: "Headline comparison; cost categories with reasons; how the avoided outage cost is built; sensitivity table; break-even; budget asked"
---

# Executive Summary {#sec-executive_summary}

The EU records service needs a regional recovery strategy. Two are compared over five years: a warm standby in the EU secondary region, and active-active across both EU regions. Active-active costs more than twice as much, and the extra outage cost it avoids is smaller than the extra cost. The recommendation is the warm standby, reviewed if tenants require a shorter recovery point.

| Measure | Warm standby | Active-active | Difference |
| :--- | ---: | ---: | ---: |
| Five-year cost | EUR 750,000 | EUR 1,700,000 | EUR 950,000 |
| Five-year cost, discounted at 8% | EUR 606,550 | EUR 1,395,541 | EUR 788,991 |
| Avoided outage cost, five years | EUR 750,000 | EUR 925,000 | EUR 175,000 |
| Avoided outage cost, discounted at 8% | EUR 598,906 | EUR 738,651 | EUR 139,745 |

Active-active spends about EUR 950,000 more to avoid about EUR 175,000 more of outage cost [@mrsaas-assumptions]. It would pay only if a regional EU outage were expected about 1.4 times a year, against the once in four years this model assumes.

The warm standby does not quite pay for itself either: discounted, it costs about EUR 8,000 more than the outage cost it avoids. The reason to buy it is the objective of one hour, which tenants require in their contracts and which backup and restore cannot meet.

Every amount in this document is illustrative. The handbook compares recovery strategies by relative cost only: backup and restore is the cheapest, warm standby medium, active-active the highest [@mrsaas-handbook-12-4-2].

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

- **In scope:** the costs that differ between the two strategies for the EU records service: capacity in the EU secondary region, replication traffic, the engineering to build the strategy, and the drills that prove it.
- **Out of scope:** the EU primary region, the UK region and the control plane, which are the same in both scenarios.
- **Benefit:** the outage cost each strategy avoids, estimated from the recovery time and data loss it allows.
- The amounts, the horizon and the discount rate are illustrative and listed in the case's assumptions.
- A third strategy, backup and restore for EU records, is the baseline against which outage cost is avoided. It is not a candidate: it restores in about six hours and misses the EU records objective of one hour, which tenants' contracts will carry. Keeping only the baseline would save EUR 606,550 and lose the contracts that require the objective.

# Cost Model {#sec-cost_model}

Costs are in euros, over five years, discounted at 8% (illustrative). Engineering to build the strategy is capital expenditure; capacity, traffic and drills are operating expenditure.

| Category | Warm standby | Active-active | Why they differ |
| :--- | :--- | :--- | :--- |
| Secondary region capacity | Scaled-down API and replica, EUR 96,000 a year | Full capacity, EUR 210,000 a year | Active-active serves half the traffic in each region all the time |
| Replication traffic | EUR 18,000 a year | EUR 30,000 a year | Writes replicate both ways |
| Engineering | Failover automation, EUR 60,000 | Multi-region writes and conflict handling, EUR 320,000 over two years | Conflict handling touches every write path, identity and the data model |
| Operations | Drills, EUR 24,000 a year | Drills and conflict reviews, EUR 36,000 a year | Conflicts need people to review them |
| People | Same platform team | Same team, with more of its time on the second write region | Not priced separately; partly inside operations |

The amounts are illustrative [@mrsaas-assumptions].

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

- **Warm standby** keeps a scaled-down API and an asynchronous replica running and promotes them on failover. Recovery takes minutes and loses seconds to minutes of data [@mrsaas-handbook-12-4-2].
- **Active-active** runs the secondary region at full capacity and writes in both regions. Recovery time and data loss approach zero, but multi-region writes require conflict handling [@mrsaas-handbook-12-4-2], which is most of its engineering cost.

# Benefits and ROI {#sec-benefits_and_roi}

Both strategies avoid the cost of a long EU outage. Active-active avoids more, because it removes the failover time and the records lost to asynchronous replication, but the difference is smaller than its extra cost over the horizon.

The avoided outage cost is an expected value, built as follows [@mrsaas-assumptions]:

| Input | Backup and restore (baseline) | Warm standby | Active-active |
| :--- | ---: | ---: | ---: |
| Regional EU outages a year | 0.25 | 0.25 | 0.25 |
| Hours down per outage | 6 | 1 | about 0 |
| Cost per hour down (credits, penalties, support) | EUR 100,000 | EUR 100,000 | EUR 100,000 |
| Cost of records re-entered per outage | EUR 140,000 | EUR 40,000 | 0 |
| Expected cost a year | EUR 185,000 | EUR 35,000 | 0 |
| Avoided against the baseline, a year | — | EUR 150,000 | EUR 185,000 |

Neither figure counts a lost tenant. One large regulated tenant leaving after an outage would weigh more than the whole difference; that argues for having a tested regional recovery, which both strategies give, not for active-active in particular.

# Sensitivity and Risks {#sec-sensitivity_and_risks}

| Change | Effect on the comparison |
| :--- | :--- |
| Outages twice as frequent (one every two years) | Active-active's extra benefit doubles to EUR 350,000; still far below its extra cost |
| Cost per hour down doubles | Extra benefit about EUR 300,000; warm standby still preferred |
| Active-active engineering 50% higher | Extra cost about EUR 1.1 million |
| About 1.4 regional outages a year | Break-even: active-active avoids EUR 140,000 more per outage and costs EUR 190,000 more a year |
| A tenant tier contracts for RPO near zero | The question changes from cost to obligation; repeat the comparison for that tier only |

- If tenants require a recovery point near zero, the avoided outage cost of active-active rises and the comparison has to be repeated.
- The active-active engineering estimate carries the most uncertainty: writes, identity, replication and failover all become harder [@mrsaas-handbook-a2].
- If the two EU regions do not fail independently (risk register A-01), neither strategy delivers its benefit.

# Recommendation {#sec-recommendation}

Adopt the warm standby for the EU records service. Revisit active-active when a tenant tier requires a shorter recovery point, or when a drill shows that the warm standby misses its recovery objective.

The budget for the board meeting of 26 March 2026 is the warm standby's: EUR 60,000 to build and EUR 138,000 a year to run, drills included [@mrsaas-assumptions]. The first failover drill, planned for September, has to show that the money buys the objective.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv` and `data/benefits.csv`. The recovery objectives they assume are in the BCDR plan.
