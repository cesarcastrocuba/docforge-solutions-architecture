---
title: "Authorize payment asynchronously after acknowledging the order"
doc_type: "adr"
adr_id: 22
status: "accepted"
date: "2026-03-06"
decision_makers:
  - "Checkout architecture"
  - "Product owner, checkout"
consulted:
  - "Payments team lead"
  - "Customer service lead"
informed:
  - "Operations"
tags:
  - "payments"
  - "workflow"
language: "en"
---

# Context and Problem Statement {#sec-context}

Checkout must acknowledge an order within its latency budget while payment depends on an external provider whose latency and availability the platform does not control [@checkout-handbook-a1]. Where does payment authorization run: inside the checkout request, or after the order is acknowledged?

Harbourline's current checkout calls the provider inside the customer's request. On an ordinary day its p99 is about 1.2 seconds; when the provider degrades it rises above 8 seconds, requests time out at the edge, customers retry, and retries without an idempotency key become second charges (assumed, see the case brief). The new checkout must hold p99 acknowledgment within 2 seconds at 500 order submissions per second [@checkout-handbook-a1], and must never charge twice for one `payment_attempt_id`.

The forces:

- **Latency budget.** Two seconds at p99 leaves no room for a dependency whose own p95 is about one second on a good day [@checkout-assumptions].
- **Unknown outcomes.** A timed-out authorization may or may not have charged the customer. Whatever the design, that case must be resolved by asking the provider, not by trying again.
- **Compensation.** Stock is reserved before payment; a declined or failed payment must release it, and a failure after authorization must void or refund. This logic has to live somewhere visible.
- **Strong customer authentication.** European rules require the customer to authenticate a card payment they start [@checkout-sca-rts]. An authorization that runs after the customer has left cannot ask for it.
- **Product experience.** Taking payment after the acknowledgment means a customer can see "payment pending". That is a product decision, not only a technical one.

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

In order of weight:

1. No duplicate charge for a given `payment_attempt_id` [@checkout-handbook-a1].
2. p99 order acknowledgment within 2 seconds at peak, including while the provider degrades [@checkout-handbook-a1].
3. Compensation logic is material: a declined or failed payment releases stock, and a failure after authorization voids or refunds [@checkout-handbook-a1].
4. Every order's state, and who moves it next, is visible to operations.
5. The product can explain the result to the customer.

# Considered Options {#sec-considered_options}

- Synchronous payment inside the checkout request
- Two-phase commit across order, inventory and payment
- Asynchronous workflow orchestrated by the Order service
- Asynchronous choreography between the services

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Asynchronous workflow orchestrated by the Order service", because the product can expose a pending state and reconciliation is operated [@checkout-handbook-a1]. It is the only option that meets drivers 1 and 2 together. An orchestrator is preferred over choreography because compensation logic is material (driver 3) and one component then holds each order's state (driver 4).

The decision rests on a product assumption: customers accept a short "payment pending" state. Product management and customer service agreed to it at the design review; the wording shown to customers is theirs.

It rests on a second assumption, confirmed by the provider: the hosted fields run 3-D Secure before the order is placed, and the token carries the result, so the later authorization needs no customer. An authorization that the issuing bank refuses for missing authentication counts as a decline.

## Consequences {#sec-consequences}

- Good, because customer latency no longer depends on the provider; the acknowledgment budget holds during provider degradation.
- Good, because Payments can hold back authorizations while the provider fails; inside a request, a customer would be waiting.
- Good, because every state transition has one owner, the order workflow, with durable state, so a restart resumes every order where it was.
- Good, because an unknown outcome has a defined path: PAYMENT_PENDING, then reconciliation, never a blind retry.
- Bad, because customers see PAYMENT_PENDING and the product must explain it.
- Bad, because reconciliation becomes an operated process with its own backlog and on-call owner.
- Bad, because the Order service owns more logic (the saga and its compensations), which concentrates change in one team.
- Neutral, because the payment result reaches the customer by notification rather than in the checkout response; the storefront must show the order status page.

## Confirmation {#sec-confirmation}

The readiness review runs these tests before go-live, and invariants are validated against the provider's records, not only local counters [@checkout-handbook-a1]:

| Test | Pass condition |
| :--- | :--- |
| Provider timeout after a successful charge | The order stays PAYMENT_PENDING; reconciliation finds the charge; no second attempt |
| Provider latency raised tenfold at peak rate | p99 acknowledgment stays within 2 seconds; the circuit breaker opens |
| Payment declined | Stock is released; the order is REJECTED; the customer is told |
| Failure after authorization | The authorization is voided as a new action; no distributed rollback |
| Authorization answer that arrives after reconciliation resolved the order (the handbook's delayed callback; this provider sends none) | The answer is recorded and changes nothing |

In production, the reconciliation backlog is monitored: 99% of unknown payments should be resolved within one hour, and an order still pending after four hours goes to manual review [@checkout-assumptions].

This decision is reversed if the product stops accepting a pending payment state, for example because a channel requires an immediate final answer.

# Pros and Cons of the Options {#sec-pros_and_cons}

## Synchronous payment inside the checkout request

- Good, because the workflow is simpler and the customer gets a final answer at once.
- Good, because no pending state has to be explained.
- Bad, because it couples customer latency and availability to the provider and cannot meet the 2-second budget during provider degradation [@checkout-handbook-a1].
- Bad, because a timeout inside the request leaves the customer and the platform unsure of the outcome, which invites the retries that caused the last peak's double charges.

## Two-phase commit across order, inventory and payment

- Good, because, where it works, all three changes commit or none does.
- Bad, because two-phase commit is generally unavailable and unsuitable across an external provider [@checkout-handbook-a1]; the provider offers no prepare phase.
- Bad, because a coordinator failure blocks every participant holding locks, at peak.

## Asynchronous workflow orchestrated by the Order service

- Good, because acceptance and payment fail independently.
- Good, because the saga's state and compensations are in one place that operations can query.
- Bad, because it needs a pending state, a reconciliation job and compensations instead of rollback.

## Asynchronous choreography between the services

- Good, because it needs no central component; each service reacts to the events it cares about.
- Good, because it has the same latency benefit as the orchestrated workflow.
- Bad, because compensation logic would be spread across Inventory, Payments and the Order service, and no one place could say where an order is stuck.
- Bad, because adding a step later (for example a fraud check) means changing several services' subscriptions.

# More Information {#sec-more_information}

- Derived from the handbook's worked case, Appendix A.1, and the reference sequence in Section 10.7.1.
- The SAD shows the order and payment sequence (scenario 1), the provider timeout (scenario 2) and the decline (scenario 4).
- Related risks in the SAD: R-1 (reconciliation backlog), R-3 (pending state no longer accepted), R-4 (customers misread "payment pending").
- [ADR-021: Publish order events using a transactional outbox](../0021-transactional-outbox/draft.md)
