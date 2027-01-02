# Publish order events using a transactional outbox

2026-03-06
<a id="sec-context"></a>

# Context and Problem Statement

Order state is stored in a relational database; downstream processing uses an asynchronous broker. A direct dual write can leave the two inconsistent [1]. If the database commits and the broker publish fails, a committed order is never processed; if the publish succeeds and the commit fails, consumers act on an order that does not exist.

This is not hypothetical for Harbourline. On Black Friday 2025, the commerce suite published order events after its database commit, as a separate step, and a few hundred orders were charged without the warehouse ever hearing about them (assumed, see the case brief). The new checkout must close that gap at 500 order submissions per second [2], while the broker may be unavailable for minutes at a time.

The forces pull in different directions:

- **Atomicity.** The order and the fact that it was accepted must be recorded together, or not at all.
- **Availability of acknowledgment.** A customer's order should be acknowledged even when the broker is down, because the broker is not needed to make the order durable.
- **Operational cost.** The build has three teams for two quarters (assumed, see the case brief). The platform team runs the shared cloud estate, not a service's own components, so whatever this decision adds is built, secured and run by those three teams.
- **Delivery semantics.** The broker delivers at least once. Exactly-once delivery is not available end to end, so duplicate handling is needed whichever option is chosen.

How should the Order service publish `OrderAccepted` so that no committed order is ever missing downstream?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

1. A broker outage loses no committed order event [2].
2. Acknowledged orders are durable, so checkout keeps acknowledging when the broker is down.
3. The mechanism can be built and operated by the existing teams within the budget.
4. Publication delay stays small enough that downstream steps (reservation, payment) start within seconds.
5. Consumers can be made idempotent; exactly-once delivery is not assumed.

<a id="sec-considered_options"></a>

# Considered Options

- Commit to the database, then publish to the broker
- Transactional outbox with polling relay
- Outbox relayed by change data capture

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Transactional outbox with polling relay", because it writes business state and an outbox envelope atomically and publishes with a monitored relay, without a new platform component [1]. It is the only option that meets drivers 1 to 3 together; change data capture meets 1, 2 and 4 better but fails driver 3 for this team today. Consumers must be idempotent.

Status: accepted; review after 90 days of production telemetry [1].

<a id="sec-consequences"></a>

## Consequences

- Good, because no committed event is lost across relay crash points: the outbox row exists if and only if the order does.
- Good, because checkout keeps acknowledging durable orders while the broker is down; outbox rows wait and drain later.
- Good, because the relay is ordinary application code in the Order service, deployed and monitored with it.
- Bad, because of additional outbox storage, relay operation, backlog monitoring and duplicate handling [1].
- Bad, because delivery remains at least once; effectively-once business effects require consumer controls such as inboxes in Inventory, Payments, Notification and the order workflow.
- Bad, because polling adds read load on the order database and a publication delay of up to one polling interval.
- Neutral, because published rows must be purged on a schedule; the retention of published rows is an operational setting, with one lower limit: the last hour of rows stays, because it is published again after the loss of a region.

<a id="sec-confirmation"></a>

## Confirmation

Acceptance: no committed event lost across relay crash points, and stable business outcomes under duplicate delivery [1]. Before go-live, the readiness review runs these tests in the test environment:

| Test | Pass condition |
| :--- | :--- |
| Kill the relay after reading a batch and before publishing | Every row is published after restart |
| Kill the relay after publishing and before marking rows | Rows are published again; consumer inboxes suppress the duplicates |
| Make the broker unreachable for 10 minutes at peak rate | Orders keep being acknowledged; the backlog of about 300,000 events drains after recovery; no event missing |
| Hold one transaction open while later ones commit and are published | The late row is published too |
| Deliver every event twice and in a shuffled order | No duplicate reservation, charge or notice |

In production, the age of the oldest unpublished outbox row is monitored against its objective of 30 seconds [3]. Code review checks that no service publishes order events outside the outbox.

Review trigger: outbox age persistently exceeds its objective, or event volume makes polling cost unacceptable; then the change data capture relay is reconsidered [1].

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Commit to the database, then publish to the broker

The commerce suite works this way today.

- Good, because it is the simplest code path and needs no extra table.
- Good, because publication is immediate when everything works.
- Bad, because a crash between commit and publish loses the event; this is the failure that lost order events in the last peak incident.
- Bad, because a retry after a lost broker acknowledgment duplicates the event, so consumers still need inboxes.
- Bad, because checkout cannot acknowledge an order while the broker is down without accepting that its event may never be published.

## Transactional outbox with polling relay

- Good, because the order and its event commit or fail together.
- Good, because the relay is ordinary application code the team already operates.
- Good, because a broker outage only delays publication; the backlog is visible as outbox age.
- Bad, because polling adds database load and some publication delay.
- Bad, because the relay is a new process to monitor, with its own failure modes.

## Outbox relayed by change data capture

- Good, because publication delay and polling load are lower at high volume.
- Good, because the application only writes the outbox row; no relay code to maintain.
- Bad, because it adds a change data capture pipeline to run and secure, with access to the database's replication stream.
- Bad, because the team has no experience operating one, and the budget has no room to build that experience before go-live.

<a id="sec-more_information"></a>

# More Information

- Derived from the handbook's worked ADR example, Appendix A.5, and Section 10.3.1 on the transactional outbox.
- The SAD describes the relay in its building block view (level 2) and the broker outage in its runtime view (scenario 3).
- Related risk: R-2 in the SAD, outbox age exceeding its objective at high volume.
- [ADR-022: Authorize payment asynchronously after acknowledging the order](../0022-asynchronous-payment/draft.md)

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.5: Architecture decision record, example*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.1: Reference design, resilient checkout with external payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
3. DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.
