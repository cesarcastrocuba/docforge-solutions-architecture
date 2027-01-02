# Resilient checkout with external payment

This is the brief the client hands to the solutions architect in January 2026. Requirements
marked *(handbook A.1)* come from the source case; figures marked *(assumed)*
are illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Harbourline Outfitters sells outdoor clothing and equipment online in six
European markets *(assumed)*. It started as a mail-order catalogue, moved to the
web fifteen years ago and today takes about 85% of its revenue online, with the
rest through twelve flagship stores that also hand out click-and-collect orders
*(assumed)*. Online revenue is about EUR 2.1 billion a year, from roughly
30 million orders *(assumed)*.

The business is seasonal and promotional. Most days are quiet, but four planned
events a year (the spring launch, the summer sale, Black Friday week and the
winter sale) produce most of the margin. During those events traffic rises
within minutes of a campaign e-mail to a peak of 500 order submissions per second *(handbook A.1)*, which lasts about ten minutes. The yearly average is
about one per second *(assumed)*: the platform is sized for minutes, not for days.

Engineering has about 70 people in nine product teams *(assumed)*. Commerce
runs today on a hosted commerce suite, with in-house services around it for
inventory, payments and customer messaging. The suite's contract ends in
July 2027, eighteen months from now *(assumed)*, and the board has approved building the order and
payment core in-house instead of renewing.

## 2. Business context and drivers

- **Peak events are where trust is won or lost.** On Black Friday 2025 the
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
3. Readiness review in October 2026, then go-live behind a feature flag before
   Black Friday week.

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
  never reach Harbourline's systems, which keeps card data out of the
  platform; the payment page itself stays in scope for PCI DSS *(assumed)*. European
  card payments need strong customer authentication, which must happen while the
  customer is present. Personal data of EU customers stays in the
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
   happened instead of charging again. While the provider is failing, new
   authorizations wait in the queue, so the number of unknown outcomes stays small.
5. **Authenticate the cardholder before the order.** The provider's hosted fields
   run 3-D Secure in the browser, and the token carries the result, so the
   authorization can run when the customer has left.

The trade-offs accepted: customers can see `PAYMENT_PENDING`; reconciliation
becomes an operated process with its own backlog and on-call owner; and the loss
of a whole cloud region can lose the last minutes of acknowledged orders, because
the copies in the second region are asynchronous.

The documents also close two of the brief's open questions: an order unresolved
after four hours goes to a manual review run by the Payments team, and an outbox
age that stays above its objective reopens ADR-021.

| Document or event | Date |
| --- | --- |
| Software architecture document, ADR-021 and ADR-022 approved | 6 March 2026 |
| Interface specification approved, threat model reviewed | 13 March 2026 |
| Build, two quarters | April to September 2026 |
| Threat model updated with the build's evidence | 25 September 2026 |
| Readiness review; leadership deck | 1 and 6 October 2026 |
| Evidence check for the launch conditions | 16 October 2026 |
| Launch, then 100% of customers | 19 October and 2 November 2026 |

## What happened next

The five launch conditions closed by 16 October 2026. The platform took its first
staff orders on 19 October and every customer's from 2 November.

On Black Friday, 27 November, the peak reached 430 submissions per second, with a p99
acknowledgment of 0.9 seconds. The provider slowed down for eleven minutes. The
circuit breaker held back new authorizations after 2,150 calls had timed out, and
reconciliation resolved 2,139 of them within the hour; the other eleven went to
manual review. The provider's records show no attempt charged twice *(all assumed)*.

The surprise was elsewhere. Some customers read "payment pending" as a failure, and
64 of them ordered again *(assumed)*, which is risk R-4 of the architecture document.
Those were real second orders, and no idempotency key can catch them. Customer
service changed the wording the same evening: it now says that the order is safe and
that the customer has nothing to do.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 1: context | The platform, its customers and the payment provider | Architecture document, section 3 |
| C4 level 2: containers | Services, stores and the broker | Architecture document, section 5; stakeholder deck |
| C4 level 3: components | Inside the order service | Architecture document, section 5 |
| Runtime | An order with its payment; a provider timeout and its reconciliation | Architecture document, section 6 |
| Runtime | An authorization with an unknown outcome | Interface specification |
| Data flow | What crosses each trust boundary | Threat model |
| Deployment | Placement on Azure (illustration) | Architecture document, section 7 |

## Tech stack of the design

| Concern | Choice in the illustration | Decided in |
| --- | --- | --- |
| Compute | Azure Kubernetes Service | SAD, section 7 |
| Order data | Azure Database for PostgreSQL, one server per service, each with a zone-redundant standby and a read replica in a second region | SAD, section 7 |
| Events | Azure Service Bus (premium), fed by the transactional outbox | ADR-021, SAD section 7 |
| Ingress and egress | Application gateway in; NAT gateway out to the provider's allow-list | SAD, section 7 |
| Payment | External provider through PAYMENT-AUTH-v1, mutual TLS | Interface specification |

## Provenance

Derived from Appendix A.1, A.4 and A.5 of the *Solutions Architecture Handbook*
by Franz César Castro Cuba, release v6.14.0, under CC BY-SA 4.0. Harbourline
Outfitters, its people and every figure marked *(assumed)* are fictitious. Harbourline
is the same example company as in the software architecture cases, with the same
30 million orders a year. It is separate from the omnichannel retailer of the
enterprise architecture, security, data and cloud books.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [The Order service, from prototype to reference design](https://cesarcastrocuba.github.io/docforge-software-architecture/site/order-service/index.html)
- *Software architecture cases*: [The annual sale](https://cesarcastrocuba.github.io/docforge-software-architecture/site/annual-sale/index.html)

## Documents

- [Checkout that never loses an order or charges twice](deck/draft.md)
- [PAYMENT-AUTH-v1: Payments Service to External Payment Provider](interface-spec/draft.md)
- [Production Readiness Review: Checkout Platform 1.0](readiness/draft.md)
- [Publish order events using a transactional outbox](sad/adr/0021-transactional-outbox/draft.md)
- [Authorize payment asynchronously after acknowledging the order](sad/adr/0022-asynchronous-payment/draft.md)
- [Checkout Platform Architecture Document](sad/draft.md)
- [Threat Model: Checkout Platform](threat-model/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/appendices/appendix-a-worked-architecture-cases.html), section A.1.
