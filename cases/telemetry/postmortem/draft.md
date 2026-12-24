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
date: "2026-12-05"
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
    - "Head of data platform"
    - "Head of customer operations"
    - "Firmware lead"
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

A firmware update made one gateway in a distribution centre resend the 24 hours of measurements it had in its buffer. The gateway sends for 1,200 sensors under one device identifier, so all of that traffic landed on one stream partition. The alerting processor fell behind on that partition, and alerts for every device that shares it arrived late until ingestion limited the gateway's rate. No measurement was lost. The incident, its times and its numbers are invented for this example.

<!-- postmortem-metrics -->

<!-- standards -->

# Impact {#sec-impact}

Operators received late alerts for the devices on one partition for an hour and a half. A partition holds devices by a hash of their identifier, so one gateway's fault delayed alerts for customers who have nothing to do with it. Alerts for every other partition stayed inside the end-to-end lag objective. No measurement was lost and no alert was missed: the backlog waited in the stream and was processed in order once the partition caught up.

| Measure | Value |
| :--- | :--- |
| Partitions affected | 1 of 256 |
| Devices whose alerts were late | About 7,800, all on the partition |
| Customers affected | Several hundred have a device on the partition; 26 had a late alert |
| Alerts raised late | 41, of which 3 were cold-store temperature alerts at the distribution centre |
| Worst alert lag | 27 minutes, against an objective of 30 seconds |
| Measurements lost | None |
| Customer harm reported | None: the three cold-store alerts were for doors left open, closed by staff on their rounds |

The figures are illustrative [@telemetry-assumptions]. Customer operations called the distribution centre on the day and wrote to the other 25 customers the next morning; all 26 received a summary of this report.

## Why one gateway was enough {#sec-arithmetic}

| Quantity | Measurements a second |
| :--- | ---: |
| Normal load of one partition | 780 |
| The gateway's resend, on top | 3,140 |
| Load of the hot partition | 3,920 |
| Capacity of one processor instance | 8,000 |
| Taken by the other seven partitions it reads | 5,470 |
| Left for the hot partition | 2,530 |

The backlog grew by about 1,390 measurements a second and reached 4 million at 07:31, when the limit was applied. The instance needed 27 minutes to read past those, which is the worst lag, and 17 minutes more to catch up. The resent measurements were duplicates, and the sequence check dropped them, but each one still had to be read.

# Contributing Factors {#sec-contributing_factors}

Asking why at each step leads from the late alerts to the design:

1. Alerts were late because one partition's consumer fell behind.
2. It fell behind because that partition received five times its share of traffic.
3. It received that traffic because one gateway, sending for 1,200 sensors under one key, resent a day of measurements in under an hour.
4. Nothing stopped it because the limit per device, the monitoring per partition and the hot-partition test that the technology evaluation listed for this risk had not been built.
5. They had not been built because the evaluation gave them no owner and no date, and the low-level design did not take them up.

The fifth answer is why every action below has an owner and a ticket, and why the platform's design reviews now start from the open risks of the evaluation.

# Root Causes {#sec-root_causes}

- **The partition key did not match the traffic.** Measurements are keyed by device identifier for per-device ordering, but a gateway sends for many sensors under one identifier. One key can then dominate a partition, which is the skew risk the partition key carries [@telemetry-handbook-10-1-6].
- **No limit per key at ingestion.** Nothing stopped one identifier from sending far more than a device normally does.
- **Lag was watched as an average.** The lag alert used the consumer group average, which hid one partition far behind 255 on time. Scaling used the same average, so the processor added no instance.
- **Firmware forgot what it had sent.** The update cleared the gateway's send position, and the firmware resends at full speed.

# Trigger {#sec-trigger}

The firmware update restarted the gateways and cleared their send position. The first 40 to be updated each resent a full buffer. Thirty-nine of them relay a few dozen sensors, and the platform absorbed them; the fortieth relays 1,200.

# Resolution {#sec-resolution}

The on-call engineer paused the firmware rollout and limited the gateway's identifier to 200 measurements a second, enough for its live traffic of 120. The partition caught up by 08:15. The engineer then replayed the partition from 05:00 into a new projection, about 19 million measurements in 40 minutes, and compared it with the live state: they matched [@telemetry-handbook-10-1-6].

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
- The partition key assumed one device per identifier, which gateways break. The brief had asked about this in January, and the evaluation had named the risk in February.
- The firmware rollout went to the whole fleet without a lag check between stages.
- Operators learned of the problem before the platform did: 27 minutes passed between the partition falling behind and the on-call engineer finding the cause.

## Where we got lucky {#sec-got_lucky}

- Only one of the first 40 gateways was a large one. The fleet has 60 of its size, and the rollout would have reached them the same day.
- The three cold-store alerts concerned open doors, not failed cooling.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The handbook's verification for this platform lists load tests of hot partitions, backpressure and end-to-end lag SLOs [@telemetry-handbook-a3]; action AI-04 adds the hot-partition test that would have found this before release.

What the team chose not to do: raising the partition count would spread devices thinner but would not stop one gateway key from landing on one partition, so it is not an action. Re-keying (AI-03) changes which measurements stay in order, so the low-level design is updated first: order, state and the last sequence number are kept per sensor, which is what the alert rules compare. More processor instances are not a substitute for these actions either, although they would have shortened this incident: with 64 instances instead of 32, each reads four partitions and has 5,660 measurements a second left for a hot one. The processor did not add any, because it scaled on the same average as the alert. Scaling now follows the lag of the worst partition, as part of AI-01.

The review of this postmortem's actions is set for 2027-02-15, after AI-03 to AI-06 are due. Gateway firmware does not roll out again before AI-05 and AI-06 close. An action closes with evidence: the per-partition lag alert firing in a test, the rate limit visible in the ingestion configuration, the hot-partition test in the release checks.
