---
title: "Publish order events using a transactional outbox"
doc_type: "adr"
adr_id: 21
status: "accepted"
date: "2026-12-02"
decision_makers:
  - "Checkout architecture"
  - "Order service team lead"
consulted:
  - "Platform team"
  - "Payments team lead"
informed:
  - "Inventory team"
  - "Customer communications"
tags:
  - "messaging"
  - "consistency"
language: "en"
---

# Context and Problem Statement {#sec-context}

Order state is stored in a relational database; downstream processing uses an asynchronous broker. A direct dual write can leave the two inconsistent [@checkout-handbook-a5]. If the database commits and the broker publish fails, a committed order is never processed; if the publish succeeds and the commit fails, consumers act on an order that does not exist.

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- A broker outage loses no committed order event [@checkout-handbook-a1].
- Acknowledged orders are durable, so checkout keeps working when the broker is down.
- Consumers can be made idempotent; exactly-once delivery is not available.

# Considered Options {#sec-considered_options}

- Commit to the database, then publish to the broker
- Transactional outbox with polling relay
- Outbox relayed by change data capture

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Transactional outbox with polling relay", because it writes business state and an outbox envelope atomically and publishes with a monitored relay, without a new platform component [@checkout-handbook-a5]. Consumers must be idempotent.

Status: accepted; review after 90 days of production telemetry [@checkout-handbook-a5].

### Consequences {#sec-consequences}

- Good, because no committed event is lost across relay crash points.
- Good, because checkout keeps acknowledging durable orders while the broker is down; outbox rows wait and drain later.
- Bad, because of additional outbox storage, relay operation, backlog monitoring and duplicate handling [@checkout-handbook-a5].
- Bad, because delivery remains at least once; effectively-once business effects require consumer controls such as inboxes.

### Confirmation {#sec-confirmation}

Acceptance: no committed event lost across relay crash points, and stable business outcomes under duplicate delivery [@checkout-handbook-a5]. The readiness review kills the relay before and after publish and delivers events twice.

Review trigger: outbox age persistently exceeds its objective, or event volume makes polling cost unacceptable; then the change data capture relay is reconsidered [@checkout-handbook-a5]. The illustrative objective for outbox age is listed in the case assumptions [@checkout-assumptions].

# Pros and Cons of the Options {#sec-pros_and_cons}

Each option, with what speaks for and against it.

### Commit to the database, then publish to the broker

- Good, because it is the simplest code path.
- Bad, because a crash between commit and publish loses the event, and a retry after a lost acknowledgment duplicates it.

### Transactional outbox with polling relay

- Good, because the order and its event commit or fail together.
- Good, because the relay is ordinary application code the team already operates.
- Bad, because polling adds database load and some publication delay.

### Outbox relayed by change data capture

- Good, because publication delay and polling load are lower at high volume.
- Bad, because it adds a change data capture pipeline to run and secure.

# More Information {#sec-more_information}

- Derived from the handbook's worked ADR example, Appendix A.5, and Section 10.3.1 on the transactional outbox.
- [ADR-022: Authorize payment asynchronously after acknowledging the order](../0022-asynchronous-payment/draft.md)
