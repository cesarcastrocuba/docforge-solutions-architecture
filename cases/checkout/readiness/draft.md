---
title: "Production Readiness Review: Checkout Platform 1.0"
subtitle: "Launch review against the verification plan of the reference design"
doc_type: "readiness"
service: "Checkout platform 1.0"
review_date: "2026-10-01"
launch_date: "2026-10-19"
decision: "go-with-conditions"
reviewers:
  - "Checkout architecture"
  - "Payments team lead"
  - "Security engineering"
  - "Platform team lead"
language: "en"
date: "2026-10-02"
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Checkout architecture"
  reviewers:
    - "Payments team lead"
    - "Security engineering"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2026-10-01"
      author: "Checkout architecture"
      changes: "Results of the review meeting"
    - version: "1.1.0"
      date: "2026-10-02"
      author: "Checkout architecture"
      changes: "Launch plan with dates; conditions with owners; sign-off"
---

# Summary and Decision {#sec-summary_and_decision}

The panel recommends **go with conditions**. The invariants the design exists for hold: no committed event was lost across relay crash points, duplicates and reordering left business outcomes stable, a broker outage at peak rate left every acknowledged order processed, and a provider timeout after a successful charge ended without a second charge. The statuses in this review are illustrative [@checkout-assumptions].

Five conditions must close before traffic moves: the reconciliation on-call rotation (OE-02), the certificate rotation in production (SE-02), the customer-managed key for database backups (SE-04), the one-hour load test (PE-01) and the regional failover drill (RE-05). The panel meets again on 2026-10-16 to check their evidence. If any is still open, the launch moves a week; the last start that still reaches 100% before Black Friday week is 2026-11-02.

<!-- standards -->

# Go/No-Go Rule {#sec-go_no_go}

The rule was agreed before the review, so the result cannot bend it:

- **No-go** if any item with risk `high` is `not-met` or `partial` at the launch date without evidence attached.
- **Go with conditions** if every `high` item is `met` or has a dated condition that closes before traffic moves, and no `medium` item is `not-met` without an owner and a date.
- **Go** if every `high` and `medium` item is `met`.

`low` items never block the launch; they are tracked with owners and dates. The head of engineering signs the decision; security engineering can veto on any security item rated `high`.

# Scope and Service Description {#sec-scope_and_service}

The review covers the checkout API, the Order service with its outbox and workflow, the Inventory, Payments and Notification services, the order database and the event broker, as the case's architecture document describes them. The external payment provider is out of scope; its contract is PAYMENT-AUTH-v1, and the review checks only that the platform's conformance tests against the provider's sandbox pass.

Release 1.0 takes traffic behind a feature flag. Moving traffic from the commerce suite is a separate cut-over plan; this review decides whether the platform may take that traffic.

# Review Method {#sec-review_method}

The checklist follows the handbook's verification plan for the reference design [@checkout-handbook-a1]: duplicate and reordered events, relay crash windows, provider timeout after a successful charge, delayed provider callbacks, inventory failure, poison messages, key rotation and regional failover. Invariants are validated against the provider's records, not only local counters. Items are grouped by the six Well-Architected pillars, and each item needs evidence the panel can open: a test report, a dashboard, a runbook or a signed record.

| Pillar | What the panel examined |
| :--- | :--- |
| Operational excellence | Dashboards, alerts and runbooks; reconciliation; rollback; customer service readiness |
| Security | Threat model, key rotation, conformance tests, scans, card data in logs and backups, data protection assessment |
| Reliability | Relay crashes, duplicates, unknown outcomes, broker outage and database failover |
| Performance efficiency | Acknowledgment latency at peak and during provider degradation; outbox headroom |
| Cost optimization | Outbox polling cost and run cost at peak |
| Sustainability | Retention of outbox and inbox rows; idle environments |

Statuses are `met`, `partial`, `not-met` or `n/a`; risks are `high`, `medium` or `low`.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

Reliability is the strongest pillar: every invariant test passed, including a broker outage at peak rate and a zonal database failover, and only the regional failover drill remains. Security carries the most open work: certificate rotation in production, the backup key (threat T-09) and the data protection assessment. The backup key cannot wait until after launch: the managed database takes a customer-managed key only when a server is created, so changing it later means restoring live orders onto a new server. Operational excellence depends on people more than on code: the reconciliation rotation must be staffed before launch.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

The high-risk open items are conditions of launch. The two medium ones, the remaining runbooks and the data protection assessment, close in the same fortnight but do not block; the low ones close by the end of November.

# Rollback and Launch Plan {#sec-rollback}

| Step | When | Rollback |
| :--- | :--- | :--- |
| Internal orders only | Launch day, 19 October 2026 | Turn the flag off; staff orders return to the suite |
| 5% of customers | Launch day plus 2, 21 October | Flag off; in-flight orders finish on the new platform |
| 50% of customers | Launch day plus 7, 26 October | Same |
| 100% of customers | Launch day plus 14, 2 November, if no error budget was spent | Same, until the suite's contract ends in July 2027 |

A rollback stops new orders reaching the platform; it never moves orders back. Orders already acknowledged finish their workflow on the new platform, which keeps running until its backlog is empty. Each step needs the previous one to have held p99 acknowledgment within 2 seconds and no duplicate charge in the provider's records [@checkout-handbook-a1].

# Sign-off {#sec-sign_off}

The panel signs the decision once each high-risk condition has evidence attached. The review is repeated each year before Black Friday week and whenever ADR-021 or ADR-022 is revisited.

| Role | Decision |
| :--- | :--- |
| Head of engineering | Go with conditions |
| Security engineering | Go with conditions; veto held until SE-02 and SE-04 close |
| Payments team lead | Go with conditions; OE-02 owned |
| Platform team lead | Go with conditions; RE-05 owned |
