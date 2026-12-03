---
title: Resilient checkout with external payment
summary: A greenfield checkout that accepts orders, reserves stock and takes payment from an external provider without losing an order or charging twice.
source:
  title: Solutions Architecture Handbook (release v6.0.3)
  url: https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
  section: "A.1"
---

# Resilient checkout with external payment

The system accepts an order, reserves inventory, authorizes payment and notifies the customer.
Actors are the customer, the checkout API, the Order service (including the order workflow),
the Inventory service, the Payments service, an external payment provider and the Notification
service. One authoritative order database and an event broker are assumed.

The architecturally significant requirements are illustrative in the handbook:

- 500 order submissions per second at peak;
- p99 order acknowledgment within 2 seconds;
- acknowledged orders are durable;
- no duplicate charge for a given `payment_attempt_id`;
- a broker outage loses no committed order event.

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
