---
title: "Incident Postmortem: Late alerts from a hot partition"
subtitle: "INC-2026-118, device telemetry alerting, 24 November 2026 (illustrative)"
doc_type: postmortem
incident_id: "INC-2026-118"
service: "Device telemetry alerting"
severity: sev2
status: final
authors:
  - "On-call engineer"
  - "Alerting team lead"
  - "Streaming platform lead"
date: "2026-12-03"
started: "2026-11-24T06:45:00+00:00"
detected: "2026-11-24T07:05:00+00:00"
mitigated: "2026-11-24T08:15:00+00:00"
resolved: "2026-11-24T09:30:00+00:00"
language: en
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.1.0"
  status: "Final"
  owner: "Alerting team lead"
  reviewers:
    - "Head of platform engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-03"
      author: "Alerting team lead"
      changes: "Final version after the review meeting"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Alerting team lead"
      changes: "Quantified impact; contributing factors by asking why; detection delay; what the team chose not to do; follow-up review and closing evidence"
---

# Summary {#sec-summary}

After a gateway firmware update, a few gateways resent their buffered measurements at once. Each gateway sends for many sensors under one device identifier, so all of that traffic landed on a few stream partitions. The alerting processor fell behind on one partition, and alerts for the devices on it arrived late until ingestion rate-limited the gateways. No measurement was lost. The incident, its times and its numbers are invented for this example.

<!-- postmortem-metrics -->

<!-- standards -->

# Impact {#sec-impact}

Operators received late alerts for the devices on one partition, all at one customer site, for about an hour and a half. Alerts for every other partition stayed inside the end-to-end lag objective. No measurement was lost and no alert was missed: the backlog waited in the stream and was processed in order once the partition caught up.

| Measure | Value |
| :--- | :--- |
| Partitions affected | 1 of 256 |
| Devices whose alerts were late | About 7,800, all on the partition |
| Customers affected | 1, a retail distribution centre with cold stores |
| Alerts raised late | 41, of which 3 were cold-store temperature alerts |
| Worst alert lag | 27 minutes, against an objective of 30 seconds |
| Measurements lost | None |
| Customer harm reported | None: the three cold-store alerts were for doors left open, closed by staff on their rounds |

The figures are illustrative [@telemetry-assumptions]. The customer's operations manager was called on the day and received this report.

# Contributing Factors {#sec-contributing_factors}

Asking why at each step leads from the late alerts to the design:

1. Alerts were late because one partition's consumer fell behind.
2. It fell behind because that partition received many times its share of traffic.
3. It received that traffic because a few gateways sent for thousands of sensors under one key each.
4. The key matched the traffic of a device, not of a gateway, because the partition key was chosen before gateways were common in the fleet.
5. Nobody noticed the mismatch earlier because no test or alert looked at one partition rather than the average.

The fifth answer is why the action items include both a test and an alert, not only a new key.

# Root Causes {#sec-root_causes}

- **The partition key did not match the traffic.** Measurements are keyed by device identifier for per-device ordering, but a gateway sends for many sensors under one identifier. A few keys then dominated traffic, which is the skew risk the partition key carries [@telemetry-handbook-10-1-6].
- **No limit per key at ingestion.** Nothing stopped one identifier from sending far more than a device normally does.
- **Lag was watched as an average.** The lag alert used the consumer group average, which hid one partition far behind many partitions on time.

# Trigger {#sec-trigger}

The firmware update restarted the gateways. On reconnecting, each one resent its buffered measurements immediately rather than spreading them out.

# Resolution {#sec-resolution}

The on-call engineer paused the firmware rollout and applied an ingestion rate limit to the gateway identifiers. The partition then caught up; once the backlog was drained, the alert state for the affected devices was checked against a replay of the same partition, which rebuilt the same state [@telemetry-handbook-10-1-6].

# Detection {#sec-detection}

Operators noticed late alerts before any alert fired. The lag alert looked at the consumer group average, so one lagging partition did not move it. Lag is now alerted per partition, which is how a hot partition shows up.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

The review was blameless: the gaps were in the design and the checks, not in anyone's actions.

## What went well {#sec-went_well}

- The stream held the backlog: nothing was lost, and order was kept within each partition.
- The replay check confirmed the rebuilt state matched, because the processor's rules are deterministic.

## What went wrong {#sec-went_wrong}

- The lag alert could not see a single hot partition.
- The partition key assumed one device per identifier, which gateways break.
- The firmware rollout went to the whole fleet without a lag check between stages.
- Operators learned of the problem before the platform did: 27 minutes passed between the partition falling behind and the on-call engineer finding the cause.

## Where we got lucky {#sec-got_lucky}

- The affected gateways were all at one site, so one partition carried the problem.
- The burst ended before the backlog approached the stream's retention.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The handbook's verification for this platform lists load tests of hot partitions, backpressure and end-to-end lag SLOs [@telemetry-handbook-a3]; action AI-04 adds the hot-partition test that would have found this before release. The technology evaluation recorded this skew as its first risk.

What the team chose not to do: raising the partition count would spread devices thinner but would not stop one gateway key from landing on one partition, so it is not an action. Re-keying (AI-03) changes which measurements stay in order, so the low-level design is updated first: ordering is kept per sensor, which is what the alert rules compare.

The review of this postmortem's actions is set for 2027-02-15, after AI-03, AI-04 and AI-05 are due. An action closes with evidence: the per-partition lag alert firing in a test, the rate limit visible in the ingestion configuration, the hot-partition test in the release checks.
