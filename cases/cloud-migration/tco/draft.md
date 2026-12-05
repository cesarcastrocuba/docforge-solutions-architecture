---
title: "Total Cost of Ownership: Claims Service"
subtitle: "Staying on AWS against consolidating on Azure, over five years"
doc_type: tco
currency: EUR
horizon_years: 5
scenarios:
  - "Stay on AWS"
  - "Consolidate on Azure"
language: en
date: "2026-12-05"
data:
  costs: "data/costs.csv"
document_control:
  version: "1.1.0"
  status: "Review"
  owner: "Claims platform architecture"
  reviewers:
    - "Finance business partner, IT"
    - "Group cloud platform lead"
  approvers:
    - "Head of claims IT"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Claims platform architecture"
      changes: "Both scenarios over five years, ready for review"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Claims platform architecture"
      changes: "Every cost category stated; exit plan priced in both scenarios; scenarios, break-even and the operating-model sensitivity"
---

# Executive Summary {#sec-executive_summary}

Over five years, consolidating the claims service on Azure costs about EUR 48,000 more than staying on AWS, out of about EUR 2.3 million for either scenario. The move pays EUR 468,400 once, for the migration, the egress and six months of running both estates, and then saves EUR 84,000 a year, so run cost alone pays it back in the sixth year. The case for the move is therefore not run cost: it is one cloud for the group's contracts, operations and exit plan, which the ADR records. This TCO shows what that consolidation costs. All figures are illustrative [@cloudmig-assumptions].

The answer is sensitive to one thing above all: how long both estates run. Each month beyond six adds EUR 38,000. It is not sensitive to egress, and it turns in Azure's favour if consolidation frees even half a person's operating time (see the sensitivity section).

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The comparison covers the six workloads of the claims service, over five years from January 2027; the handbook asks for a multi-year TCO, commonly over three to five years, with the same categories for every option [@cloudmig-handbook-18-2-3]. Five years matches the horizon of the group's infrastructure plans and covers the payback question.

- Run cost on AWS today is EUR 38,000 a month, and the Azure target EUR 31,000 a month; the saving comes from the group's consolidated contracts and fewer licences [@cloudmig-assumptions].
- Both estates run for six months during the move, and Azure is paid in full from January, which overstates year 1 slightly [@cloudmig-handbook-18-1-4].
- The migration takes about 2,000 engineering hours at EUR 120, and data egress from AWS is about EUR 400 for 4.6 TB [@cloudmig-assumptions].
- The exit plan DORA requires costs about EUR 12,000 a year in either scenario: quarterly exports and one restore test a year outside the provider [@cloudmig-assumptions].
- Prices are held flat; no discount rate is applied, so the totals are undiscounted. At a discount rate of a few percent the ranking does not change, because the difference is small and mostly in year 1.

Out of scope: the claims process, the group's landing zone, which already exists, and the cost of the group reporting service, which already runs.

# Cost Model {#sec-cost_model}

Costs are in euros. The migration effort is capital expenditure; run cost, egress and the exit plan are operating expenditure. Every category of the handbook's table is stated for both scenarios, priced or not, so a reader can see what was left out and why [@cloudmig-handbook-18-2-3].

| Category | Stay on AWS | Consolidate on Azure | How it is treated |
| :--- | :--- | :--- | :--- |
| Build | None | Included in the migration effort | The target is replatformed, not rebuilt |
| Run (infrastructure and licences) | EUR 38,000 a month | EUR 31,000 a month, after six months of both | Priced; licences are inside run cost |
| People | The claims team and a second-cloud operating model | The claims team on the group's operating model | Not priced in the base case: no role is removed; see sensitivity |
| Migration | None | About 2,000 hours at EUR 120, and egress | Priced |
| Parallel run | None | Six months of AWS beside Azure | Priced |
| Exit | Exit plan for AWS, required either way | Exit plan for Azure | Priced equally in both |
| Risk | Audit finding stays open until an AWS exit plan exists | Overrun of the parallel run | Covered by the sensitivity and the risk register |

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

| Year | Stay on AWS | Consolidate on Azure | Difference |
| :--- | ---: | ---: | ---: |
| 1 | 468,000 | 852,400 | +384,400 |
| 2 | 468,000 | 384,000 | −84,000 |
| 3 | 468,000 | 384,000 | −84,000 |
| 4 | 468,000 | 384,000 | −84,000 |
| 5 | 468,000 | 384,000 | −84,000 |
| Total | 2,340,000 | 2,388,400 | +48,400 |

# Benefits and ROI {#sec-benefits_and_roi}

| Measure | Value |
| :--- | :--- |
| One-off cost of the move | EUR 468,400 (migration, egress and six months of AWS) |
| Saving per year after the move | EUR 84,000 |
| Payback on run cost alone | In the sixth year, after this horizon |
| Five-year difference | EUR 48,400 more for Azure |

The benefits that decide the case are not priced here: one cloud provider instead of two for the group, one operating model and one landing zone, and an exit plan that DORA asks for written once for the group instead of twice [@cloudmig-handbook-18-2-4]. They are real but hard to price honestly, so the TCO states them and lets the steering committee weigh them against EUR 48,400.

# Sensitivity and Risks {#sec-sensitivity_and_risks}

| Change | Five-year difference | Ranking |
| :--- | ---: | :--- |
| Base case | +48,400 | Staying is cheaper |
| Both estates run three months longer | +162,400 | Staying is cheaper |
| Azure costs EUR 34,000 a month | +228,400 | Staying is cheaper |
| Migration effort 10% higher | +72,400 | Staying is cheaper |
| Egress doubles | +48,800 | Staying is cheaper |
| Consolidation frees half a person's operating time from year 2 | −131,600 | Moving is cheaper |

- **Both estates run longer.** Each extra month on AWS adds EUR 38,000. Three extra months would make the five-year difference about EUR 162,000.
- **The Azure saving is smaller.** If Azure costs EUR 34,000 a month instead of 31,000, the saving falls to EUR 48,000 a year and the five-year difference grows to about EUR 228,000.
- **The migration effort grows.** The handbook warns that undocumented dependencies are the main source of surprises [@cloudmig-handbook-18-1-4]; each 10% more effort adds EUR 24,000.
- **The operating model.** Running a second cloud takes on-call, patching, security reviews and tooling the group otherwise shares. If consolidation frees half a person's time, valued at EUR 90,000 a year for a full-time engineer [@cloudmig-assumptions], the move saves about EUR 131,600 over five years instead of costing EUR 48,400. The base case leaves this out because no role is removed; the steering committee may judge it differently.

On run cost alone, the move breaks even in month 67 from January 2027, in the sixth year: the EUR 48,400 still open after five years is recovered at EUR 7,000 a month.

# Recommendation {#sec-recommendation}

Consolidate on Azure, as the ADR decides, on two conditions: the waves keep the period of running both estates to six months, and the programme board reviews this TCO after wave 2 with the measured Azure run cost. If the measured run cost is above EUR 34,000 a month, the board revisits the target design before wave 3, not the decision to consolidate.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv`. The monthly figures come from the case's assumptions, which are illustrative and listed with their status in `assumptions.yaml`.
