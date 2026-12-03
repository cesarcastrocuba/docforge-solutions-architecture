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
date: "2026-12-03"
data:
  costs: "data/costs.csv"
document_control:
  version: "1.0.0"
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
---

# Executive Summary {#sec-executive_summary}

Over five years, consolidating the claims service on Azure costs about EUR 48,000 more than staying on AWS, out of about EUR 2.3 million for either scenario. The move pays EUR 468,400 once, for the migration, the egress and six months of running both estates, and then saves EUR 84,000 a year, so run cost alone pays it back in the sixth year. The case for the move is therefore not run cost: it is one cloud for the group's contracts, operations and exit plan, which the ADR records. This TCO shows what that consolidation costs. All figures are illustrative [@cloudmig-assumptions].

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The comparison covers the six workloads of the claims service, over five years from January 2027; the handbook asks for a multi-year TCO, commonly over three to five years, with the same categories for every option [@cloudmig-handbook-18-2-3].

- Run cost on AWS today is EUR 38,000 a month, and the Azure target EUR 31,000 a month; the saving comes from the group's consolidated contracts and fewer licences [@cloudmig-assumptions].
- Both estates run for six months during the move, and Azure is paid in full from January, which overstates year 1 slightly [@cloudmig-handbook-18-1-4].
- The migration takes about 2,000 engineering hours at EUR 120, and data egress from AWS is about EUR 400 for 4.6 TB [@cloudmig-assumptions].
- Prices are held flat; no discount rate is applied, so the totals are undiscounted.

Out of scope: the claims process, the group's landing zone, which already exists, and the cost of the group reporting service, which already runs.

# Cost Model {#sec-cost_model}

Costs are in euros. The migration effort is capital expenditure; run cost and egress are operating expenditure. The risk and exit categories of the handbook's table are covered in words below rather than priced, because the example has no basis for their figures [@cloudmig-handbook-18-2-3].

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

# Benefits and ROI {#sec-benefits_and_roi}

| Measure | Value |
| :--- | :--- |
| One-off cost of the move | EUR 468,400 (migration, egress and six months of AWS) |
| Saving per year after the move | EUR 84,000 |
| Payback on run cost alone | In the sixth year, after this horizon |
| Five-year difference | EUR 48,400 more for Azure |

The benefits that decide the case are not priced here: one cloud provider instead of two for the group, one operating model and one landing zone, and an exit plan that DORA asks for written once for the group instead of twice [@cloudmig-handbook-18-2-4].

# Sensitivity and Risks {#sec-sensitivity_and_risks}

- **Both estates run longer.** Each extra month on AWS adds EUR 38,000. Three extra months would make the five-year difference about EUR 162,000.
- **The Azure saving is smaller.** If Azure costs EUR 34,000 a month instead of 31,000, the saving falls to EUR 48,000 a year and the five-year difference grows to about EUR 228,000.
- **The migration effort grows.** The handbook warns that undocumented dependencies are the main source of surprises [@cloudmig-handbook-18-1-4]; each 10% more effort adds EUR 24,000.

# Recommendation {#sec-recommendation}

Consolidate on Azure, as the ADR decides, on two conditions: the waves keep the period of running both estates to six months, and the programme board reviews this TCO after wave 2 with the measured Azure run cost.

# Annexes {#sec-annexes}

The line items are in `data/costs.csv`. The monthly figures come from the case's assumptions, which are illustrative and were approved for this example.
