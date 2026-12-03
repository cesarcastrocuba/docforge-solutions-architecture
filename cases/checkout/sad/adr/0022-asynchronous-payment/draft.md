---
title: "Authorize payment asynchronously after acknowledging the order"
doc_type: "adr"
adr_id: 22
status: "accepted"
date: "2026-12-02"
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

<!-- standards -->

# Decision Drivers {#sec-decision_drivers}

- p99 order acknowledgment within 2 seconds [@checkout-handbook-a1].
- No duplicate charge for a given `payment_attempt_id`.
- Compensation logic is material: a declined or failed payment releases stock, and a failure after authorization voids or refunds.

# Considered Options {#sec-considered_options}

- Synchronous payment inside the checkout request
- Two-phase commit across order, inventory and payment
- Asynchronous workflow orchestrated by the Order service

# Decision Outcome {#sec-decision_outcome}

Chosen option: "Asynchronous workflow orchestrated by the Order service", because the product can expose a pending state and reconciliation is operated [@checkout-handbook-a1]. An orchestrator is preferred over choreography because compensation logic is material.

### Consequences {#sec-consequences}

- Good, because customer latency no longer depends on the provider; the acknowledgment budget holds during provider degradation.
- Good, because every state transition has one owner, the order workflow, with durable state.
- Bad, because customers see PAYMENT_PENDING and the product must explain it.
- Bad, because reconciliation becomes an operated process with its own backlog and on-call owner.

### Confirmation {#sec-confirmation}

The readiness review simulates a provider timeout after a successful charge and checks that the order stays PAYMENT_PENDING, that reconciliation finds the charge, and that no second attempt is made. Invariants are validated against the provider's records, not only local counters [@checkout-handbook-a1].

This decision is reversed if the product stops accepting a pending payment state, for example because a channel requires an immediate final answer.

# Pros and Cons of the Options {#sec-pros_and_cons}

Each option, with what speaks for and against it.

### Synchronous payment inside the checkout request

- Good, because the workflow is simpler and the customer gets a final answer at once.
- Bad, because it couples customer latency and availability to the provider and cannot meet the 2-second budget during provider degradation [@checkout-handbook-a1].

### Two-phase commit across order, inventory and payment

- Bad, because two-phase commit is generally unavailable and unsuitable across an external provider [@checkout-handbook-a1].

### Asynchronous workflow orchestrated by the Order service

- Good, because acceptance and payment fail independently.
- Bad, because it needs a pending state, a reconciliation job and compensations instead of rollback.

# More Information {#sec-more_information}

- Derived from the handbook's worked case, Appendix A.1, and the reference sequence in Section 10.7.1.
- [ADR-021: Publish order events using a transactional outbox](../0021-transactional-outbox/draft.md)
