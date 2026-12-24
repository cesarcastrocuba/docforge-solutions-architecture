---
title: "Production Readiness Review: Knowledge Assistant Pilot"
subtitle: "Pilot of 180 claims handlers and underwriters in two countries"
doc_type: "readiness"
service: "Knowledge assistant, pilot"
review_date: "2026-11-27"
launch_date: "2026-12-07"
decision: "go-with-conditions"
reviewers:
  - "Solutions architect, knowledge assistant"
  - "Security architecture"
  - "Data protection officer"
  - "Heads of claims and underwriting"
language: "en"
date: "2026-11-27"
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Solutions architect, knowledge assistant"
  reviewers:
    - "Security architecture"
    - "Data protection officer"
  approvers:
    - "Group CIO"
  history:
    - version: "1.0.0"
      date: "2026-11-27"
      author: "Solutions architect, knowledge assistant"
      changes: "Pilot readiness review against the golden set, the threat model and the data architecture"
---

# Summary and Decision {#sec-summary_and_decision}

The panel recommends **go with conditions** for the pilot on 7 December 2026. What the design exists for holds: no document crossed a permission boundary in the 50 permission tests or the 40 adversarial cases, 290 of 300 answerable questions were grounded, first token stays under 2 seconds at four times the expected pilot peak, and the degraded mode answered every request with the provider blocked [@kb-assumptions]. The gates are the handbook's: 95% of reviewed answers are grounded, and p95 first token is under two seconds [@kb-handbook-19-9]. The statuses in this review are illustrative [@kb-assumptions].

Three conditions must close before the first user signs in: the group CIO's decision on the DPIA (SE-06), the compliance escalation rota (OE-03) and the intranet connector's permission check failing closed (SE-09). The panel checks their evidence on 4 December; if any is open, the pilot moves a week.

<!-- standards -->

# Go/No-Go Rule {#sec-go_no_go}

The rule was agreed before the review, so the result cannot bend it:

- **No-go** if any `high` item is `not-met`, or `partial` at the launch date without its evidence.
- **Go with conditions** if every `high` item is `met` or has a dated condition that closes before launch, and no `medium` item is `not-met` without an owner and a date.
- **Go** if every `high` and `medium` item is `met`.

Any leak in the permission tests is a no-go whatever else holds. Security architecture can veto on its items. The data protection officer advises and does not approve: if the group CIO decides against that advice, the reasons are recorded with the DPIA.

# Scope and Service Description {#sec-scope_and_service}

The review covers the answer service, ingestion, the retrieval index, the conversation and review stores, the integration with the identity provider and the five repositories, and the call to the managed model, as the data architecture and the threat model describe them. The pilot serves 180 claims handlers and underwriters in the two countries whose works councils have been consulted; the other two countries and all restricted content are out of scope [@kb-assumptions].

The handbook asks that the regulatory mapping be recorded with its jurisdiction and the version and date assessed, because the AI Act has already changed [@kb-handbook-19-5]. Compliance and the data protection officer recorded theirs on 30 October 2026 for the four countries, against the AI Act as amended by Regulation (EU) 2026/1744 [@kb-eu-ai-act]; the review checks that the record exists and is current (SE-14), not its legal conclusions, which belong to compliance.

# Review Method {#sec-review_method}

The checklist follows the handbook's worked example: the golden set with answerable, refusal, permission and adversarial questions as the offline gate; the release manifest; the operational design with SLOs, tracing, fallback and the human queue; and cost per resolved question [@kb-handbook-19-9]. Each item needs evidence the panel can open: a run report, a dashboard, a runbook or a signed record.

| Pillar | What the panel examined |
| :--- | :--- |
| Operational excellence | Dashboard, release manifest, escalation queues, review sample, runbooks, training |
| Security | Permission and adversarial tests, source check and its failure mode, permission feeds, redaction, provider terms, DPIA, works councils, applicability assessment, output links, tracing of an answer to its source, escalation of reworded questions |
| Reliability | Release gate, wording versions, degraded mode, deletion path, exit model |
| Performance efficiency | First token at peak; cost of the permission check |
| Cost optimization | Cost per resolved question, its reporting and the abuse limits |
| Sustainability | The exit model's environment between runs |

Statuses are `met`, `partial`, `not-met` or `n/a`; risks are `high`, `medium` or `low`.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

Security carries the most weight and the most open work. Every threat of the threat model has at least one item here, named by its number, and four of those items are not fully met. The intranet connector must treat a missing answer as a denial before launch (SE-09). In three adversarial cases a planted instruction changed the wording of an answer (SE-15); the threat model accepted that residual, and the desks' weekly review looks for it. The escalation rule caught 28 of 30 reworded questions (SE-17); the two it missed got the general rule, marked as guidance, instead of a desk. No test can list every wording, so the desks' own experts use the assistant first, and the pilot widens only if their review finds no answer presented as a decision. The fourth is the permission feed of two repositories (SE-04). It costs freshness, not confidentiality, because the source check runs before the prompt. What else remains is the group CIO's decision on the DPIA. Reliability is complete, including the error that started this programme: all 24 golden-set questions on wording versions gave the wording in force on the policy's date, or the candidates side by side when no date was given (RE-05). Operational excellence depends on people: the compliance queue must be staffed before a question about regulatory interpretation can be escalated.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

The three high-risk partial items are conditions of launch. The wrong-answer runbook (OE-05) and the desks' review of escalations (SE-17) close in the first pilot week, the permission feeds (SE-04) by the end of January, the effect of planted instructions (SE-15) is reviewed with the pilot's results in March, and the per-team cost split (CO-02) after the first month.

# Rollback and Launch Plan {#sec-rollback}

| Step | When | Rollback |
| :--- | :--- | :--- |
| Desk experts only | 7 December 2026 | Access group removed; the assistant stops answering |
| 180 pilot users in two countries | 14 December 2026, if the desks' first-week review finds no leak and no answer presented as a decision | Same |
| Review with the steering committee, including the expert time saved against the cost | March 2027, after three months | Not applicable |

A rollback removes access; it deletes nothing, so conversations stay for their 30 days as evidence. The kill switch turns every answer into a retrieval-only list of permitted documents within minutes, which is also the degraded mode when the provider fails [@kb-handbook-19-6].

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| Group CIO | Go with conditions; SE-06 to decide on 2026-12-03 |
| Security architecture | Go with conditions; SE-09 owned by the knowledge platform team |
| Data protection officer | Advice given in writing: the processing is acceptable with the measures in the DPIA; no launch before SE-06 closes |
| Heads of claims and underwriting | Go with conditions; OE-03 owned with the chief compliance officer |
