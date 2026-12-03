---
title: "Checkout Platform Architecture Document"
subtitle: "Resilient checkout with external payment"
doc_type: "sad"
system: "Checkout platform"
version: "1.0.0"
status: "approved"
owner: "Checkout architecture"
language: "en"
date: "2026-12-02"
diagram_style: "classic"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Checkout architecture"
  reviewers:
    - "Payments team lead"
    - "Security engineering"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-02"
      author: "Checkout architecture"
      changes: "First baseline, derived from the handbook's worked case A.1"
---

# Introduction and Goals {#sec-introduction_and_goals}

The checkout platform accepts an order, reserves inventory, authorizes payment with an external provider and notifies the customer [@checkout-handbook-a1]. It is a greenfield design: no system is replaced, and cloud products are an illustration rather than a decision.

<!-- standards -->

## Requirements Overview {#sec-requirements_overview}

- A customer submits an order and receives an acknowledgment with an order identifier.
- Inventory is reserved for every accepted order before payment is attempted.
- Payment is authorized by an external provider, and the customer is told the outcome.
- An order that cannot be paid releases its reservation and is rejected.

## Quality Goals {#sec-quality_goals}

In order of priority:

| Quality goal | Scenario |
| :--- | :--- |
| Durability | An acknowledged order is never lost, even if the broker is down [@checkout-handbook-a1]. |
| Correctness | No duplicate charge for a given `payment_attempt_id` [@checkout-handbook-a1]. |
| Performance | 500 order submissions per second at peak, with p99 order acknowledgment within 2 seconds [@checkout-handbook-a1]. |
| Recoverability | A broker outage loses no committed order event [@checkout-handbook-a1]. |

## Stakeholders {#sec-stakeholders}

| Role | Expectation |
| :--- | :--- |
| Customer | A fast acknowledgment and a clear outcome, never a double charge |
| Payments team | One owner for every provider call and a reconciliation they can operate |
| Operations | Queues, workflows and backlogs they can see and drain |
| Security engineering | Card data that never enters the platform's logs |

# Architecture Constraints {#sec-architecture_constraints}

| Constraint | Type | Background |
| :--- | :--- | :--- |
| One authoritative order database | Technical | The order is written in one place, together with its outbox row. |
| Event broker with at-least-once delivery | Technical | Consumers must tolerate duplicates and reordering. |
| External payment provider | Organisational | The provider's contract governs idempotency and timeouts (PAYMENT-AUTH-v1). |
| No distributed transactions | Technical | Two-phase commit is unavailable and unsuitable across an external provider [@checkout-handbook-a1]. |

# Context and Scope {#sec-context_and_scope}

The checkout platform is one system between the customer, the payment provider and the notification channel.

## Business Context {#sec-business_context}

@fig-context shows the checkout platform as one system with its partners.

```diagram
type: c4-context
id: fig-context
title: "Checkout platform"
alt: "The customer places orders on the checkout platform, which authorizes payments with the external payment provider and sends notices through the notification channel."
elements:
  - {id: customer, kind: person, label: "Customer", description: "Places and follows orders"}
  - {id: checkout, kind: system, label: "Checkout platform", description: "Accepts orders, reserves stock and takes payment"}
  - {id: provider, kind: system, external: true, label: "Payment provider", description: "Authorizes card payments"}
  - {id: channel, kind: system, external: true, label: "Notification channel", description: "Delivers e-mail and text messages"}
relations:
  - {from: customer, to: checkout, label: "Places orders", technology: "HTTPS"}
  - {from: checkout, to: provider, label: "Authorizes payments", technology: "HTTPS, mutual TLS"}
  - {from: checkout, to: channel, label: "Sends notices", technology: "HTTPS"}
```

| Partner | Inputs to the system | Outputs from the system |
| :--- | :--- | :--- |
| Customer | Orders with a client idempotency key | Acknowledgments and order status |
| Payment provider | Authorization outcomes and status answers | Authorization requests and status inquiries |
| Notification channel | Delivery receipts | Order notices |

## Technical Context {#sec-technical_context}

| Channel | Protocol | Carries |
| :--- | :--- | :--- |
| Public API | HTTPS with JSON | PlaceOrder and order status |
| PAYMENT-AUTH-v1 | HTTPS with mutual TLS | Authorizations and status inquiries |
| Notification API | HTTPS | Order notices |

# Solution Strategy {#sec-solution_strategy}

| Goal | Approach | Details |
| :--- | :--- | :--- |
| Durability | The order and its OrderAccepted event commit in one transaction | ADR-021 |
| Performance | Payment runs after the acknowledgment, in an orchestrated workflow | ADR-022 |
| Correctness | `payment_attempt_id` is the provider's idempotency key; consumers keep inboxes | @sec-interface |
| Recoverability | An unknown payment outcome is resolved by reconciliation, never by a blind retry | @sec-runtime_timeout |

# Building Block View {#sec-building_block_view}

Level 1 shows the containers; level 2 opens the Order service, where the outbox and the workflow live.

## Whitebox Overall System (Level 1) {#sec-building_blocks_level_1}

@fig-containers shows the containers, who owns each and the asynchronous flow between them.

```diagram
type: c4-container
id: fig-containers
title: "Checkout platform"
orientation: landscape
alt: "The checkout API sends orders to the Order service, which stores them with an outbox in the order database; a relay publishes events to the broker, which feeds Inventory, Payments and Notification; Payments calls the external provider."
relation_labels: technology
contrast: aa
elements:
  - {id: customer, kind: person, label: "Customer", description: "Places orders", at: [0, 0]}
  - {id: api, kind: container, label: "Checkout API", technology: "REST", description: "Accepts PlaceOrder", at: [0, 1]}
  - {id: orders, kind: container, label: "Order service", technology: "Service + workflow", description: "Owns the order lifecycle", at: [0, 2]}
  - {id: db, kind: database, label: "Order database", technology: "Relational", description: "Orders and outbox", at: [0, 3]}
  - {id: broker, kind: queue, label: "Event broker", technology: "At least once", description: "Order and payment events", at: [1, 2]}
  - {id: inventory, kind: container, label: "Inventory service", technology: "Service", description: "Reserves stock", at: [1, 1]}
  - {id: payments, kind: container, label: "Payments service", technology: "Service", description: "Calls the provider", at: [2, 2]}
  - {id: notify, kind: container, label: "Notification service", technology: "Service", description: "Tells the customer", at: [1, 3]}
  - {id: provider, kind: system, external: true, label: "Payment provider", description: "Authorizes payments", at: [2, 0]}
boundaries:
  - {id: platform, label: "Checkout platform", contains: [api, orders, db, broker, inventory, payments, notify]}
relations:
  - {from: customer, to: api, label: "Places orders", technology: "HTTPS"}
  - {from: api, to: orders, label: "PlaceOrder", technology: "gRPC"}
  - {from: orders, to: db, label: "Order and outbox", technology: "SQL"}
  - {from: orders, to: broker, label: "Relay publishes", technology: "AMQP"}
  - {from: broker, to: inventory, label: "Reserve", technology: "AMQP"}
  - {from: broker, to: payments, label: "AuthorizePayment", technology: "AMQP"}
  - {from: broker, to: notify, label: "Outcome", technology: "AMQP"}
  - {from: payments, to: provider, label: "Authorize", technology: "HTTPS mTLS"}
```

| Building block | Responsibility | Owner |
| :--- | :--- | :--- |
| Checkout API | Validates PlaceOrder and its client idempotency key | Checkout team |
| Order service | Writes the order as ACCEPTED with its outbox row; runs the order workflow | Checkout team |
| Order database | The authoritative store of orders, outbox rows and workflow state | Checkout team |
| Event broker | Delivers events at least once | Platform team |
| Inventory service | Reserves and releases stock | Inventory team |
| Payments service | Records each attempt, calls the provider, publishes the outcome | Payments team |
| Notification service | Sends order notices | Customer communications |

## Level 2: Order service {#sec-building_blocks_level_2}

@fig-components opens the Order service, where acceptance and the workflow share one database but not one transaction.

```diagram
type: c4-component
id: fig-components
title: "Order service"
orientation: landscape
alt: "The order endpoint writes orders and outbox rows through the order repository; the outbox relay reads the outbox and publishes; the workflow consumes outcomes through an inbox and drives the saga; reconciliation resolves unknown payments."
elements:
  - {id: endpoint, kind: component, label: "Order endpoint", technology: "gRPC handler", description: "Accepts PlaceOrder", at: [1, 0]}
  - {id: repo, kind: component, label: "Order repository", technology: "SQL", description: "Order and outbox in one transaction", at: [1, 1]}
  - {id: relay, kind: component, label: "Outbox relay", technology: "Poller", description: "Publishes at least once", at: [1, 3]}
  - {id: workflow, kind: component, label: "Order workflow", technology: "Saga orchestrator", description: "Durable saga state", at: [0, 1]}
  - {id: inbox, kind: component, label: "Inbox", technology: "SQL", description: "Suppresses duplicates", at: [0, 2]}
  - {id: recon, kind: component, label: "Reconciliation", technology: "Scheduled job", description: "Queries unknown outcomes", at: [0, 0]}
  - {id: db, kind: database, external: true, label: "Order database", technology: "Relational", at: [1, 2]}
  - {id: broker, kind: queue, external: true, label: "Event broker", technology: "At least once", at: [0, 3]}
relations:
  - {from: endpoint, to: repo, label: "Writes order"}
  - {from: repo, to: db, label: "Commits", technology: "SQL"}
  - {from: relay, to: db, label: "Reads outbox", technology: "SQL"}
  - {from: relay, to: broker, label: "Publishes", technology: "AMQP"}
  - {from: broker, to: inbox, label: "Delivers outcomes", technology: "AMQP"}
  - {from: inbox, to: workflow, label: "Hands on once"}
  - {from: recon, to: workflow, label: "Resolves unknown"}
```

# Runtime View {#sec-runtime_view}

Two scenarios matter most: the order that is paid, and the payment whose outcome is unknown.

## Scenario 1: Order and payment {#sec-runtime_order}

The reference sequence separates order acceptance from payment authorization, so every step has a named owner [@checkout-handbook-10-7]. @fig-sequence follows an order whose payment is authorized. Asynchronous messages pass through the event broker, and the inventory reservation that comes between acknowledgment and payment is left out of the figure; if it fails, the order becomes REJECTED and no payment is attempted [@checkout-handbook-10-7].

```diagram
type: sequence
id: fig-sequence
title: "Order and payment"
alt: "Checkout sends PlaceOrder; Order commits the order with its outbox row and returns the order id; after OrderAccepted and a stock reservation the workflow sends AuthorizePayment; Payments calls the provider and reports AUTHORIZED; the order is confirmed."
participants:
  - {id: api, kind: container, label: "Checkout API"}
  - {id: orders, kind: container, label: "Order service"}
  - {id: payments, kind: container, label: "Payments"}
  - {id: provider, kind: system, external: true, label: "Provider"}
messages:
  - {from: api, to: orders, label: "PlaceOrder with idempotency key"}
  - {from: orders, to: api, label: "order_id (ACCEPTED)", kind: reply}
  - {from: orders, to: payments, label: "AuthorizePayment", kind: async}
  - {from: payments, to: provider, label: "Authorize with payment_attempt_id"}
  - {from: provider, to: payments, label: "AUTHORIZED", kind: reply}
  - {from: payments, to: orders, label: "PaymentAuthorized: order CONFIRMED", kind: async}
```

## Scenario 2: Provider timeout {#sec-runtime_timeout}

A network timeout does not mean a decline [@checkout-handbook-a4]. The outcome is UNKNOWN, the order stays PAYMENT_PENDING, and reconciliation queries the provider before any new attempt [@checkout-handbook-a1].

```diagram
type: sequence
id: fig-timeout
title: "Provider timeout and reconciliation"
alt: "Payments calls the provider and the call times out; Payments records UNKNOWN and the order stays PAYMENT_PENDING; reconciliation later asks the provider for the status of the same attempt and records the answer."
participants:
  - {id: orders, kind: container, label: "Order service"}
  - {id: payments, kind: container, label: "Payments"}
  - {id: recon, kind: container, label: "Reconciliation"}
  - {id: provider, kind: system, external: true, label: "Provider"}
messages:
  - {from: orders, to: payments, label: "AuthorizePayment", kind: async}
  - {from: payments, to: provider, label: "Authorize with payment_attempt_id"}
  - {from: provider, to: payments, label: "No answer: timeout", kind: reply}
  - {from: payments, to: orders, label: "UNKNOWN: stay PAYMENT_PENDING", kind: async}
  - {from: recon, to: provider, label: "Status of payment_attempt_id"}
  - {from: provider, to: recon, label: "AUTHORIZED or DECLINED", kind: reply}
  - {from: recon, to: orders, label: "Resolved outcome", kind: async}
```

| Failure | Behaviour |
| :--- | :--- |
| Broker unavailable | Committed outbox rows accumulate; checkout keeps acknowledging durable orders until storage or backlog limits are reached, then sheds load. |
| Relay crash after publish | Duplicate events are expected and suppressed by consumer inboxes. |
| Payment declined | The reservation is released and the order becomes REJECTED. |
| Failure after authorization | The authorization is voided as a new business action, or refunded if funds were captured; neither is a distributed rollback. |

# Deployment View {#sec-deployment_view}

The handbook leaves cloud products open; this section shows one placement.

## Infrastructure Level 1 {#sec-infrastructure_level_1}

The handbook leaves cloud products open. @fig-deployment places the design on Azure as one illustration [@checkout-assumptions]; another cloud would keep the same building blocks.

```diagram
type: deployment
id: fig-deployment
title: "Deployment on Azure (illustration)"
orientation: landscape
alt: "Customers reach an Azure region where an application gateway forwards to the checkout services on Azure Kubernetes Service; the services use Azure Database for PostgreSQL and Azure Service Bus; Payments leaves through a NAT gateway to the payment provider."
relation_labels: technology
icon_theme: azure
elements:
  - {id: gateway, kind: container, label: "Application gateway", technology: "Application Gateway with WAF", description: "TLS and WAF at the edge", icon: azure/application-gateways, at: [0, 0]}
  - {id: services, kind: container, label: "Checkout services", technology: "Azure Kubernetes Service", description: "API, order, inventory, payments, notification", icon: azure/aks, at: [0, 1]}
  - {id: db, kind: database, label: "Order database", technology: "Azure Database for PostgreSQL", icon: azure/azure-database-postgresql-server, at: [0, 2]}
  - {id: broker, kind: queue, label: "Event broker", technology: "Azure Service Bus", icon: azure/service-bus, at: [1, 1]}
  - {id: nat, kind: container, label: "Egress", technology: "NAT gateway", description: "Fixed egress addresses", icon: azure/nat, at: [1, 2]}
  - {id: provider, kind: system, external: true, label: "Payment provider", description: "Allows known addresses only", at: [1, 3]}
nodes:
  - {id: region, label: "Azure region", technology: "West Europe", icon: azure/region, contains: [gateway, services, db, broker, nat]}
relations:
  - {from: gateway, to: services, label: "Routes", technology: "HTTPS 443"}
  - {from: services, to: db, label: "Orders, outbox", technology: "PostgreSQL 5432"}
  - {from: services, to: broker, label: "Events", technology: "AMQP 5671"}
  - {from: services, to: nat, label: "Provider calls", technology: "HTTPS 443"}
  - {from: nat, to: provider, label: "Authorize", technology: "HTTPS 443 mTLS"}
```

## Infrastructure Level 2 {#sec-infrastructure_level_2}

The provider allows calls only from known egress addresses, so every provider call leaves through the NAT gateway. The order database runs with a zone-redundant standby; the broker uses its premium tier for zone redundancy.

# Cross-cutting Concepts {#sec-cross_cutting_concepts}

Three concepts run through every building block: idempotency, observability and contracts.

## Idempotency {#sec-concept_idempotency}

The client idempotency key protects PlaceOrder. Every consumer keeps an inbox, recorded in the same transaction as its local state change. Payments sends `payment_attempt_id` as the provider's idempotency key [@checkout-handbook-a4].

## Observability {#sec-concept_observability}

Every request carries `traceparent` and a non-sensitive correlation identifier; payment card data is never logged [@checkout-handbook-a4]. Operations watch queue age, stuck workflows, duplicate suppression, reconciliation backlog and p99 acknowledgment latency [@checkout-handbook-a1].

## Interface contracts {#sec-interface}

The contract with the provider is PAYMENT-AUTH-v1, specified in the case's interface specification. Breaking changes need a new major version and an agreed migration window.

# Architecture Decisions {#sec-architecture_decisions}

<!-- adr-index -->

# Quality Requirements {#sec-quality_requirements}

The quality goals of section 1, with how each is measured.

## Quality Requirements Overview {#sec-quality_requirements_overview}

| Quality | Requirement | Measured by |
| :--- | :--- | :--- |
| Durability | No acknowledged order lost | Relay crash tests before and after publish |
| Correctness | No duplicate charge | Duplicate and reordered event tests, checked against the provider's records |
| Performance | p99 acknowledgment within 2 seconds at 500 submissions per second [@checkout-handbook-a1] | Load test at peak rate |
| Recovery | Orders and payments: RTO 15 min, RPO 1 min (illustrative) | Failover drill of the order database |

## Quality Scenarios {#sec-quality_scenarios}

| Scenario | Stimulus | Expected response |
| :--- | :--- | :--- |
| Broker outage | The broker is unreachable | Orders are still acknowledged; outbox rows wait and drain later |
| Provider timeout after a successful charge | The provider charges but the answer is lost | The order stays PAYMENT_PENDING; reconciliation finds the charge; no second attempt |
| Poison message | A consumer cannot process an event | The event goes to the dead-letter path with an alert |

# Risks and Technical Debts {#sec-risks_and_technical_debt}

| Risk | Mitigation |
| :--- | :--- |
| Reconciliation backlog grows during a long provider incident | Monitor the backlog and agree a manual review path with the provider |
| Outbox age exceeds its objective at high volume | ADR-021's review trigger: reconsider change data capture |
| The product stops accepting a pending payment state | ADR-022 lists this as the condition that reverses the decision |

# Glossary {#sec-glossary}

| Term | Meaning |
| :--- | :--- |
| Outbox | A table written in the same transaction as the business change, from which events are published |
| Inbox | A record of processed message identifiers that suppresses duplicates |
| PAYMENT_PENDING | The order state while the payment outcome is not yet known |
| Saga | A sequence of local transactions coordinated by a workflow, with compensations instead of rollback |

# Annexes {#sec-annexes}

Supplementary architecture material.

# Viewpoints and Correspondences (ISO/IEC/IEEE 42010) {#ann-viewpoints}

Each view in this document follows a viewpoint that states which concerns from @sec-stakeholders it answers:

| Viewpoint | Concerns framed | Stakeholders | Model kinds | View |
| :--- | :--- | :--- | :--- | :--- |
| Context | Who places orders, which external provider is called, what is in scope | Customer, payments team | C4 system context | @sec-context_and_scope |
| Building blocks | Who owns each step of an order and each provider call | Payments team, operations | C4 containers and components | @sec-building_block_view |
| Runtime | Acknowledgment, payment outcome, timeout and reconciliation | Customer, payments team, operations | Sequence diagrams | @sec-runtime_view |
| Deployment | Where the services run, how they reach the provider, what operations can see | Operations, security engineering | Deployment diagram | @sec-deployment_view |

Correspondence rules between the views:

- Every communication partner in the business context appears as an interface in level 1 of the building block view.
- Every container in the building block view runs on a node in the deployment view.
- The runtime scenarios only use building blocks from the building block view.
- Every stakeholder concern is answered by at least one view.
- Every ADR cited exists; DocForge checks this on validation.
