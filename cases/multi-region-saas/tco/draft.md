# Total Cost of Ownership: EU Records Recovery Strategy

*Warm standby against active-active for the EU records service*

2026-03-20
<a id="sec-executive_summary"></a>

# Executive Summary

The EU records service needs a regional recovery strategy. Two are compared over five years: a warm standby in the EU secondary region, and active-active across both EU regions. Active-active costs more than twice as much, and the extra outage cost it avoids is smaller than the extra cost. The recommendation is the warm standby, reviewed if tenants require a shorter recovery point.

| Measure | Warm standby | Active-active | Difference |
| :--- | ---: | ---: | ---: |
| Five-year cost | EUR 750,000 | EUR 1,700,000 | EUR 950,000 |
| Five-year cost, discounted at 8% | EUR 606,550 | EUR 1,395,541 | EUR 788,991 |
| Avoided outage cost, five years | EUR 750,000 | EUR 925,000 | EUR 175,000 |
| Avoided outage cost, discounted at 8% | EUR 598,906 | EUR 738,651 | EUR 139,745 |

Active-active spends about EUR 950,000 more to avoid about EUR 175,000 more of outage cost [1]. It would pay only if a regional EU outage were expected about 1.4 times a year, against the once in four years this model assumes.

The warm standby does not quite pay for itself either: discounted, it costs about EUR 8,000 more than the outage cost it avoids. The reason to buy it is the objective of one hour, which tenants require in their contracts and which backup and restore cannot meet.

Every amount in this document is illustrative. The handbook compares recovery strategies by relative cost only: backup and restore is the cheapest, warm standby medium, active-active the highest [2].

This document follows [FinOps Framework cost categories](https://www.finops.org/framework/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_assumptions"></a>

# Scope and Assumptions

- **In scope:** the costs that differ between the two strategies for the EU records service: capacity in the EU secondary region, replication traffic, the engineering to build the strategy, and the drills that prove it.
- **Out of scope:** the EU primary region, the UK region and the control plane, which are the same in both scenarios.
- **Benefit:** the outage cost each strategy avoids, estimated from the recovery time and data loss it allows.
- The amounts, the horizon and the discount rate are illustrative and listed in the case's assumptions.
- A third strategy, backup and restore for EU records, is the baseline against which outage cost is avoided. It is not a candidate: it restores in about six hours and misses the EU records objective of one hour, which tenants' contracts will carry. Keeping only the baseline would save EUR 606,550 and lose the contracts that require the objective.

<a id="sec-cost_model"></a>

# Cost Model

Costs are in euros, over five years, discounted at 8% (illustrative). Engineering to build the strategy is capital expenditure; capacity, traffic and drills are operating expenditure.

| Category | Warm standby | Active-active | Why they differ |
| :--- | :--- | :--- | :--- |
| Secondary region capacity | Scaled-down API and replica, EUR 96,000 a year | Full capacity, EUR 210,000 a year | Active-active serves half the traffic in each region all the time |
| Replication traffic | EUR 18,000 a year | EUR 30,000 a year | Writes replicate both ways |
| Engineering | Failover automation, EUR 60,000 | Multi-region writes and conflict handling, EUR 320,000 over two years | Conflict handling touches every write path, identity and the data model |
| Operations | Drills, EUR 24,000 a year | Drills and conflict reviews, EUR 36,000 a year | Conflicts need people to review them |
| People | Same platform team | Same team, with more of its time on the second write region | Not priced separately; partly inside operations |

The amounts are illustrative [1].

<a id="sec-scenarios_compared"></a>

# Scenarios Compared

<a id="tbl-tco-comparison"></a>**Table 3.** Scenario comparison

| Scenario | Total cost | NPV | Total benefits | ROI | Payback (year) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Warm standby | €750,000.00 | €606,549.54 | €750,000.00 | 0.0% | 5 |
| Active-active | €1,700,000.00 | €1,395,540.78 | €925,000.00 | -45.6% | — |

<a id="tbl-tco-1"></a>**Table 4.** Warm standby — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €60,000.00 | €138,000.00 | €198,000.00 | €198,000.00 |
| 2 | €0.00 | €138,000.00 | €138,000.00 | €336,000.00 |
| 3 | €0.00 | €138,000.00 | €138,000.00 | €474,000.00 |
| 4 | €0.00 | €138,000.00 | €138,000.00 | €612,000.00 |
| 5 | €0.00 | €138,000.00 | €138,000.00 | €750,000.00 |
| **Total** | **€60,000.00** | **€690,000.00** | **€750,000.00** | **€750,000.00** |

<a id="tbl-tco-2"></a>**Table 5.** Active-active — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €280,000.00 | €276,000.00 | €556,000.00 | €556,000.00 |
| 2 | €40,000.00 | €276,000.00 | €316,000.00 | €872,000.00 |
| 3 | €0.00 | €276,000.00 | €276,000.00 | €1,148,000.00 |
| 4 | €0.00 | €276,000.00 | €276,000.00 | €1,424,000.00 |
| 5 | €0.00 | €276,000.00 | €276,000.00 | €1,700,000.00 |
| **Total** | **€320,000.00** | **€1,380,000.00** | **€1,700,000.00** | **€1,700,000.00** |

- **Warm standby** keeps a scaled-down API and an asynchronous replica running and promotes them on failover. Recovery takes minutes and loses seconds to minutes of data [2].
- **Active-active** runs the secondary region at full capacity and writes in both regions. Recovery time and data loss approach zero, but multi-region writes require conflict handling [2], which is most of its engineering cost.

<a id="sec-benefits_and_roi"></a>

# Benefits and ROI

Both strategies avoid the cost of a long EU outage. Active-active avoids more, because it removes the failover time and the records lost to asynchronous replication, but the difference is smaller than its extra cost over the horizon.

The avoided outage cost is an expected value, built as follows [1]:

| Input | Backup and restore (baseline) | Warm standby | Active-active |
| :--- | ---: | ---: | ---: |
| Regional EU outages a year | 0.25 | 0.25 | 0.25 |
| Hours down per outage | 6 | 1 | about 0 |
| Cost per hour down (credits, penalties, support) | EUR 100,000 | EUR 100,000 | EUR 100,000 |
| Cost of records re-entered per outage | EUR 140,000 | EUR 40,000 | 0 |
| Expected cost a year | EUR 185,000 | EUR 35,000 | 0 |
| Avoided against the baseline, a year | — | EUR 150,000 | EUR 185,000 |

Neither figure counts a lost tenant. One large regulated tenant leaving after an outage would weigh more than the whole difference; that argues for having a tested regional recovery, which both strategies give, not for active-active in particular.

<a id="sec-sensitivity_and_risks"></a>

# Sensitivity and Risks

| Change | Effect on the comparison |
| :--- | :--- |
| Outages twice as frequent (one every two years) | Active-active's extra benefit doubles to EUR 350,000; still far below its extra cost |
| Cost per hour down doubles | Extra benefit about EUR 300,000; warm standby still preferred |
| Active-active engineering 50% higher | Extra cost about EUR 1.1 million |
| About 1.4 regional outages a year | Break-even: active-active avoids EUR 140,000 more per outage and costs EUR 190,000 more a year |
| A tenant tier contracts for RPO near zero | The question changes from cost to obligation; repeat the comparison for that tier only |

- If tenants require a recovery point near zero, the avoided outage cost of active-active rises and the comparison has to be repeated.
- The active-active engineering estimate carries the most uncertainty: writes, identity, replication and failover all become harder [3].
- If the two EU regions do not fail independently (risk register A-01), neither strategy delivers its benefit.

<a id="sec-recommendation"></a>

# Recommendation

Adopt the warm standby for the EU records service. Revisit active-active when a tenant tier requires a shorter recovery point, or when a drill shows that the warm standby misses its recovery objective.

The budget for the board meeting of 26 March 2026 is the warm standby's: EUR 60,000 to build and EUR 138,000 a year to run, drills included [1]. The first failover drill, planned for September, has to show that the money buys the objective.

<a id="sec-annexes"></a>

# Annexes

The line items are in `data/costs.csv` and `data/benefits.csv`. The recovery objectives they assume are in the BCDR plan.

# References

1. DocForge solutions architecture examples (2026). *Multi-region SaaS case: illustrative assumptions (cases/multi-region-saas/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 12.4.2: Disaster recovery and data protection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.2: Multi-region SaaS resilience*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
