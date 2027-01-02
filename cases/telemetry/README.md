# Streaming telemetry platform

This is the brief the client hands to the solutions architect in January 2026. Requirements marked
*(handbook A.3)* come from the source case; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Veltrix Energy Services monitors energy use and equipment health in commercial
buildings: offices, retail parks, hospitals and cold stores across Europe
*(assumed)*. Its devices, meters, temperature probes, and gateways that relay
for many sensors, report measurements to a central platform. Building operators
use the platform to receive alerts, for example a cold store warming up, and
energy analysts use the history to find savings *(assumed)*.

The installed base is about 2 million devices, growing about 30% a year as large
retail customers roll out sensors to every site *(assumed)*. Engineering has 60
people; a data platform team of seven runs ingestion and storage *(assumed)*.

## 2. Business context and drivers

- **The current platform cannot keep up.** It ingests through a synchronous API
  into a relational database. After a regional network outage in February 2025, devices
  reconnecting at once overloaded it for two hours, and alerts stopped
  *(assumed)*.
- **Alerts are the product.** Customers pay for alerts that arrive in time to act;
  a cold-store customer lost stock worth about EUR 80,000 when an alert arrived
  forty minutes late *(assumed)*.
- **Analysts need history and replays.** New analytics, such as equipment-failure
  prediction, need years of measurements and the ability to feed a new consumer
  from history *(handbook A.3)*.
- **Growth.** Two retail contracts signed in 2025 will add about 600,000 devices
  over eighteen months *(assumed)*.

## 3. Current state

| Area | Today |
| --- | --- |
| Ingestion | A synchronous HTTPS API that writes each measurement to a relational database |
| Alerting | Rules run as database queries every minute |
| History | The same database, 13 months; older data deleted |
| Bursts | Refused with errors; devices retry, which adds to the burst |
| Replay | Not possible |
| Schemas | Implicit in the device firmware; changes break the ingestion code |

## 4. The problem

For sizing, the case assumes 2 million devices sending one measurement every ten
seconds, about 200,000 measurements a second *(assumed)*. Traffic arrives in
bursts, for example when a region's devices reconnect after a network outage.
Synchronous ingestion refuses or slows everyone during a burst. A message queue
absorbs bursts, but a message is gone once consumed and competing consumers lose a
device's order *(handbook A.3)*. Alerting needs fresh state per device; analysis
needs years of history; and the two must not slow each other down.

The CTO's question: *how do we take every measurement, alert within seconds even
during a burst, keep years of history we can replay, and run it with a team of
seven?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Absorb bursts | Measurements refused during a reconnect burst | None; the backlog drains |
| Alert in time | End-to-end alert lag | Under 30 seconds for 99% of measurements *(assumed)* |
| Keep order | Alert rules evaluated out of order for a device | None |
| Replay | Rebuild of the alert state from history | Same state as before, with no duplicate notifications |
| Keep history | Measurements available to analysts | 5 years *(assumed)* |
| Run it | Out-of-hours pages for the platform | No more than two a week *(assumed)* |

## 6. Scope

**In scope:** ingestion, the event stream, the alerting processor and its hot
store, the history loader, the analytical store, the raw archive, schemas,
retention, data ownership and classification, and the operation of all of them.

**Out of scope:** device firmware; the customer-facing applications that show
alerts; the analytics models themselves.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| CTO (sponsor) | A platform that keeps up with growth | Approves the technology choice (A) |
| Head of data platform | A platform the team of seven can run | Owns the design and its operation (R) |
| Head of customer operations | Alerts in time; customers told when they are late | Consulted on alert objectives (C) |
| Head of analytics | History and backfill for new consumers | Consulted on retention and schemas (C) |
| Data protection officer | The link between devices and customers kept tight | Approves classifications (A) |
| Firmware lead | Schemas devices can evolve without breaking ingestion | Consulted on schema rules (C) |
| Finance | Cost of storage and compute as devices grow | Informed (I) |

## 8. Requirements

**Functional *(handbook A.3)*:** ingest every valid measurement; alert in near real
time from fresh device state; keep history for analysis; replay to rebuild a
projection or backfill a new consumer; reject invalid measurements with a reason.

**Quality requirements, weighted in the technology evaluation**

| Criterion | Weight | Why it matters |
| --- | --- | --- |
| Burst absorption | 25 % | A surge is buffered, not refused |
| Per-device ordering | 20 % | Alert rules compare a measurement with the one before |
| Replay and backfill | 20 % | Projections can be rebuilt and new consumers fed history |
| Operational effort | 20 % | The team has to run what it chooses |
| Consistency for readers | 15 % | Readers see a measurement soon after it is written |

The weights are a judgement for the example.

## 9. Constraints

- **Technical:** one cloud provider; the platform runs in one EU region with
  zone redundancy *(assumed)*.
- **Data protection:** a device can be linked to a customer site, so the link is
  personal data where the site is a person's home; analysts must not see it.
- **Organisational:** a data platform team of seven runs it, with managed
  services where they exist.
- **Compatibility:** devices in the field keep their current firmware for years;
  old schemas must keep working.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- Measurements from one device arrive mostly in order, with a sequence number.
- Gateways send for many sensors under one device identifier.
- Analysts accept history that is minutes old, not seconds.

Open questions:

1. Do gateways need their own partitioning key, or a limit per identifier?
2. How long must the raw archive be kept for customers' audits?
3. Who decides that a schema change is incompatible: the firmware team or the data
   platform team?

## 11. What is asked of the architect

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Data architecture | Head of data platform, data protection officer | Which data is held, by whom, for how long |
| Technology evaluation | CTO | Partitioned streams, a queue or synchronous ingestion |
| Low-level design | Data platform team | How the alerting processor consumes, replays and survives poison messages |

Two more documents came after the platform went live, when its first incident had
to be explained and paid for:

| Document | Audience | Decision it supports |
| --- | --- | --- |
| Postmortem | CTO, head of customer operations | What the first incident taught, and what changes |
| Stakeholder deck | Board | Fund the incident's fixes and keep the extra engineer through 2027 |

| Document or event | Date |
| --- | --- |
| Technology evaluation approved by the CTO | 27 February 2026 |
| Data architecture and low-level design, first versions | 13 and 20 March 2026 |
| Build; first devices moved | April to August 2026; September 2026 |
| Whole fleet on the stream | End of October 2026 |
| Hot-partition incident | 24 November 2026 |
| Postmortem | 3 December 2026 |
| Data architecture and low-level design updated | 10 December 2026 |
| Board meeting | 11 December 2026 |

## How the documents answer the brief

1. **Write every measurement to a partitioned event stream.** Ingestion checks
   each measurement against the device registry and its schema version, then
   appends it to a durable stream partitioned by device identifier, which keeps
   each device's measurements in order.
2. **Read it twice, at different speeds.** Two consumer groups read the stream
   independently: the alerting processor keeps device state and alerts in a hot
   store, and the history loader feeds the analytical store and a raw archive.
3. **Make replay safe.** Every measurement carries a device sequence number, and
   the alerting processor's rules are pure functions of the measurement and the
   stored state, so reading a partition again into an empty copy of the store
   rebuilds the same state. Notifications are not sent again during a replay.
4. **Bound retention and keep a way back.** The stream keeps 7 days; older
   history comes from the raw archive (2 years), the backfill path. The
   analytical store keeps 5 years and the hot store 90 days of alerts
   (illustrative periods).
5. **Agree on schemas, not code.** Every schema is registered with backward
   compatibility; an incompatible change is a new topic. A measurement that fails
   validation goes to a dead-letter stream with its reason.

## Trade-offs accepted

- Event streams keep order within a partition, not across the stream, and the
  partition key decides ordering, parallelism and hotspot risk.
- The stream is the hardest option to operate; the effort is accepted and
  staffed. A managed service runs the brokers; partitions, consumer lag and
  retention stay with the team.
- The device's customer link stays only in the device registry; the analytical
  store sees a pseudonymous device identifier.

## The risk that happened

The brief asked whether gateways need their own partitioning key. The technology
evaluation answered by naming partition skew as its first risk, with three
mitigations: a rate limit per device, monitoring per partition and a load test of a
hot partition. None of the three was given an owner, and the platform went live
without them.

On 24 November 2026 a firmware update reset the point up to which a gateway had sent
its measurements. One gateway, in a distribution centre, relays 1,200 sensors under
one identifier *(assumed)*; it resent its whole 24-hour buffer at once. All of it
landed on one partition of 256. Every device on that partition shared the delay:
7,800 devices of several hundred customers, with alerts late for an hour and a half
and 27 minutes late at worst *(assumed)*. Nothing was lost, and a replay confirmed
the state.

The lag alert watched the consumer group's average, so it never fired. Lag is now
alerted per partition and ingestion limits each identifier. Four fixes were still
open when the board met: a new key for gateways, a hot-partition test in the release
checks, firmware released in rings, and firmware that keeps its send position across an
update. The lesson the client drew is about the
evaluation, not about streams: a mitigation in a risk table does nothing until it is
a piece of work with an owner and a date.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 2: containers | Ingestion, the stream, the two consumers and their stores | Stakeholder deck |
| C4 level 3: components | Inside the alerting processor | Low-level design |
| Data flow | Ingestion, stream, consumer groups, stores and archive | Data architecture |
| Runtime | A rebuild into a new projection | Low-level design |
| Runtime | A gateway moves to its new partition key | Low-level design |
| Deployment | Placement on Google Cloud (illustration) | Low-level design |

## Tech stack of the design

The handbook leaves products open; the low-level design places the platform on
Google Cloud, region europe-west1, as one illustration.

| Concern | Role | On Google Cloud (illustration) |
| --- | --- | --- |
| Entry | Load balancing in front of ingestion | Cloud Load Balancing |
| Compute | Ingestion, the alerting processor, the history loader | GKE |
| Measurement stream | Durable log, partitioned by device | Managed Service for Apache Kafka |
| Hot store | Device state and alerts | Bigtable |
| Analytical store | History for analysts | BigQuery |
| Raw archive | Backfill beyond stream retention | Cloud Storage |
| Monitoring | Consumer lag, per partition | Cloud Monitoring |


## Provenance

Derived from Appendix A.3 of the *Solutions Architecture Handbook* by Franz César Castro Cuba,
release v6.14.0, with section 10.1.6 that it cites, under CC BY-SA 4.0. Every figure that the
handbook does not give is listed in `assumptions.yaml` and marked illustrative.
Veltrix Energy Services, its people and every figure marked *(assumed)* are fictitious.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Detection and incident response cases*: [Halving SIEM ingest without losing coverage](https://cesarcastrocuba.github.io/docforge-detection-response/site/telemetry-half-cost/index.html)
- *Data architecture cases*: [A product graph and four thousand fridges](https://cesarcastrocuba.github.io/docforge-data-architecture/site/specialized-stores/index.html)
- *Data engineering cases*: [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html)

## Documents

- [Data Architecture: Streaming Telemetry Platform](data-architecture/draft.md)
- [Alerts in seconds, history on demand, from millions of devices](deck/draft.md)
- [Low-Level Design: Alerting Processor](lld/draft.md)
- [Incident Postmortem: Late alerts from a hot partition](postmortem/draft.md)
- [Technology Evaluation: Telemetry Ingestion](tech-eval/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/appendices/appendix-a-worked-architecture-cases.html), section A.3.
