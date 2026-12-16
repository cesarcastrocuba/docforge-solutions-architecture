# Incident Postmortem: Late alerts from a hot partition

*INC-2026-118, device telemetry alerting, 24 November 2026 (illustrative)*

2026-12-03
<a id="sec-summary"></a>

# Summary

After a gateway firmware update, a few gateways resent their buffered measurements at once. Each gateway sends for many sensors under one device identifier, so all of that traffic landed on a few stream partitions. The alerting processor fell behind on one partition, and alerts for the devices on it arrived late until ingestion rate-limited the gateways. No measurement was lost. The incident, its times and its numbers are invented for this example.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 20m |
| Time to mitigate | Detected → Mitigated | 1h 10m |
| Time to resolve | Mitigated → Resolved | 1h 15m |
| Total duration | Started → Resolved | 2h 45m |
| Impact duration | Started → Mitigated | 1h 30m |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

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

The figures are illustrative [1]. The customer's operations manager was called on the day and received this report.

<a id="sec-contributing_factors"></a>

# Contributing Factors

Asking why at each step leads from the late alerts to the design:

1. Alerts were late because one partition's consumer fell behind.
2. It fell behind because that partition received many times its share of traffic.
3. It received that traffic because a few gateways sent for thousands of sensors under one key each.
4. The key matched the traffic of a device, not of a gateway, because the partition key was chosen before gateways were common in the fleet.
5. Nobody noticed the mismatch earlier because no test or alert looked at one partition rather than the average.

The fifth answer is why the action items include both a test and an alert, not only a new key.

<a id="sec-root_causes"></a>

# Root Causes

- **The partition key did not match the traffic.** Measurements are keyed by device identifier for per-device ordering, but a gateway sends for many sensors under one identifier. A few keys then dominated traffic, which is the skew risk the partition key carries [2].
- **No limit per key at ingestion.** Nothing stopped one identifier from sending far more than a device normally does.
- **Lag was watched as an average.** The lag alert used the consumer group average, which hid one partition far behind many partitions on time.

<a id="sec-trigger"></a>

# Trigger

The firmware update restarted the gateways. On reconnecting, each one resent its buffered measurements immediately rather than spreading them out.

<a id="sec-resolution"></a>

# Resolution

The on-call engineer paused the firmware rollout and applied an ingestion rate limit to the gateway identifiers. The partition then caught up; once the backlog was drained, the alert state for the affected devices was checked against a replay of the same partition, which rebuilt the same state [2].

<a id="sec-detection"></a>

# Detection

Operators noticed late alerts before any alert fired. The lag alert looked at the consumer group average, so one lagging partition did not move it. Lag is now alerted per partition, which is how a hot partition shows up.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 3.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| AI-01 · Alert on consumer lag per partition instead of the consumer group average | P0 · Detect |
| AI-02 · Rate-limit each device identifier at ingestion | P0 · Prevent |
| AI-03 · Key gateway measurements by gateway and sensor so one gateway spreads over partitions | P1 · Prevent |
| AI-04 · Add a hot-partition load test with reconnecting gateways to the release checks | P1 · Prevent |
| AI-05 · Roll out gateway firmware in rings with a lag check between rings | P2 · Mitigate |

<a id="tbl-postmortem-action-owners"></a>**Table 4.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| AI-01 | Alerting team lead | 2026-12-05 | Done | TEL-101 |
| AI-02 | Streaming platform lead | 2026-12-02 | Done | TEL-102 |
| AI-03 | Streaming platform lead | 2027-01-15 | Open | TEL-103 |
| AI-04 | Alerting team lead | 2027-01-15 | Open | TEL-104 |
| AI-05 | Fleet operations lead | 2027-01-31 | Open | TEL-105 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

The review was blameless: the gaps were in the design and the checks, not in anyone's actions.

<a id="sec-went_well"></a>

## What went well

- The stream held the backlog: nothing was lost, and order was kept within each partition.
- The replay check confirmed the rebuilt state matched, because the processor's rules are deterministic.

<a id="sec-went_wrong"></a>

## What went wrong

- The lag alert could not see a single hot partition.
- The partition key assumed one device per identifier, which gateways break.
- The firmware rollout went to the whole fleet without a lag check between stages.
- Operators learned of the problem before the platform did: 27 minutes passed between the partition falling behind and the on-call engineer finding the cause.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The affected gateways were all at one site, so one partition carried the problem.
- The burst ended before the backlog approached the stream's retention.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 5.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -0:35 06:10Z | A gateway firmware update starts rolling out to the fleet | deploy log |
| -0:03 06:42Z | Updated gateways reconnect and resend their buffered measurements under one device identifier each | ingestion metrics |
| +0:00 06:45Z | One stream partition receives far more measurements than the others; its consumer starts falling behind | partition metrics |
| +0:20 07:05Z | Operators notice alerts arriving late for devices in one customer site | operator report |
| +0:27 07:12Z | On-call engineer finds lag on a single partition; the consumer group average looks normal | on-call notes |
| +0:35 07:20Z | Firmware rollout paused | deploy log |
| +0:46 07:31Z | Ingestion rate limit applied to the gateway identifiers | change record |
| +1:30 08:15Z | Partition lag back inside the objective | partition metrics |
| +2:45 09:30Z | Backlog fully drained and alert state checked against a replay | on-call notes |

<a id="sec-supporting_information"></a>

# Supporting Information

The handbook's verification for this platform lists load tests of hot partitions, backpressure and end-to-end lag SLOs [3]; action AI-04 adds the hot-partition test that would have found this before release. The technology evaluation recorded this skew as its first risk.

What the team chose not to do: raising the partition count would spread devices thinner but would not stop one gateway key from landing on one partition, so it is not an action. Re-keying (AI-03) changes which measurements stay in order, so the low-level design is updated first: ordering is kept per sensor, which is what the alert rules compare.

The review of this postmortem's actions is set for 2027-02-15, after AI-03, AI-04 and AI-05 are due. An action closes with evidence: the per-partition lag alert firing in a test, the rate limit visible in the ingestion configuration, the hot-partition test in the release checks.

# References

1. DocForge solutions architecture examples (2026). *Telemetry case: illustrative assumptions (cases/telemetry/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.1.6: Event streaming, partitioning and replay*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/chapters/ch10-integration-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.3: Streaming telemetry platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
