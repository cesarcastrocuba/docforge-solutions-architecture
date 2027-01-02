# Threat Model: Checkout Platform

*STRIDE analysis of order acceptance and payment*

2026-09-25
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the checkout platform described in the case's architecture document, from the customer's request to the external payment provider. It applies STRIDE to each element of the data-flow diagram: every process, store and external party, for every category that applies to that kind of element. Likelihood and impact are illustrative ratings for the example [1].

It is written for security engineering, who approve it, and for the checkout and payments teams, who own the mitigations. The model is an input to the readiness review: an open mitigation with a medium or high residual rating blocks go-live unless its owner accepts it in writing.

<a id="sec-method"></a>

## Method

1. Draw the data flow of the design in the SAD, with its trust boundaries ([Figure 1](#fig-dfd)).
2. For each element, ask the STRIDE questions that apply to its kind: processes face all six; stores face tampering, repudiation, information disclosure and denial of service; external parties face spoofing and repudiation.
3. Rate each threat's likelihood and impact on three levels; the risk level is their product.
4. Map each threat to a mitigation and, where it exists, a control of the security baseline [2].
5. Record the residual rating after the mitigation, its status and its owner.

<a id="sec-assets"></a>

## Assets

| Asset | Classification | Why it matters |
| :--- | :--- | :--- |
| Orders, with the outbox rows written beside them | Confidential (personal data) | What the customer bought, the amount and the delivery address |
| Payment attempts | Confidential | Each `payment_attempt_id`, its outcome and the provider reference; the proof of what was charged |
| Events on the broker | Internal | Drive reservation, payment and notification; a forged or replayed one has a business effect |
| Logs and traces | Internal | The operational record; must never hold card data |
| Provider credentials | Secret | The client certificate and scopes for PAYMENT-AUTH-v1; whoever holds them can authorize payments |

Card numbers are not an asset of the platform: they are entered in the provider's hosted fields and never reach it [1]. That is the most important control in this model. The page that embeds the hosted fields can still be attacked, by a script that shows a false form; it stays in PCI DSS scope and in the storefront programme's own threat model.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the processes, stores and external parties. The dashed frame is the checkout platform's trust boundary: the customer and the payment provider are outside it.

<a id="fig-dfd"></a>

![Inside the checkout platform's trust boundary, the customer's order request reaches the checkout API, which writes traces to the logs and passes PlaceOrder to the order workflow; the workflow writes the order and outbox row to the order store and OrderAccepted to the event broker; payments takes the payment command from the broker, asks the external payment provider to authorize and receives the outcome.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Checkout data flow

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

- **Customer to platform**: the customer's client is untrusted. Every PlaceOrder is authenticated and validated at the checkout API, and the server recomputes the amount.
- **Platform to payment provider**: requests leave the boundary over mutual TLS with scoped service authorization; responses re-enter it and are never trusted for an unknown outcome without a status inquiry.
- **Processes to logs**: every process may append to logs and traces; none may write card data there, and none may change what was written.
- **Inside the platform**: services authenticate each other, and the broker grants send and listen rights per subscription, so a compromised service cannot speak for another.

<a id="sec-threats"></a>

# Threats

Each threat is rated with three levels of likelihood and impact; the risk level is their product: 1 to 2 is low, 3 to 4 is medium and 6 to 9 is high.

<a id="tbl-threats"></a>**Table 2.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-02 | 1. Checkout API | T | A tampered PlaceOrder changes the amount to pay | Medium | High | High | Recompute prices and totals on the server; amounts are integers in minor units (F.7 ASVS) | Mitigated | Low |
| T-04 | D3 Logs and traces | I | Card data leaks into logs or traces | Medium | High | High | Never log card data; hosted fields keep card numbers out of the platform; log scrubbing tested in the pipeline (F.6) | Mitigated | Low |
| T-07 | D2 Event broker | T | A replayed or duplicated event triggers a second business effect | Medium | High | High | Consumer inboxes recorded in the same transaction as the state change | Mitigated | Low |
| T-24 | 3. Payments | D | Provider rate limits or outage stall payments at peak | Medium | High | High | Payment runs after acknowledgment; circuit breaker; 429 honoured with Retry-After; reconciliation resolves unknown outcomes; backlog alert | Mitigated | Medium |
| T-01 | Payment provider | S | A forged provider response marks an unpaid order as authorized | Low | High | Medium | Mutual TLS on PAYMENT-AUTH-v1 and status checks against the provider before confirming (F.4 programmatic access) | Mitigated | Low |
| T-05 | 1. Checkout API | D | An order flood at peak exhausts the outbox and backlog limits | Medium | Medium | Medium | Per-client rate limits at the gateway and load shedding once storage or backlog limits are reached | Mitigated | Medium |
| T-06 | 3. Payments | E | A stolen client credential is used beyond authorization and status inquiry | Low | High | Medium | Scoped service authorization; key held in a managed key store; rotation every 90 days without downtime (F.4) | Mitigated | Low |
| T-08 | 3. Payments | T | A repeated payment_attempt_id with a different payload | Low | High | Medium | The provider rejects or escalates a conflicting payload for a known key; the consumer never retries it | Mitigated | Low |
| T-09 | D1 Orders and outbox | I | Order and customer data are read from a database backup | Low | High | Medium | Encrypted backups with customer-managed keys and restricted restore rights (F.6) | Open | Medium |
| T-10 | Customer | S | An attacker places orders with a stolen customer session | Medium | Medium | Medium | Session tokens validated at the gateway; MFA on account changes; payment still needs the card holder's authorization | Mitigated | Low |
| T-12 | 1. Checkout API | S | A caller bypasses the gateway and calls the API directly | Low | High | Medium | The API accepts traffic only from the gateway; network policy in the cluster; service identity checked | Mitigated | Low |
| T-14 | 1. Checkout API | E | Input exploits a vulnerability to run code in the API | Low | High | Medium | Dependency scanning and SBOM; static analysis; patching by criticality; non-root containers (F.5, F.7) | Mitigated | Low |
| T-15 | 2. Order workflow | S | A service other than the API sends PlaceOrder | Low | High | Medium | Authenticated service-to-service calls; the Order endpoint accepts only the API's identity | Mitigated | Low |
| T-16 | 2. Order workflow | T | A workflow message moves an order to a state it may not reach | Low | High | Medium | The workflow checks each transition against the order state machine; out-of-order events are ignored | Mitigated | Low |
| T-17 | 2. Order workflow | D | Stuck workflows hold stock and leave customers without an outcome | Medium | Medium | Medium | Stuck-workflow alert per state; reconciliation for unknown payments; manual resolution runbook | Mitigated | Low |
| T-18 | D1 Orders and outbox | T | A direct database change alters an order or its outbox row | Low | High | Medium | Only the Order service has write credentials; administrative access through approved, logged sessions (F.4, F.5) | Mitigated | Low |
| T-19 | D1 Orders and outbox | D | Database failure or exhaustion stops acknowledgments | Low | High | Medium | Zone-redundant standby; storage alerts; load shedding before exhaustion | Mitigated | Medium |
| T-21 | D2 Event broker | D | Poison messages block a subscription | Medium | Medium | Medium | Retry budget then dead-letter queue with alert; other messages keep flowing | Mitigated | Low |
| T-26 | 3. Payments | S | A forged AuthorizePayment command reaches Payments | Low | High | Medium | Only the order workflow's identity may send payment commands on the broker; Payments checks the order exists and is PAYMENT_PENDING | Mitigated | Low |
| T-27 | 2. Order workflow | E | A compromised consumer publishes commands as if it were the workflow | Low | High | Medium | Per-subscription send and listen rights; commands accepted only from the workflow's identity | Mitigated | Low |
| T-03 | 2. Order workflow | R | A customer denies placing an order | Low | Medium | Low | Keep the client idempotency key and acknowledgment with the order record | Accepted | Low |
| T-11 | Customer | R | A customer disputes a charge they authorized | Medium | Low | Low | Provider reference and authorization outcome stored with the order; disputes handled through the acquiring process | Accepted | Low |
| T-13 | 1. Checkout API | I | Error responses reveal internal details or other customers' orders | Low | Medium | Low | Problem details without stack traces; order status returned only to the order's owner (F.7 DAST) | Mitigated | Low |
| T-20 | D2 Event broker | I | Order events are read by a subscriber that should not see them | Low | Medium | Low | Per-subscription access rules; events carry order references, not personal data beyond what consumers need | Mitigated | Low |
| T-22 | D3 Logs and traces | T | An attacker alters logs to hide activity | Low | Medium | Low | Logs shipped to an append-only store; access to the store is logged (F.6) | Mitigated | Low |
| T-23 | 3. Payments | I | Provider references and decline codes leak to customers or logs | Low | Medium | Low | Decline codes mapped to customer wording; provider references kept out of customer-facing responses | Mitigated | Low |
| T-25 | Payment provider | R | The provider denies receiving a void or an authorization | Low | Medium | Low | Provider references, request identifiers and timestamps stored per call; status inquiry confirms the recorded outcome | Mitigated | Low |
| T-28 | D3 Logs and traces | D | Log volume at peak drops security events | Medium | Low | Low | Sampling applies to traces, not to security events; ingestion capacity sized for peak and alerted | Mitigated | Low |

<a id="sec-coverage"></a>

## Coverage per element

Every element of [Figure 1](#fig-dfd) was examined for every STRIDE category that applies to its kind. A dash means the category does not apply to that kind of element.

| Element | S | T | R | I | D | E |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Customer (external) | T-10 | – | T-11 | – | – | – |
| 1. Checkout API | T-12 | T-02 | T-03 (order record) | T-13 | T-05 | T-14 |
| 2. Order workflow | T-15 | T-16 | T-03 | Covered by D1 (T-09) | T-17 | T-27 |
| 3. Payments | T-26 | T-08 | T-25 (provider records) | T-23 | T-24 | T-06 |
| D1 Orders and outbox | – | T-18 | Administrative sessions logged (T-18) | T-09 | T-19 | – |
| D2 Event broker | – | T-07 | Message identifiers in inboxes (T-07) | T-20 | T-21 | – |
| D3 Logs and traces | – | T-22 | Access to the store is logged (T-22) | T-04 | T-28 | – |
| Payment provider (external) | T-01 | – | T-25 | – | – | – |

The data flows between elements carry the threats of the elements at their ends; all of them use TLS inside and outside the boundary, and the flow to the provider uses mutual TLS.

<a id="sec-mitigations"></a>

# Mitigations

Mitigations are grouped by the area of the security baseline they implement [2], so the review can check them against the organisation's requirements.

| Control area | Mitigation | Threats | Owner |
| :--- | :--- | :--- | :--- |
| Access control and identity (F.4) | Mutual TLS and scoped authorization to the provider; key in a managed key store, rotated every 90 days [1]; service identities inside the cluster; per-subscription broker rights | T-01, T-06, T-12, T-15, T-26, T-27 | Platform team |
| Data protection (F.6) | Hosted fields keep card data out; TLS 1.2 or later everywhere; encrypted backups with managed keys; append-only log store | T-04, T-09, T-22 | Security engineering |
| Application security (F.7) | Server-side price recomputation; state-machine checks; problem details without internals; static analysis, dependency scanning and authenticated dynamic scans in the pipeline | T-02, T-13, T-14, T-16, T-23 | Checkout team |
| System security (F.5) | Hardened container images; patching by criticality; logged administrative sessions; continuous security monitoring | T-14, T-18, T-28 | Platform team |
| Resilience | Rate limits and load shedding; zone-redundant database; dead-letter queues; circuit breaker before the provider; reconciliation of unknown payments | T-05, T-17, T-19, T-21, T-24 | Checkout and Payments teams |
| Idempotency | Client idempotency key; consumer inboxes; `payment_attempt_id` as the provider's idempotency key | T-07, T-08 | Payments team |

<a id="sec-residual_risk"></a>

# Residual Risk

The matrix places each threat by its likelihood and impact before mitigation; the Residual column of the threat table in [Threats](#sec-threats) gives what remains. While a mitigation is open, the residual rating does not count on it.

<a id="tbl-risk-matrix"></a>**Table 5.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | — | — |
| Medium | T-11, T-28 | T-05, T-10, T-17, T-21 | T-02, T-04, T-07, T-24 |
| Low | — | T-03, T-13, T-20, T-22, T-23, T-25 | T-01, T-06, T-08, T-09, T-12, T-14, T-15, T-16, T-18, T-19, T-26, T-27 |

Four residual risks remain medium:

| Threat | Why it stays medium | Owner | Decision |
| :--- | :--- | :--- | :--- |
| T-05 order flood at peak | Load shedding bounds it but turns some customers away | Head of engineering | Accepted; durability ranks above availability of acknowledgment |
| T-09 backups readable | Backups are encrypted with the cloud platform's keys, so anyone with restore rights can read them; the customer-managed key that would separate the two is not in place | Security engineering | Open; a launch condition (SE-04), because the managed database takes such a key only when a server is created |
| T-19 database exhaustion | A zone-redundant standby does not help if storage fills | Checkout team | Accepted with storage alerts and load shedding |
| T-24 provider stall at peak | The platform cannot make the provider answer | Payments team lead | Accepted; the circuit breaker limits unknown outcomes, customers see "payment pending" and reconciliation resolves |

<a id="sec-assumptions"></a>

# Assumptions and Out of Scope

- The payment provider authenticates the platform with mutual TLS and honours the idempotency key.
- The provider's hosted fields authenticate the cardholder with 3-D Secure before the order is placed.
- The Order service is the only writer to the order store.
- Card data never reaches the platform; the provider's hosted fields collect it [1].
- The storefront, customer accounts and their login are out of scope; this model starts at the gateway and trusts its session validation.
- The provider's own security and the acquiring process (capture, refunds, disputes) are out of scope; they are governed by the acquiring contract.
- Insider threats from administrators are mitigated by logged sessions but not modelled in detail.

<a id="sec-validation"></a>

# Validation

Security engineering reviewed the diagram and the threat list with the checkout and payments teams in March, and in September checked the evidence behind each status: a test, a configuration or a scan report for every threat marked mitigated. The readiness review checks that every mitigation marked mitigated has evidence and that open ones have a date. The model is reviewed again when PAYMENT-AUTH-v1 changes major version, a new element joins the diagram, or a security incident touches the checkout.

# References

1. DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix F: Security requirements baseline*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-f-security-requirements-baseline.qmd
