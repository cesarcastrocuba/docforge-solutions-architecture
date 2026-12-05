---
title: Resilient checkout with external payment
summary: A greenfield checkout that accepts orders, reserves stock and takes payment from an external provider without losing an order or charging twice.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.1"
---
# Resilient checkout with external payment

A greenfield checkout must accept an order, reserve stock, take payment from an
external provider and tell the customer the outcome, at peak load, without ever
losing an acknowledged order or charging a customer twice.

## The problem

The payment provider answers in a few seconds, and sometimes not at all. If the
checkout waited for it before acknowledging the order, the provider's slowest
calls would break the two-second acknowledgment at peak, and a timeout would
leave the system unsure whether the customer was charged. Retrying blindly after
such a timeout is how double charges happen. On the other side, the event that
tells inventory and notifications about a new order must not be lost when the
event broker is down, or an order exists that the rest of the system never hears
about.

Actors are the customer, the checkout API, the Order service with its order
workflow, the Inventory service, the Payments service, the external payment
provider and the Notification service. One authoritative order database and an
event broker are assumed.

## What the design must meet

The handbook's architecturally significant requirements, in priority order. The
figures are illustrative in the handbook.

| Quality goal | Requirement |
| --- | --- |
| Durability | An acknowledged order is never lost, even if the broker is down |
| Correctness | No duplicate charge for a given `payment_attempt_id` |
| Performance | 500 order submissions per second at peak; p99 acknowledgment within 2 seconds |
| Recoverability | A broker outage loses no committed order event |

## The solution, step by step

1. **Acknowledge first, pay after.** The order is acknowledged as soon as it is
   durable; an orchestrated order workflow then reserves stock and authorizes
   payment (ADR-022). Customer
   latency no longer depends on the provider.
2. **Commit the order and its event together.** The order and its
   `OrderAccepted` event are written in one database transaction through a
   transactional outbox, and a relay publishes the event when the broker is
   available (ADR-021).
3. **Make every charge idempotent.** `payment_attempt_id` is the provider's
   idempotency key, and every consumer keeps an inbox, so a retried message never
   repeats its effect. The contract with the provider is
   PAYMENT-AUTH-v1.
4. **Resolve unknown outcomes by reconciliation.** After a provider timeout the
   order stays `PAYMENT_PENDING`; a reconciliation job asks the provider what
   happened instead of charging again.

## Trade-offs accepted

- Customers can see `PAYMENT_PENDING`, and the product has to explain it.
- Reconciliation becomes an operated process, with its own backlog and on-call
  owner.
- The decision is reversed if the product stops accepting a pending payment
  state, for example because a channel needs an immediate final answer.

## Risks the documents track

| Risk | Mitigation |
| --- | --- |
| The reconciliation backlog grows during a long provider incident | Monitor the backlog and agree a manual review path with the provider |
| Outbox age exceeds its objective at high volume | ADR-021's review trigger: reconsider change data capture |

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 1: system context | The checkout and its neighbours | SAD, section 3 |
| C4 level 2: containers | API, services, order database and broker | SAD, section 5 |
| C4 level 3: components | Inside the Order service | SAD, section 5, level 2 |
| Runtime | Order and payment; provider timeout | SAD, section 6 |
| Deployment | Placement on Azure (illustration) | SAD, section 7 |
| Data flow | Trust boundaries for STRIDE | Threat model |

## Tech stack of the design

The handbook leaves cloud products open; the deployment view places the design
on Azure as one illustration, and another cloud would keep the same building
blocks.

| Concern | Choice in the illustration | Decided in |
| --- | --- | --- |
| Compute | Azure Kubernetes Service | SAD, section 7 |
| Order data | Azure Database for PostgreSQL, zone-redundant standby | SAD, section 7 |
| Events | Azure Service Bus (premium), fed by the transactional outbox | ADR-021, SAD section 7 |
| Ingress and egress | Application gateway in; NAT gateway out to the provider's allow-list | SAD, section 7 |
| Payment | External provider through PAYMENT-AUTH-v1, mutual TLS | Interface specification |

## Documents

| Document | What it answers |
| --- | --- |
| Software architecture document | How the checkout is built, in the twelve arc42 sections |
| ADR-021 and ADR-022 | Why events leave through an outbox, and why payment runs after the order is acknowledged |
| Threat model | Where the trust boundaries are and what can go wrong at each |
| Interface specification | The contract with the payment provider (PAYMENT-AUTH-v1) |
| Readiness review | Whether the checkout may go live, against the handbook's verification plan |
| Stakeholder deck | The case in ten slides, full and condensed |

## Source

Derived from Appendix A.1, A.4 and A.5 of the *Solutions Architecture Handbook* by Franz César
Castro Cuba, release v6.0.3, under CC BY-SA 4.0. The handbook leaves cloud products open; the
deployment view places the design on Azure as an illustration. Every figure that the handbook
does not give is listed in `assumptions.yaml` and marked illustrative.
