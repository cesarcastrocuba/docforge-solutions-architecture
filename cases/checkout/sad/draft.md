# Checkout Platform Architecture Document

*Resilient checkout with external payment*

2026-03-06
<a id="sec-introduction_and_goals"></a>

# Introduction and Goals

The checkout platform accepts an order, reserves inventory, authorizes payment with an external provider and notifies the customer [1]. It is built for Harbourline Outfitters, an online outdoor retailer whose current checkout runs inside a hosted commerce suite that is being retired (see the case brief). The platform is built new rather than adapted from the suite; moving traffic from the suite is a separate cut-over plan and is not described here. Cloud products in this document are an illustration rather than a decision [2].

This document is for the architecture review board, the teams that build and run the platform, and security engineering. It records how the platform meets its quality goals, which decisions shaped it and which risks remain. It does not specify the provider contract in detail (that is PAYMENT-AUTH-v1, in the interface specification) or the threats and controls (that is the threat model).

This document follows [arc42 9.1](https://arc42.org), [C4 model](https://c4model.com) and ISO/IEC/IEEE 42010:2022 (viewpoints annex). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-requirements_overview"></a>

## Requirements Overview

The platform has six functional requirements. They come from the handbook's worked case and the client's brief.

| ID | Requirement | Source |
| :--- | :--- | :--- |
| F-1 | A customer submits an order and receives an acknowledgment with an order identifier. | [1] |
| F-2 | Inventory is reserved for every accepted order before payment is attempted. | [3] |
| F-3 | Payment is authorized by the external provider, and the customer is told the outcome. | [1] |
| F-4 | An order whose payment is declined releases its reservation and becomes REJECTED. | [1] |
| F-5 | An order whose payment outcome is unknown stays PAYMENT_PENDING until reconciliation resolves it. | [1] |
| F-6 | If an order cannot proceed after authorization, the authorization is voided, or a refund is issued if funds were captured. | [1] |

What makes these requirements architecturally hard is not the steps but their failure modes. The provider is slow and sometimes silent; the broker delivers at least once and can be down; clients and gateways retry. Every requirement must hold through those failures, at peak load.

<a id="sec-quality_goals"></a>

## Quality Goals

In order of priority; the four scenarios are the handbook's [1]. The ranking matters when two goals conflict: durability wins over latency, which is why the platform may shed load rather than acknowledge an order it cannot store. The durability goal holds for every failure inside the region. For the loss of a whole region it has a limit, which [Infrastructure Level 2](#sec-infrastructure_level_2) states.

| Rank | Quality goal | Scenario | Why it ranks here |
| :--- | :--- | :--- | :--- |
| 1 | Durability | An acknowledged order is never lost, even if the broker is down. | An acknowledged order is a promise to the customer; losing it is the failure the brief names first. |
| 2 | Correctness | No duplicate charge for a given `payment_attempt_id`. | A double charge costs refunds, complaints and trust; Black Friday 2025 produced about 1,900 of them (assumed, see the case brief). |
| 3 | Performance | 500 order submissions per second at peak, with p99 order acknowledgment within 2 seconds. | Peak events produce most of the margin; a slow checkout loses orders to abandonment. |
| 4 | Recoverability | A broker outage loses no committed order event. | Downstream services must hear about every order, or orders are paid and never shipped. |

Two further goals shape the design without competing with these: card data never enters the platform, and operators can see every queue, workflow and backlog that holds an order.

<a id="sec-stakeholders"></a>

## Stakeholders

| Role | Concern | Where this document answers it |
| :--- | :--- | :--- |
| Customer | A fast acknowledgment and a clear outcome, never a double charge | [Runtime View](#sec-runtime_view), [Quality Requirements](#sec-quality_requirements) |
| Chief digital officer (sponsor) | Peak revenue and trust; the commerce suite's end date | [Introduction and Goals](#sec-introduction_and_goals), [Risks and Technical Debts](#sec-risks_and_technical_debt) |
| Head of engineering | A design the teams can build in two quarters and operate | [Solution Strategy](#sec-solution_strategy), [Building Block View](#sec-building_block_view) |
| Payments team | One owner for every provider call and a reconciliation they can operate | [Whitebox Overall System (Level 1)](#sec-building_blocks_level_1), [Scenario 2: Provider timeout](#sec-runtime_timeout) |
| Order service team | A workflow with durable state and an outbox they can monitor | [Level 2: Order service](#sec-building_blocks_level_2), [Consistency](#sec-concept_consistency) |
| Inventory and Notification teams | Events they can consume idempotently, in any order | [Idempotency](#sec-concept_idempotency) |
| Operations and SRE | Queues, workflows and backlogs they can see and drain | [Deployment View](#sec-deployment_view), [Observability](#sec-concept_observability) |
| Security engineering | Card data that never enters the platform's logs; protected provider credentials | [Security](#sec-concept_security) |
| Customer service | A status they can explain, including "payment pending" | [Order states](#sec-concept_order_states) |

<a id="sec-architecture_constraints"></a>

# Architecture Constraints

The constraints below were given, not chosen. Each one removes options from the solution space, and the rationale says which.

<a id="sec-constraints_technical"></a>

## Technical constraints

| Constraint | Background | Consequence for the design |
| :--- | :--- | :--- |
| One authoritative order database | The order is written in one place, together with its outbox row [1]. | The order database is the durability boundary; its availability bounds the platform's. |
| Event broker with at-least-once delivery | The broker may deliver a message twice, late or out of order. | Every consumer keeps an inbox; no consumer relies on order of arrival. |
| No distributed transactions | Two-phase commit is generally unavailable and unsuitable across an external provider [1]. | Consistency across services comes from a saga with compensations, not from rollback. |
| Card data stays with the provider | Card numbers are entered in the provider's hosted fields [2]. | The platform handles tokens and references only. The payment page that embeds the fields stays in PCI DSS scope and belongs to the storefront programme. |
| Strong customer authentication | European card payments started by the customer need it [4]. The customer has left when the authorization runs. | The hosted fields run 3-D Secure before PlaceOrder, and the `payment_token` carries the result. An authorization the bank still refuses for missing authentication is a decline. |

<a id="sec-constraints_organisational"></a>

## Organisational constraints

| Constraint | Background | Consequence for the design |
| :--- | :--- | :--- |
| External payment provider | The provider's contract governs idempotency, timeouts and status queries (PAYMENT-AUTH-v1). | The platform adapts to the provider's behaviour, including missing answers; it cannot change it. |
| Existing service teams | Inventory, Payments and Notification have owners and services today. | The design integrates them through events instead of absorbing them into the Order service. |
| Two quarters, three teams | The build budget in the brief [2]. | Managed cloud services are preferred to self-operated ones; the relay starts as a poller rather than change data capture (ADR-021). |
| Live before the suite's contract ends | Traffic must move outside a peak season. | The readiness review is a gate with a dated go/no-go decision. |

<a id="sec-constraints_conventions"></a>

## Conventions

- Amounts are integers in minor units; currencies are ISO 4217 codes [5].
- Every request and message carries `traceparent` and a non-sensitive correlation identifier [5].
- Event names are past-tense facts (`OrderAccepted`, `PaymentAuthorized`); commands are imperatives (`AuthorizePayment`).
- Interfaces are versioned; a breaking change needs a new major version and an agreed migration window [5].

<a id="sec-context_and_scope"></a>

# Context and Scope

The checkout platform is one system between the customer, the payment provider and the notification channel. Everything inside the boundary in [Figure 1](#fig-context) is in scope; the storefront, catalogue, fulfilment and the commerce suite are not.

<a id="sec-business_context"></a>

## Business Context

[Figure 1](#fig-context) shows the checkout platform as one system with its partners.

<a id="fig-context"></a>

![The customer places orders on the checkout platform, which authorizes payments with the external payment provider and sends notices through the notification channel.](draft_files/diagram-1.svg)

Figure 1. System Context diagram: Checkout platform

| Partner | Inputs to the system | Outputs from the system | Owner of the relationship |
| :--- | :--- | :--- | :--- |
| Customer | Orders with a client idempotency key | Acknowledgments and order status | Checkout team |
| Payment provider | Authorization outcomes and status answers | Authorization requests, status inquiries and voids | Payments team |
| Notification channel | Delivery receipts | Order notices | Customer communications |

Fulfilment subscribes to confirmed orders through the event broker. It is a consumer of the platform's events, not a partner in placing an order, so it is outside this document's scope.

<a id="sec-technical_context"></a>

## Technical Context

| Channel | Protocol | Carries | Authentication | Specified in |
| :--- | :--- | :--- | :--- | :--- |
| Public API | HTTPS with JSON | PlaceOrder and order status | Customer session token at the gateway | Checkout API contract |
| PAYMENT-AUTH-v1 | HTTPS with mutual TLS | Authorizations, status inquiries and voids | Client certificate, rotated every 90 days [2] | Interface specification |
| Notification API | HTTPS | Order notices | Service credential | Notification service contract |

The provider accepts calls only from known egress addresses, so every provider call leaves through one egress point ([Infrastructure Level 2](#sec-infrastructure_level_2)).

<a id="sec-solution_strategy"></a>

# Solution Strategy

The strategy follows from one observation: the slowest and least reliable dependency, the provider, must not sit between the customer and the acknowledgment. Everything else follows from taking it out of that path without losing correctness.

| Quality goal | Approach | Decision | Where |
| :--- | :--- | :--- | :--- |
| Durability | The order and its `OrderAccepted` event commit in one database transaction; the acknowledgment is sent only after that commit. | ADR-021 | [Consistency](#sec-concept_consistency) |
| Correctness | `payment_attempt_id` is the provider's idempotency key; every consumer keeps an inbox; an unknown outcome is resolved by a status query, never by a blind retry. | ADR-022 | [Idempotency](#sec-concept_idempotency) |
| Performance | Payment runs after the acknowledgment, in an orchestrated workflow, so the acknowledgment depends only on the API and the order database. | ADR-022 | [Scenario 1: Order and payment](#sec-runtime_order) |
| Recoverability | Committed outbox rows wait while the broker is down; a monitored relay publishes them when it returns. | ADR-021 | [Scenario 3: Broker outage](#sec-runtime_broker) |

Four further choices shape the platform:

- **A circuit breaker before the provider.** When 20% of authorizations time out within 30 seconds, Payments stops sending new ones and tries one every 10 seconds [2]. Waiting commands stay on the queue with no attempt sent, so they are late but never unknown.
- **Orchestration over choreography.** The order workflow is an orchestrator with durable state, because compensation logic is material: a declined payment releases stock, and a failure after authorization voids or refunds [1]. With choreography, that logic would be spread across services and hard to see.
- **Managed services.** The order database, broker and compute are managed services, because the build budget is three teams for two quarters, and none of the three runs infrastructure.
- **A pending state the product owns.** The customer can see "payment pending". This is a product decision, recorded in ADR-022 together with the condition that would reverse it.

<a id="sec-building_block_view"></a>

# Building Block View

Level 1 shows the containers and who owns each; level 2 opens the Order service, where the outbox and the workflow live.

<a id="sec-building_blocks_level_1"></a>

## Whitebox Overall System (Level 1)

[Figure 2](#fig-containers) shows the containers, who owns each and the asynchronous flow between them.

<a id="fig-containers"></a>

![The checkout API sends orders to the Order service, which stores them with an outbox in the order database; a relay publishes events to the broker, which feeds Inventory, Payments and Notification; Payments calls the external provider.](draft_files/diagram-2.svg)

Figure 2. Container diagram: Checkout platform

| Building block | Responsibility | Interfaces | Owner |
| :--- | :--- | :--- | :--- |
| Checkout API | Validates PlaceOrder and its client idempotency key; returns the acknowledgment | Public API in; PlaceOrder (gRPC) out | Checkout team |
| Order service | Writes the order as ACCEPTED with its outbox row; runs the order workflow; owns reconciliation scheduling | PlaceOrder in; SQL to the order database; events in and out | Checkout team |
| Order database | The authoritative store of orders, outbox rows, inbox entries and workflow state | SQL | Checkout team |
| Event broker | Delivers events and commands at least once, with a dead-letter queue per subscription | AMQP | Platform team |
| Inventory service | Reserves and releases stock; publishes `StockReserved` or `StockUnavailable` | Events in and out | Inventory team |
| Payments service | Records each attempt, calls the provider behind a circuit breaker, publishes the outcome; asks the provider for the status of an attempt when reconciliation requests it | Events in and out; PAYMENT-AUTH-v1 out | Payments team |
| Notification service | Sends order notices once per order state | Events in; Notification API out | Customer communications |

Every container that changes state on a message keeps an inbox in its own database, written in the same transaction as the state change. That rule, not the broker, is what makes duplicate delivery harmless.

<a id="sec-building_blocks_level_2"></a>

## Level 2: Order service

[Figure 3](#fig-components) opens the Order service, where acceptance and the workflow share one database but not one transaction.

<a id="fig-components"></a>

![The order endpoint writes orders and outbox rows through the order repository; the outbox relay reads the outbox and publishes; the workflow consumes outcomes through an inbox, writes its state and commands through the repository and drives the saga; reconciliation flags orders whose payment is unknown.](draft_files/diagram-3.svg)

Figure 3. Component diagram: Order service

| Component | Responsibility | Notes |
| :--- | :--- | :--- |
| Order endpoint | Accepts PlaceOrder; looks up the client idempotency key; returns the existing order for a repeated key | A repeated key with a different payload is rejected with a conflict. |
| Order repository | Writes the order, its lines and the `OrderAccepted` outbox row in one transaction; writes the workflow's state changes with the commands they cause | The only component that writes orders. |
| Outbox relay | Polls outbox rows not yet marked published, oldest first, publishes them, marks them | Selects by the mark, never by "identifier above the last one", which would skip a transaction that commits late. A crash after publish and before marking produces a duplicate, which inboxes suppress. |
| Order workflow | The saga orchestrator: reserves stock, authorizes payment, confirms, rejects or compensates | Its state is a row per order in the order database, so a restart resumes every workflow. |
| Inbox | Records processed message identifiers before the workflow acts on them | Same transaction as the workflow's state change. |
| Reconciliation | Every 5 minutes, finds orders whose attempt is UNKNOWN and has the workflow send Payments a `CheckPaymentStatus` command [2] | Never calls the provider and never starts a payment attempt. |

The endpoint and the workflow are separate on purpose. The endpoint's transaction is short and bounded (one order, one outbox row); the workflow's work is long and depends on other services. Keeping them apart is what lets acknowledgment latency stay independent of payment.

<a id="sec-runtime_view"></a>

# Runtime View

Four scenarios matter most: the order that is paid, the payment whose outcome is unknown, the broker that is down, and the payment that is declined.

<a id="sec-runtime_order"></a>

## Scenario 1: Order and payment

The reference sequence separates order acceptance from payment authorization, so every step has a named owner [3]. [Figure 4](#fig-sequence) follows an order whose payment is authorized. Asynchronous messages pass through the event broker, and the inventory reservation that comes between acknowledgment and payment is left out of the figure; if it fails, the order becomes REJECTED and no payment is attempted [3].

<a id="fig-sequence"></a>

![Checkout sends PlaceOrder; Order commits the order with its outbox row and returns the order id; after OrderAccepted and a stock reservation the workflow sends AuthorizePayment; Payments calls the provider and reports AUTHORIZED; the order is confirmed.](draft_files/diagram-4.svg)

Figure 4. Sequence diagram: Order and payment

1. The Checkout API validates the request and forwards PlaceOrder with the client's idempotency key.
2. The Order service commits the order as ACCEPTED and an `OrderAccepted` outbox row in one transaction, then returns the order identifier. This is the acknowledgment; its latency is the API plus one database transaction.
3. The relay publishes `OrderAccepted`. The workflow asks Inventory to reserve stock and waits for `StockReserved`.
4. The workflow sets the order to PAYMENT_PENDING, creates a `payment_attempt_id` and sends `AuthorizePayment`.
5. Payments records the attempt, calls the provider with `payment_attempt_id` as idempotency key, records the provider reference and publishes `PaymentAuthorized`.
6. The workflow confirms the order; Notification tells the customer.

<a id="sec-runtime_timeout"></a>

## Scenario 2: Provider timeout

A network timeout does not mean a decline [5]. The outcome is UNKNOWN, the order stays PAYMENT_PENDING, and reconciliation queries the provider before any new attempt [1].

<a id="fig-timeout"></a>

![Payments calls the provider and the call times out; Payments records UNKNOWN and the order stays PAYMENT_PENDING; later the Order service's reconciliation asks Payments to check, Payments asks the provider for the status of the same attempt and publishes the resolved outcome.](draft_files/diagram-5.svg)

Figure 5. Sequence diagram: Provider timeout and reconciliation

The provider call has a 3-second client timeout [2]. When it expires, Payments records the attempt as UNKNOWN and publishes that outcome; it does not retry the authorization, because a retry with a new key could charge twice and a retry with the same key only helps if the provider is answering. An attempt recorded for more than a minute without any outcome, because Payments stopped in the middle of the call, is treated as UNKNOWN too. Reconciliation runs every 5 minutes, and Payments asks for the status of each UNKNOWN attempt by its `payment_attempt_id` [2]. The answer resolves the order as in scenario 1 (authorized) or scenario 4 (declined).

"The provider does not know this attempt" is the dangerous answer, because the first request may still be on its way. Two rules make it safe. The answer counts only when the attempt is at least 10 minutes old [2]. The new attempt gets a new `payment_attempt_id` but uses the same single-use `payment_token`, so if the first request did arrive late, the provider accepts only one of the two. It refuses the second with the problem type `payment-token-used`. Payments does not treat that as a decline: the order stays PAYMENT_PENDING, and Payments asks again for the status of the first attempt and publishes its outcome.

The volumes of a bad peak fit the target. At 500 authorizations per second, the 30 seconds before the circuit breaker opens leave at most about 15,000 unknown attempts. Status inquiries are held to 80 per second, inside the provider's limit of 600 requests, and work through them in a little over three minutes. The target is that 99% of unknown payments are resolved within one hour of the timeout; an order unresolved after four hours goes to a manual review by the Payments team [2].

<a id="sec-runtime_broker"></a>

## Scenario 3: Broker outage

The broker is unreachable for some minutes during a peak. This is the failure path that durability and recoverability are ranked for.

1. PlaceOrder continues: the Order service commits the order and its outbox row and acknowledges the customer. The acknowledgment does not depend on the broker.
2. The relay cannot publish. Unpublished outbox rows accumulate; the age of the oldest row rises and its alert fires at 30 seconds [2].
3. Workflows that wait for events stay where they are; nothing is lost, because their state is in the order database.
4. If the backlog approaches the order database's storage or the agreed limit, the Checkout API sheds load with a retryable error instead of acknowledging orders it might not be able to process [1].
5. When the broker returns, the relay publishes the backlog, oldest rows first. Some events may be published twice if the relay crashed mid-batch; inboxes suppress them.
6. Operations watch the outbox age fall to its normal level before declaring the incident over.

<a id="sec-runtime_declined"></a>

## Scenario 4: Payment declined

1. The provider answers DECLINED; Payments publishes `PaymentDeclined`.
2. The workflow sends `ReleaseStock`; Inventory releases the reservation and publishes `StockReleased`.
3. The workflow sets the order to REJECTED; Notification tells the customer that payment failed and how to try again.

<a id="sec-runtime_failures"></a>

## Failure behaviour

| Failure | Behaviour | Detected by |
| :--- | :--- | :--- |
| Broker unavailable | Committed outbox rows accumulate; checkout keeps acknowledging durable orders until storage or backlog limits are reached, then sheds load [1]. | Outbox age alert |
| Relay crash after publish | Duplicate events are expected and suppressed by consumer inboxes [1]. | Duplicate-suppression counter |
| Provider timeout | The outcome is UNKNOWN; the order stays PAYMENT_PENDING; reconciliation queries status before any new attempt. | Reconciliation backlog |
| Provider degraded for minutes | The circuit breaker opens; `AuthorizePayment` commands wait on the queue, which drains within the provider's rate limit when the provider recovers. | Circuit-breaker alert |
| Provider timeout after a successful charge | Reconciliation finds the authorization and confirms the order; no second charge. | Reconciliation result log |
| Payment declined | The reservation is released and the order becomes REJECTED [1]. | Order state metrics |
| Stock unavailable | The order becomes REJECTED before any payment attempt [3]. | Order state metrics |
| Failure after authorization | The authorization is voided as a new business action, or refunded if funds were captured; neither is a distributed rollback [1]. | Compensation counter |
| Poison message | After the retry budget, the message goes to the dead-letter queue and an alert names the subscription. | Dead-letter alert |
| Order database failover | Writes pause during failover; the API returns a retryable error; no committed order is lost. | Database health alert |
| Region lost | The replica in the second region is promoted and the services are deployed there; the last minutes of orders may be missing and are traced as [Infrastructure Level 2](#sec-infrastructure_level_2) describes. | Synthetic orders from outside the region |

<a id="sec-deployment_view"></a>

# Deployment View

The handbook leaves cloud products open; this section shows one placement and the rules that would hold on any cloud.

<a id="sec-infrastructure_level_1"></a>

## Infrastructure Level 1

[Figure 6](#fig-deployment) places the design on Azure as one illustration [2]; another cloud would keep the same building blocks.

<a id="fig-deployment"></a>

![Customers reach an Azure region where an application gateway forwards to the checkout services on Azure Kubernetes Service; the services keep their state in one Azure Database for PostgreSQL server each and use Azure Service Bus; Payments leaves through a NAT gateway to the payment provider; a read replica of every database sits in a second region.](draft_files/diagram-6.svg)

Figure 6. Deployment on Azure (illustration)

| Building block | Runs on | Scaling and redundancy |
| :--- | :--- | :--- |
| Checkout API | Azure Kubernetes Service | Horizontal, on request rate; spread across availability zones |
| Order service, workflow and relay | Azure Kubernetes Service | Endpoint scales on request rate; one active relay per outbox partition |
| Inventory, Payments, Notification | Azure Kubernetes Service | Scale on queue length |
| Order, Inventory, Payments and Notification databases, one server each | Azure Database for PostgreSQL | Zone-redundant standby with synchronous replication; asynchronous read replica in a second EU region |
| Event broker | Azure Service Bus, premium tier | Zone-redundant; a second, empty namespace in the second region |
| Egress to the provider | NAT gateway | Fixed public addresses on the provider's allow-list |

<a id="sec-infrastructure_level_2"></a>

## Infrastructure Level 2

The provider allows calls only from known egress addresses, so every provider call leaves through the NAT gateway. The order database runs with a zone-redundant standby; the broker uses its premium tier for zone redundancy. Orders and payments are tier 0, with a recovery time objective of 15 minutes and a recovery point objective of 1 minute [2]; the zone-redundant database meets both for a zone failure, and because its replication is synchronous a zone failover loses no committed order.

The loss of the whole region is a different promise. The read replicas in North Europe are promoted, the services are deployed there from code, and the provider's allow-list already holds the second region's egress addresses. The objectives are 4 hours to recover and at most 5 minutes of data lost [2], so an order acknowledged in those last minutes can be missing. The team traces the gap from two sides. Payments compares the provider's authorizations with the promoted databases and voids each one that has no order. Customer service writes to everyone whose submission appears in the gateway's logs, which are kept in both regions, and not in the database. The databases and the broker do not stop at the same point, so the platform restarts in this order:

1. **Promote all four databases.** Each replica may miss a different last few minutes. The workflow and the relays stay off.
2. **Match payments before anything moves.** For every authorization the provider recorded since an hour before the loss, Payments restores a missing attempt and passes the outcome to its order. Without this step, an order that has forgotten its attempt would start a second one.
3. **Republish.** Messages that were waiting in the lost broker are gone, although their outbox rows are marked as published. Each service clears that mark on the rows of the last hour [2], and its relay sends them to the new broker. The inboxes make the repeats harmless: a consumer that has the effect ignores the message, and one that lost the effect applies it again. A repeated `AuthorizePayment` carries the same `payment_attempt_id`, so the provider returns the first result.
4. **Restart the workflow.** An order that still does not move, because its message was older than an hour, shows up in the stuck-workflow alert, and the workflow sends its last command again.

A synchronous copy in another region would close the gap and add its round trip to every acknowledgment; the head of engineering accepted the gap instead (risk R-7).

| Environment | Purpose | Differences from production |
| :--- | :--- | :--- |
| Development | Team builds and contract tests | Provider sandbox; single zone |
| Test | Integration and failure-injection tests | Provider sandbox; broker and relay faults injected |
| Performance | Load tests at peak rate | Production sizing; provider simulator with configurable latency and timeouts |
| Production | Live traffic | Real provider; zone-redundant |

The performance environment uses a provider simulator, because the real provider's sandbox cannot be driven at 500 authorizations per second and cannot be made to time out on demand.

<a id="sec-cross_cutting_concepts"></a>

# Cross-cutting Concepts

Seven concepts run through every building block. Each names the mechanism, not only the intent.

<a id="sec-concept_order_states"></a>

## Order states

| State | Meaning | Next states |
| :--- | :--- | :--- |
| ACCEPTED | Durable and acknowledged; stock not yet reserved | PAYMENT_PENDING, REJECTED |
| PAYMENT_PENDING | Stock reserved; payment requested or its outcome unknown; in manual review after four hours | CONFIRMED, REJECTED |
| CONFIRMED | Payment authorized; handed to fulfilment | CANCELLED |
| REJECTED | Stock unavailable or payment declined; nothing charged | (final) |
| CANCELLED | Could not proceed after authorization; voided or refunded | (final) |

Only the order workflow changes the state, and each change is one transaction together with its inbox entry and, where an event follows, its outbox row.

<a id="sec-concept_consistency"></a>

## Consistency

The platform has three consistency boundaries: Order, Inventory and Payments [1]. Inside each, a local transaction keeps state, inbox and outbox together. Across them, the order workflow is a saga: each step is a local transaction, and a failure is answered by a compensating action (release stock, void an authorization), not by a rollback. The order database is the only source of truth for an order's state; other services hold their own facts about it, keyed by order identifier.

<a id="sec-concept_idempotency"></a>

## Idempotency

Idempotency is applied at three points:

- **The public API.** The client idempotency key protects PlaceOrder. A repeated key with the same payload returns the original order; with a different payload it is rejected.
- **Every consumer.** Every consumer keeps an inbox, recorded in the same transaction as its local state change, and ignores a message it has already processed.
- **The provider.** Payments sends `payment_attempt_id` as the provider's idempotency key [5]. A repeated key with a conflicting payload is rejected or escalated per the provider contract.

<a id="sec-concept_errors"></a>

## Error handling and retries

Transient errors on internal calls are retried with exponential backoff and jitter. Messages are redelivered by the broker up to a retry budget, then moved to a dead-letter queue with an alert [2]. The provider authorization is the one call that is never retried blindly: its timeout leads to a status query, not a second call. Errors returned to customers distinguish "try again" (load shedding, failover) from "this order failed" (declined, out of stock).

<a id="sec-concept_security"></a>

## Security

Card numbers are entered in the provider's hosted fields and never reach the platform [2]; the platform handles the provider's token and reference only. Provider calls use mutual TLS with a client certificate held in a managed key store and rotated every 90 days without downtime [2]. Service-to-service calls inside the cluster are authenticated. Payment card data is never logged [5]. The threat model lists the threats per element and the controls that answer them.

<a id="sec-concept_observability"></a>

## Observability

Every request carries `traceparent` and a non-sensitive correlation identifier; payment card data is never logged [5]. Operations watch the signals the handbook's verification plan names [1]:

| Signal | Alert when | Owner |
| :--- | :--- | :--- |
| p99 acknowledgment latency | Above 2 seconds for 5 minutes at peak | Checkout team |
| Outbox age (oldest unpublished row) | Above 30 seconds [2] | Checkout team |
| Queue age per subscription | Rising for 10 minutes | Owning team |
| Stuck workflows | An order is ACCEPTED for over 5 minutes or PAYMENT_PENDING for over 4 hours [2] | Checkout team |
| Duplicate suppression rate | A sudden rise (a relay or broker fault) | Platform team |
| Reconciliation backlog | Pending orders older than one hour [2] | Payments team |
| Dead-letter queue depth | Any message | Owning team |
| Circuit breaker to the provider | Open | Payments team |

<a id="sec-interface"></a>

## Interface contracts

The contract with the provider is PAYMENT-AUTH-v1, specified in the case's interface specification. Backward-compatible changes must pass consumer contract tests; breaking changes need a new major version and an agreed migration window [5]. Event schemas between the platform's services follow the same rule and are tested in each consumer's build.

<a id="sec-architecture_decisions"></a>

# Architecture Decisions

The decisions below shaped the platform. Each record lists the options considered, the consequences accepted and the trigger that would reopen it.

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| ADR-0021 | [Publish order events using a transactional outbox](adr/0021-transactional-outbox/draft.md) | accepted | 2026-03-06 |
| ADR-0022 | [Authorize payment asynchronously after acknowledging the order](adr/0022-asynchronous-payment/draft.md) | accepted | 2026-03-06 |

- **ADR-021, transactional outbox.** Chosen because a direct dual write can lose an event when the process dies between the database commit and the publish; the outbox makes the order and its event one commit.
- **ADR-022, asynchronous payment.** Chosen because the provider's slowest calls would break the 2-second acknowledgment at peak, and because the product accepts a pending state; it is reversed if a channel needs an immediate final answer.

<a id="sec-quality_requirements"></a>

# Quality Requirements

The quality goals of section 1, refined into a quality tree and into scenarios that a test or a drill can check.

<a id="sec-quality_requirements_overview"></a>

## Quality Requirements Overview

The quality tree refines each goal into scenarios and names the decision each one tests.

| Quality | Scenarios | Decision tested |
| :--- | :--- | :--- |
| Durability | QS-1 broker outage; QS-2 order database failover | ADR-021; deployment view |
| Correctness | QS-3 provider timeout after a charge; QS-4 duplicated and reordered events | ADR-022; ADR-021 |
| Performance | QS-5 peak rate; QS-6 provider degradation | ADR-022 |
| Recoverability | QS-7 relay crash at any point | ADR-021 |
| Operability | QS-8 poison message | Error handling ([Error handling and retries](#sec-concept_errors)) |

<a id="sec-quality_scenarios"></a>

## Quality Scenarios

| ID | Source | Stimulus | Environment | Artifact | Response | Response measure |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| QS-1 | Infrastructure | The broker is unreachable | Peak load | Order service, relay | Orders are acknowledged; outbox rows wait and drain when the broker returns | Zero acknowledged orders lost; backlog drained after recovery |
| QS-2 | Infrastructure | The primary order database fails | Peak load | Order database | Writes pause, the standby takes over, the API returns retryable errors meanwhile | No committed order lost; RTO 15 min, RPO 1 min [2] |
| QS-3 | Provider | The provider charges but the answer is lost | Normal operation | Payments, reconciliation | The order stays PAYMENT_PENDING; reconciliation finds the authorization | One charge per `payment_attempt_id`, checked against the provider's records |
| QS-4 | Broker | An event is delivered twice and out of order | Normal operation | Every consumer | The inbox suppresses the duplicate; state does not move backwards | Zero duplicate effects in the duplicate-injection test |
| QS-5 | Customers | 500 order submissions per second | Peak load | Checkout API, Order service | Orders are acknowledged | p99 acknowledgment 2 seconds or less [1] |
| QS-6 | Provider | Provider p95 rises tenfold, to 10 seconds, for 40 minutes [2] | Peak load | Checkout API, Payments | Acknowledgment latency is unaffected; the circuit breaker opens and payments wait on the queue | p99 acknowledgment stays within 2 seconds; at most 15,000 unknown attempts |
| QS-7 | Infrastructure | The relay crashes before, during or after a publish | Normal operation | Outbox relay | The restarted relay republishes unmarked rows | Zero committed events lost; duplicates suppressed |
| QS-8 | Software | A consumer cannot process a message | Normal operation | Broker, consumers | After the retry budget the message goes to the dead-letter queue with an alert | Alert names the subscription within 5 minutes; other messages keep flowing |

Each scenario maps to a test in the verification plan: duplicate and reordered events, relay crash windows, provider timeout after a successful charge, delayed provider callbacks, inventory failure, poison messages, key rotation and regional failover [1]. PAYMENT-AUTH-v1 has no callbacks, so that test is run on its equivalent here: an authorization answer that reaches Payments after reconciliation has resolved the order. Invariants are validated against the provider's records, not only local counters.

<a id="sec-risks_and_technical_debt"></a>

# Risks and Technical Debts

| ID | Risk | Owner | Likelihood | Impact | Response | Trigger |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R-1 | The reconciliation backlog grows during a long provider incident | Payments team lead | Medium | High | Mitigate: backlog alert; a manual review path agreed with the provider | Pending orders older than one hour |
| R-2 | Outbox age exceeds its objective at high volume | Order service team lead | Medium | Medium | Mitigate: ADR-021's review trigger; reconsider change data capture | Outbox age above 30 seconds for a sustained period |
| R-3 | The product stops accepting a pending payment state | Chief digital officer | Low | High | Accept: ADR-022 names this as the condition that reverses the decision | A channel requires an immediate final answer |
| R-4 | Customers misread "payment pending" and order again | Customer service lead | Medium | Medium | Mitigate: agreed wording; the client idempotency key prevents a duplicate from a retry, not from a new order | Rise in contact-centre calls about pending orders |
| R-5 | The provider's status query is slower or less complete than its contract says | Payments team lead | Low | High | Mitigate: contract tests against the provider sandbox; escalation path in PAYMENT-AUTH-v1 | Status queries failing or timing out |
| R-6 | Load shedding during a broker outage rejects orders at peak | Head of engineering | Low | Medium | Accept: durability ranks above performance; size outbox headroom for the longest expected outage | Shedding triggered in production |
| R-7 | The region is lost, and the last minutes of acknowledged orders with it | Head of engineering | Low | High | Accept up to 5 minutes; mitigate with the comparison against the provider's records, the republished hour of events and a yearly failover drill | Replication lag above 1 minute |

| Technical debt | Why it was accepted | Plan |
| :--- | :--- | :--- |
| Polling relay instead of change data capture | Simpler to build and operate within the budget | Review after 90 days of production telemetry [6] |
| Provider simulator maintained by the Payments team | The real sandbox cannot be load-tested | Replace if the provider offers a performance sandbox |

<a id="sec-glossary"></a>

# Glossary

| Term | Meaning |
| :--- | :--- |
| 3-D Secure | The card schemes' protocol for authenticating the cardholder; run in the hosted fields before the order is placed |
| Acknowledgment | The response to PlaceOrder, sent after the order is durable |
| Circuit breaker | A switch that stops calls to a failing dependency and tries again at intervals |
| Compensation | A new business action that undoes an earlier step, such as releasing stock or voiding an authorization |
| Dead-letter queue | Where the broker moves a message that failed its retry budget |
| Idempotency key | A value that makes a repeated request have the effect of one request |
| Inbox | A record of processed message identifiers that suppresses duplicates |
| Outbox | A table written in the same transaction as the business change, from which events are published |
| Outbox relay | The process that publishes outbox rows to the broker and marks them published |
| `payment_attempt_id` | The identifier of one payment attempt; the provider's idempotency key |
| PAYMENT_PENDING | The order state while payment is requested or its outcome is not yet known |
| PAYMENT-AUTH-v1 | The interface between the Payments service and the payment provider |
| Reconciliation | The job that asks the provider for the outcome of attempts whose result is unknown |
| Saga | A sequence of local transactions coordinated by a workflow, with compensations instead of rollback |
| UNKNOWN | The outcome of a provider call that timed out; neither authorized nor declined |
| Void | Cancelling an authorization before funds are captured |

<a id="sec-annexes"></a>

# Annexes

Supplementary architecture material.

# Viewpoints and Correspondences (ISO/IEC/IEEE 42010)

Each view in this document follows a viewpoint that states which concerns from [Stakeholders](#sec-stakeholders) it answers:

| Viewpoint | Concerns framed | Stakeholders | Model kinds | View |
| :--- | :--- | :--- | :--- | :--- |
| Context | Who places orders, which external provider is called, what is in scope | Customer, payments team | C4 system context | [Context and Scope](#sec-context_and_scope) |
| Building blocks | Who owns each step of an order and each provider call | Payments team, operations | C4 containers and components | [Building Block View](#sec-building_block_view) |
| Runtime | Acknowledgment, payment outcome, timeout, broker outage and reconciliation | Customer, payments team, operations | Sequence diagrams and step lists | [Runtime View](#sec-runtime_view) |
| Deployment | Where the services run, how they reach the provider, what operations can see | Operations, security engineering | Deployment diagram | [Deployment View](#sec-deployment_view) |

Correspondence rules between the views:

- Every communication partner in the business context appears as an interface in level 1 of the building block view.
- Every container in the building block view runs on a node in the deployment view.
- The runtime scenarios only use building blocks from the building block view.
- Every stakeholder concern is answered by at least one view.
- Every ADR cited exists; DocForge checks this on validation.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.1: Reference design, resilient checkout with external payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 10.7.1: Reference sequence, order and payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch10-integration-architecture.qmd
4. European Union (2018). *Commission Delegated Regulation (EU) 2018/389: regulatory technical standards for strong customer authentication*. https://eur-lex.europa.eu/eli/reg_del/2018/389/oj
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.4: Interface control document, example clauses*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.5: Architecture decision record, example*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
