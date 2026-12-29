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
    - "Group CIO"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Claims platform architecture"
      changes: "Both scenarios over five years, ready for review"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Claims platform architecture"
      changes: "Every cost category stated; exit plan priced in both scenarios; egress removed under the Data Act and the 90-day copy added; break-even and the operating-model sensitivity"
---

# Executive Summary {#sec-executive_summary}

Over five years, consolidating the claims service on Azure costs about EUR 48,000 more than staying on AWS, out of about EUR 2.3 million for either scenario. The move costs EUR 468,400 once: the migration, a copy of the old data and six months of running both estates. It then saves EUR 84,000 a year, so run cost alone pays it back in the sixth year. The reason to move is one cloud for the group's contracts, operations and exit plan, which the ADR records. This TCO shows what that consolidation costs. All figures are illustrative [@cloudmig-assumptions].

Three things can change the difference much: the measured run cost on Azure, how long both estates run, and the operating time the group gets back. Each month beyond six adds EUR 38,000. If consolidation frees more than about 13% of one engineer's time, moving becomes the cheaper option (see the sensitivity section).

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The comparison covers the six workloads of the claims service, over five years from January 2027; the handbook asks for a multi-year TCO, commonly over three to five years, with the same categories for every option [@cloudmig-handbook-18-2-3]. Five years matches the horizon of the group's infrastructure plans and covers the payback question.

- Run cost on AWS today is EUR 38,000 a month, and the Azure target EUR 31,000 a month; the saving comes from the group's consolidated contracts and fewer licences [@cloudmig-assumptions].
- Both estates run for six months during the move [@cloudmig-handbook-18-1-4]. Azure is charged in full from January, although only the batch runs there until March. That overstates year 1 by more than the private link and its backup path cost, so the link has no line of its own.
- The migration takes about 2,000 engineering hours at EUR 120 [@cloudmig-assumptions].
- No egress charge is expected for the final switch, made under a Data Act switching request (Articles 25 and 29) [@cloudmig-data-act]. From 12 January 2027 a provider may not charge for switching, egress included. Traffic during the six months of parallel use may be charged at cost (Article 34). It is small and covered by R-12: at list price all 4.6 TB would cost about EUR 400. The bulk copies start on 8 February.
- Closing the AWS account deletes its snapshots, so 4.6 TB of claims data and documents is copied to write-once storage in a separate Azure subscription and kept until 23 September 2027, for about EUR 400 [@cloudmig-assumptions].
- The exit plan DORA requires costs about EUR 12,000 a year in either scenario: quarterly exports and one restore test a year outside the provider [@cloudmig-assumptions].
- Prices are held flat and the totals are undiscounted. Discounting makes the move look worse, because its cost falls in year 1 and its savings later: at 5% a year the difference grows from EUR 48,400 to about EUR 82,400.

Out of scope: the claims process, the group's landing zone, which already exists, and the cost of the group reporting service, which already runs.

# Cost Model {#sec-cost_model}

Costs are in euros. The migration effort is capital expenditure; run cost, the retained copy and the exit plan are operating expenditure. The handbook's four categories (one-time, recurring, risk and exit) are split into seven rows, stated for both scenarios, priced or not, so a reader can see what was left out and why [@cloudmig-handbook-18-2-3].

| Category | Handbook category | Stay on AWS | Consolidate on Azure | How it is treated |
| :--- | :--- | :--- | :--- | :--- |
| Build | One-time | None | Included in the migration effort | The target is replatformed, not rebuilt |
| Run (infrastructure and licences) | Recurring | EUR 38,000 a month | EUR 31,000 a month, after six months of both | Priced; licences are inside run cost |
| People | Recurring | The claims team and a second-cloud operating model | The claims team on the group's operating model | Not priced in the base case: no role is removed; see sensitivity |
| Migration | One-time | None | About 2,000 hours at EUR 120, and the 90-day copy | Priced; no egress charge expected for the switch, at most about EUR 400 (sensitivity) |
| Parallel run | Exit (of the old estate) | None | Six months of AWS beside Azure | Priced |
| Exit | Exit | Exit plan for AWS, required either way | Exit plan for Azure | Priced equally in both |
| Risk | Risk | Audit finding stays open until an AWS exit plan exists | Overrun of the parallel run | Covered by the sensitivity and the risk register |

Reversing the choice would cost about EUR 240,000 (2,000 hours at EUR 120, as for this move) in either scenario. It is stated, not priced, because neither base case exits [@cloudmig-handbook-18-2-3].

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
| One-off cost of the move | EUR 468,400 (migration, the retained copy and six months of AWS) |
| Saving per year after the move | EUR 84,000 |
| Payback on run cost alone | In the sixth year, after this horizon |
| Five-year difference | EUR 48,400 more for Azure |

The benefits that decide the case are not priced here: one cloud provider instead of two for the group, one operating model and one landing zone, and an exit plan that DORA asks for written once for the group instead of twice [@cloudmig-handbook-18-2-4]. No one has measured them yet, so the TCO names them and leaves the steering committee to weigh them against EUR 48,400.

# Sensitivity and Risks {#sec-sensitivity_and_risks}

| Change | Five-year difference | Ranking |
| :--- | ---: | :--- |
| Base case | +48,400 | Staying is cheaper |
| Both estates run three months longer | +162,400 | Staying is cheaper |
| Azure costs EUR 34,000 a month | +228,400 | Staying is cheaper |
| Migration effort 10% higher | +72,400 | Staying is cheaper |
| AWS charges egress for all 4.6 TB at list price | +48,800 | Staying is cheaper |
| Consolidation frees 13% of one engineer's time from year 2 (EUR 12,100 a year) | 0 | Break-even |
| Consolidation frees half a person's operating time from year 2 | −131,600 | Moving is cheaper |

- **Both estates run longer.** Each extra month on AWS adds EUR 38,000. Three extra months would make the five-year difference about EUR 162,000.
- **The Azure saving is smaller.** If Azure costs EUR 34,000 a month instead of 31,000, the saving falls to EUR 48,000 a year and the five-year difference grows to about EUR 228,000.
- **The migration effort grows.** The handbook warns that undocumented dependencies are the main source of surprises [@cloudmig-handbook-18-1-4]; each 10% more effort adds EUR 24,000.
- **The operating model.** Running a second cloud takes on-call, patching, security reviews and tooling the group otherwise shares. If consolidation frees half a person's time, valued at EUR 90,000 a year for a full-time engineer [@cloudmig-assumptions], the move saves about EUR 131,600 over five years instead of costing EUR 48,400. The break-even is EUR 48,400 over four years, EUR 12,100 a year. The base case leaves this out because no role is removed; the steering committee may judge it differently.

On run cost alone, the move breaks even in month 67 from January 2027, in the sixth year: the EUR 48,400 still open after five years is recovered at EUR 7,000 a month.

# Recommendation {#sec-recommendation}

Consolidate on Azure, as the ADR decides, on two conditions: the waves keep the period of running both estates to six months, and the steering committee reviews this TCO after wave 2 with the measured Azure run cost. If that cost is above EUR 34,000 a month, the committee reopens the target design before wave 3. The decision to consolidate stands, because it does not rest on run cost.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv`. The monthly figures come from the case's assumptions, which are illustrative and listed with their status in `assumptions.yaml`.
