# Resilient checkout with external payment

This is the brief the client hands to the solutions architect. Requirements
marked *(handbook A.1)* come from the source case; figures marked *(assumed)*
are illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Harbourline Outfitters sells outdoor clothing and equipment online in six
European markets *(assumed)*. It started as a mail-order catalogue, moved to the
web fifteen years ago and today takes about 85% of its revenue online, with the
rest through twelve flagship stores that also hand out click-and-collect orders
*(assumed)*. Online revenue is about EUR 420 million a year, from roughly
6 million orders *(assumed)*.

The business is seasonal and promotional. Most days are quiet, but four planned
events a year (the spring launch, the summer sale, Black Friday week and the
winter sale) produce most of the margin. During those events traffic rises
within minutes of a campaign e-mail to a peak of 500 order submissions per
second *(handbook A.1)*, against an ordinary-day average of about 15 per second
*(assumed)*.

Engineering has about 70 people in nine product teams *(assumed)*. Commerce
runs today on a hosted commerce suite, with in-house services around it for
inventory, payments and customer messaging. The suite's contract ends in
eighteen months *(assumed)*, and the board has approved building the order and
payment core in-house instead of renewing.

## 2. Business context and drivers

- **Peak events are where trust is won or lost.** At the last Black Friday the
  payment provider degraded for 40 minutes *(assumed)*. Checkout requests
  waited for the provider, timed out at the edge, and customers retried. The
  contact centre logged about 1,900 double-charge complaints in the following
  week, and refunding them took three people two weeks *(assumed)*.
- **Lost orders are worse than slow ones.** In the same incident the event that
  tells the warehouse about a new order was lost for a few hundred orders when
  the publishing process restarted *(assumed)*. Customers were charged and
  nothing shipped; each case surfaced only when the customer called.
- **The commerce suite is ending.** The replacement must be live, and proven
  under peak load, early enough that traffic can move outside a peak season.
- **The payment provider stays.** Harbourline has just renewed its card
  acquiring contract. Changing provider is not an option for this programme;
  the design must live with the provider's real behaviour, including slow and
  missing answers.

## 3. Current state

| Area | Today |
| --- | --- |
| Storefront and checkout | Hosted commerce suite. Checkout calls the payment provider inside the customer's request and waits for the answer. |
| Orders | Stored in the suite. A job copies them to the warehouse system every minute. |
| Inventory | In-house Inventory service with its own database; the suite reserves stock through an API call. |
| Payments | In-house Payments service wraps the provider's API; no idempotency key is sent, so a retry is a new charge. |
| Messaging | In-house Notification service for e-mail and SMS, fed by the event broker. |
| Events | A managed broker with at-least-once delivery; the suite publishes after its database commit, as a separate step. |
| Operations | One on-call rotation for commerce; dashboards show request rates and errors, not order or payment states. |

Known pain points, from the operations log *(assumed)*:

- Checkout's p99 latency follows the provider's: about 1.2 seconds on an
  ordinary day, above 8 seconds when the provider degrades.
- A provider timeout leaves no record of whether the customer was charged; the
  team finds out from the provider's settlement file the next morning.
- Publishing an event after the database commit, as a second step, loses the
  event whenever the process dies between the two.
- Nobody can answer "which orders are stuck, and where?" without a database
  query.

## 4. The problem

The checkout ties the customer's wait, and the outcome of the order, to a
dependency Harbourline does not control. When the provider is slow, customers
wait; when it does not answer, the platform does not know whether it charged
them; when a customer or a gateway retries, the platform charges again.
Separately, an order can exist without anyone downstream hearing about it,
because the order and its event are not written together.

The cost is direct: refunds and complaint handling after every degraded peak,
orders paid but never shipped, and a contact centre that learns about failures
before engineering does. The board's question is simple: *can we promise a
customer that an acknowledged order will be fulfilled or refunded, and never
charged twice, on our busiest day?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| No lost orders | Acknowledged orders without a durable order record | Zero, even while the broker is down *(handbook A.1)* |
| No double charges | Provider charges per `payment_attempt_id` | At most one *(handbook A.1)* |
| Fast acknowledgment at peak | p99 time from submission to acknowledgment at 500 submissions per second | 2 seconds or less *(handbook A.1)* |
| No lost events | Committed order events never published after a broker outage | Zero *(handbook A.1)* |
| Unknown outcomes resolved | `PAYMENT_PENDING` orders resolved by reconciliation | 99% within 1 hour *(assumed)* |
| Operable | Queue age, stuck workflows and reconciliation backlog on one dashboard | Before go-live |

## 6. Scope

**In scope**

- Checkout API, Order service with its order workflow, and the integration of
  the existing Inventory, Payments and Notification services.
- The contract with the payment provider for card authorization
  (PAYMENT-AUTH-v1): idempotency, timeouts and status queries.
- The authoritative order database, the outbox and its relay, and the inbox of
  every consumer.
- Reconciliation of unknown payment outcomes.
- Deployment, observability and the readiness review for go-live.

**Out of scope**

- The storefront, catalogue, search and customer accounts (a separate
  programme).
- Moving traffic from the commerce suite to the new checkout (a separate
  cut-over plan).
- Capture, settlement and refunds, beyond voiding an authorization when an
  order cannot proceed *(handbook A.1)*.
- Changing the payment provider or adding payment methods other than cards.

**Phases**

1. Design and decisions: the deliverables of this brief, reviewed by the
   architecture review board.
2. Build and verification against the handbook's verification plan.
3. Readiness review, then go-live behind a feature flag before the next peak
   season.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief digital officer (sponsor) | Peak revenue, customer trust, the suite's end date | Approves scope, budget and go-live (A) |
| Head of engineering | Delivery, team load, operability | Approves the architecture (A) |
| Checkout architecture (solutions architect) | A design that meets the quality goals and can be operated | Writes the documents and decisions (R) |
| Payments team lead | One owner for every provider call; a reconciliation they can run | Consulted on ADR-022 and PAYMENT-AUTH-v1 (C); runs reconciliation (R) |
| Order service team lead | The order workflow and the outbox | Consulted on ADR-021 (C); builds the Order service (R) |
| Security engineering | No card data in the platform; provider credentials protected | Approves the threat model (A) |
| Operations and SRE | Queues, workflows and backlogs they can see and drain | Consulted on readiness (C); runs production (R) |
| Customer service | A clear status to tell customers, including "payment pending" | Consulted on the pending-state wording (C) |
| Payment provider (external) | A client that respects its contract and limits | Consulted on the interface specification (C) |

## 8. Requirements

**Key functional requirements**

1. A customer submits an order and receives an acknowledgment with an order
   identifier.
2. Stock is reserved for every accepted order before payment is attempted.
3. Payment is authorized by the external provider, and the customer is told the
   outcome.
4. An order whose payment is declined releases its reservation and is rejected
   *(handbook A.1)*.
5. An order whose payment outcome is unknown stays `PAYMENT_PENDING` until
   reconciliation resolves it *(handbook A.1)*.
6. If an order cannot proceed after authorization, the authorization is voided,
   or a refund is issued if funds were captured *(handbook A.1)*.

**Architecturally significant quality requirements, ranked**

| Rank | Quality | Requirement | Source |
| --- | --- | --- | --- |
| 1 | Durability | An acknowledged order is never lost, even if the broker is down | Handbook A.1 |
| 2 | Correctness | No duplicate charge for a given `payment_attempt_id` | Handbook A.1 |
| 3 | Performance | 500 order submissions per second at peak; p99 acknowledgment within 2 seconds | Handbook A.1 |
| 4 | Recoverability | A broker outage loses no committed order event | Handbook A.1 |
| 5 | Security | No card data in the platform; provider calls over mutual TLS | Client policy *(assumed)* |
| 6 | Operability | Queue age, stuck workflows, duplicate suppression and reconciliation backlog are monitored | Handbook A.1 verification plan |

## 9. Constraints

- **Technical:** one authoritative order database; an event broker with
  at-least-once delivery; no distributed transactions, since two-phase commit
  is generally unavailable and unsuitable across an external provider
  *(handbook A.1)*.
- **External:** the provider's contract governs idempotency keys, timeouts and
  status queries; its service levels are those of the acquiring contract (see
  the interface specification).
- **Regulatory:** card numbers are entered in the provider's hosted fields and
  never reach Harbourline's systems, which keeps the platform out of the
  card-data environment *(assumed)*. Personal data of EU customers stays in the
  EU.
- **Organisational:** existing teams own Inventory, Payments and Notification;
  the design integrates their services instead of replacing them.
- **Cloud:** the handbook leaves cloud products open. Harbourline's platform
  team runs on Azure, which the deployment view uses as an illustration.
- **Timeline and budget:** live and proven under peak load at least four months
  before the suite's contract ends; the build budget covers three teams for two
  quarters *(assumed)*.

## 10. Assumptions and open questions

Every assumption is listed with its status in `assumptions.yaml`. Three shape
the design most:

- The product accepts that a customer can see "payment pending" for a while
  after ordering. If a channel needs an immediate final answer, ADR-022 is
  reversed.
- The provider supports an idempotency key and a status query by that key
  (PAYMENT-AUTH-v1).
- Reconciliation is an operated process with an on-call owner.

Open questions for the review board:

1. How long may an order stay `PAYMENT_PENDING` before the customer is asked to
   pay again, and who decides?
2. What manual path is agreed with the provider when reconciliation cannot
   resolve a payment during a long incident?
3. At what outbox volume does the team move from a polling relay to change data
   capture (ADR-021's review trigger)?

## 11. What is asked of the architect

Harbourline asks for the following, reviewed by the architecture review board
before build starts:

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Software architecture document (arc42) | Engineering, review board | Approve the architecture for build |
| ADR-021: publish order events through a transactional outbox | Order and platform teams | How events leave the order database |
| ADR-022: authorize payment after acknowledging the order | Product, Payments team | Whether payment runs inside the customer's request |
| Threat model | Security engineering | Approve the security design |
| Interface specification PAYMENT-AUTH-v1 | Payments team, provider | Agree the contract with the provider |
| Production readiness review | Head of engineering, SRE | Go or no-go for production |
| Stakeholder deck | Sponsor and leadership | Endorse the approach and the pending-state trade-off |

Review gates: the SAD and both ADRs at the design review; the threat model and
the interface specification before provider integration starts; the readiness
review before go-live.

## How the documents answer the brief

1. **Acknowledge first, pay after.** The order is acknowledged as soon as it is
   durable; an orchestrated order workflow then reserves stock and authorizes
   payment (ADR-022). The customer's wait no longer depends on the provider.
2. **Commit the order and its event together.** The order and its
   `OrderAccepted` event are written in one database transaction through a
   transactional outbox, and a relay publishes the event when the broker is
   available (ADR-021).
3. **Make every charge idempotent.** `payment_attempt_id` is the provider's
   idempotency key, and every consumer keeps an inbox, so a retried message
   never repeats its effect (PAYMENT-AUTH-v1).
4. **Resolve unknown outcomes by reconciliation.** After a provider timeout the
   order stays `PAYMENT_PENDING`; a reconciliation job asks the provider what
   happened instead of charging again.

The trade-offs accepted: customers can see `PAYMENT_PENDING`, and
reconciliation becomes an operated process with its own backlog and on-call
owner.

| Concern | Choice in the illustration | Decided in |
| --- | --- | --- |
| Compute | Azure Kubernetes Service | SAD, section 7 |
| Order data | Azure Database for PostgreSQL, zone-redundant standby | SAD, section 7 |
| Events | Azure Service Bus (premium), fed by the transactional outbox | ADR-021, SAD section 7 |
| Ingress and egress | Application gateway in; NAT gateway out to the provider's allow-list | SAD, section 7 |
| Payment | External provider through PAYMENT-AUTH-v1, mutual TLS | Interface specification |

## Provenance

Derived from Appendix A.1, A.4 and A.5 of the *Solutions Architecture Handbook*
by Franz César Castro Cuba, release v6.0.3, under CC BY-SA 4.0. Harbourline
Outfitters, its people and every figure marked *(assumed)* are fictitious.

## Documents

- [Checkout that never loses an order or charges twice](deck/draft.md)
- [PAYMENT-AUTH-v1: Payments Service to External Payment Provider](interface-spec/draft.md)
- [Production Readiness Review: Checkout Platform 1.0](readiness/draft.md)
- [Publish order events using a transactional outbox](sad/adr/0021-transactional-outbox/draft.md)
- [Authorize payment asynchronously after acknowledging the order](sad/adr/0022-asynchronous-payment/draft.md)
- [Checkout Platform Architecture Document](sad/draft.md)
- [Threat Model: Checkout Platform](threat-model/draft.md)

Source: [Solutions Architecture Handbook (release v6.0.3)](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd), section A.1.
