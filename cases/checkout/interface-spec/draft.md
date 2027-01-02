# PAYMENT-AUTH-v1: Payments Service to External Payment Provider

*Interface control document for card payment authorization*

2026-03-13
<a id="sec-overview"></a>

# Overview and Parties

PAYMENT-AUTH-v1 is the interface between the Payments service of the checkout platform and the external payment provider [1]. It covers authorization, status inquiry and void, all started by the platform: version 1 has no callbacks from the provider. Capture, refunds and settlement files stay outside this interface; they are governed by the acquiring contract.

This document is the interface control document both parties sign. It is written for the Payments team, who build the consumer, and the provider's integration team, who confirm that their API behaves as stated. Where the provider's own documentation and this document differ, the OpenAPI contract decides, and the difference is raised as a change request.

- **Provider:** the external payment provider; operational owner is the provider's merchant support desk.
- **Consumer:** the Payments service, the only component of the checkout platform allowed to call the provider; operational owner is the Payments team lead.
- **Contract:** the OpenAPI specification at `contracts/payment-auth.yaml` is the authoritative schema.
- **Version:** 1.1.0, following Semantic Versioning 2.0.0.

This document follows ISO/IEC/IEEE 29148, [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0), [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope"></a>

## Scope and purpose

The interface lets the checkout take card payments without ever handling card data. The customer enters the card in the provider's hosted fields and authenticates there with 3-D Secure, as the rules on strong customer authentication require [2]; the storefront receives a `payment_token` that carries the result, and the Payments service authorizes against that token after the customer has left. The platform stores the token reference and the provider's authorization reference, never the card number [3].

The interface must make three behaviours safe at 500 authorizations per second [3]: repeating a request, losing an answer, and undoing an authorization after the order cannot proceed.

<a id="sec-interaction"></a>

# Interaction Diagram

[Figure 1](#fig-auth) shows an authorization whose answer is lost, followed by the status inquiry that resolves it. A network timeout does not imply decline.

<a id="fig-auth"></a>

![Payments sends an authorization with its payment_attempt_id; the call times out; Payments later asks the provider for the status of the same attempt and receives AUTHORIZED.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: Authorization with an unknown outcome

<a id="sec-operations"></a>

# Operations or Messages

The table is generated from the OpenAPI contract named in the front matter.

<a id="tbl-operations"></a>**Table 1.** Interface operations

| Method | Path | Summary | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| POST | /authorizations | Authorize one payment attempt | 200, 201 | 409, 422, 429, 503 |
| GET | /authorizations/{payment_attempt_id} | Status inquiry for one payment attempt | 200 | 404, 429, 503 |
| POST | /authorizations/{payment_attempt_id}/void | Void an authorization as a new business action | 202 | 404, 409, 429, 503 |

<a id="sec-op-authorize"></a>

## Authorize a payment attempt

`POST /authorizations` asks the provider to authorize one payment attempt. The `Idempotency-Key` header carries the `payment_attempt_id`; the same value is in the body.

```json
{
  "payment_attempt_id": "pa_01JH8Z6Q4M2V7",
  "order_id": "ord_01JH8Z5X9K3T1",
  "amount": 12950,
  "currency": "EUR",
  "payment_token": "tok_hf_9f2c41"
}
```

A `201` returns the outcome, `AUTHORIZED` or `DECLINED`, with the provider's reference:

```json
{ "payment_attempt_id": "pa_01JH8Z6Q4M2V7", "status": "AUTHORIZED", "provider_reference": "auth_7731904" }
```

A repeat of the same request with the same key returns `200` and the original result; it never authorizes twice.

<a id="sec-op-status"></a>

## Query the status of an attempt

`GET /authorizations/{payment_attempt_id}` returns the recorded outcome of an attempt. Reconciliation uses it for every attempt whose authorization timed out.

- `AUTHORIZED`, `DECLINED` and `VOIDED` are final answers.
- `PROCESSING` means the provider has the attempt and no outcome yet; the consumer asks again at the next run.
- `404` means the provider has not received the attempt. Because the request may still be on its way, the consumer accepts this answer only when the attempt is at least 10 minutes old [3]. It may then start a new attempt with a new `payment_attempt_id` and the same `payment_token`. The token is single-use, so the provider cannot authorize both. If the first request did arrive after all, the provider refuses the second with the problem type `payment-token-used`. That refusal is not a decline: the consumer closes the second attempt, queries the first again and takes its outcome ([Errors](#sec-errors)).

<a id="sec-op-void"></a>

## Void an authorization

`POST /authorizations/{payment_attempt_id}/void` cancels an authorization when the order cannot proceed. It is a new business action, not a rollback [4]. It carries its own idempotency key, derived from the attempt, so a repeated void has one effect. A `409` means the funds were captured; the consumer then requests a refund through the acquiring process, outside this interface.

<a id="sec-data_model"></a>

# Data Model

<a id="tbl-auth-fields"></a>**Table 2.** Authorization request fields

| Field | Type | Required | Rule |
| :--- | :--- | :--- | :--- |
| `payment_attempt_id` | string, up to 64 characters | yes | One per attempt; sent as the idempotency key |
| `order_id` | string, up to 64 characters | yes | The order the attempt pays for; also the correlation identifier |
| `amount` | integer | yes | Minor units, greater than zero |
| `currency` | string | yes | ISO 4217 three-letter code [1] |
| `payment_token` | string | yes | Single-use token from the provider's hosted fields, with the 3-D Secure result; never card data |

<a id="tbl-result-fields"></a>**Table 3.** Authorization result fields

| Field | Type | Rule |
| :--- | :--- | :--- |
| `status` | string | `PROCESSING`, `AUTHORIZED`, `DECLINED` or `VOIDED` |
| `provider_reference` | string | The provider's identifier of the authorization; stored by Payments |
| `decline_code` | string | Present when declined; mapped to customer wording by the platform, never shown verbatim |

<a id="sec-idempotency"></a>

# Idempotency

`payment_attempt_id` is sent as the provider idempotency key [1]. The rules both parties follow:

- The Payments service creates one `payment_attempt_id` per attempt and records it, in the same transaction as the attempt, before calling the provider.
- The provider keeps the key and its result for at least 7 days [3]; a repeat within that time returns the original result.
- A repeated key with a conflicting payload is rejected or escalated per the provider contract [1].
- This interface rejects such a repeat with `409` and the type `idempotency-key-conflict`, and the consumer does not retry it.
- A new attempt for the same order is allowed only after a conclusive `404` on status, and gets a new key. A decline closes the order: the customer places a new one with a new token. One attempt has at most one charge.

<a id="sec-errors"></a>

# Errors

Errors are returned as RFC 9457 problem details (`application/problem+json`), with a `type` URI the consumer can act on. Two errors of the authorize operation share the status `409`, so the consumer reads the type, never the status alone.

<a id="tbl-errors"></a>**Table 4.** Errors and consumer actions

| Status | Operation | Meaning | Consumer action |
| :--- | :--- | :--- | :--- |
| 409, `idempotency-key-conflict` | Authorize | The key is known with a different payload | Do not retry; raise an incident; escalate per the provider contract |
| 409, `payment-token-used` | Authorize | An earlier attempt used this token; nothing was authorized for this one | Not a decline. Close this attempt; query the earlier one and take its outcome; keep the order pending until then |
| 422 | Authorize | The request failed validation | Fix the request; do not retry unchanged |
| 429 | Any | Rate limit reached | Wait for `Retry-After`; for authorize, the attempt was not processed |
| 503 or timeout | Authorize | The outcome is unknown | Record UNKNOWN; query the status before any new attempt |
| 503 or timeout | Status, void | No answer now | Retry with backoff; the call is safe to repeat |
| 404 | Status | The provider has not received the attempt | Conclusive after 10 minutes; then a new attempt with a new key and the same token is allowed |
| 404 | Void | No such authorization | Query the status; do not repeat the void |
| 409 | Void | The funds were captured | Issue a refund as a new business action |

After `payment-token-used` the provider knows the earlier attempt, so its status can no longer be `404`. If it still is, the two answers contradict each other, and the order goes to manual review.

<a id="sec-timeouts"></a>

# Timeouts and Retries

A network timeout does not imply decline [1]. Each operation has its own rule, because only one of them can charge a customer.

| Operation | Client timeout | Retry | Why |
| :--- | :--- | :--- | :--- |
| Authorize | 3 seconds [3] | None; the outcome is resolved by status inquiry | A blind retry is how double charges happen |
| Status inquiry | 3 seconds | Up to 3 times with exponential backoff, then left to the next reconciliation run | Read-only; safe to repeat |
| Void | 3 seconds | With backoff until accepted or `409` | Idempotent by its own key |

Reconciliation runs every 5 minutes and queries every attempt recorded as UNKNOWN, at no more than 80 inquiries per second [3].

When 20% of authorizations time out within 30 seconds, the consumer's circuit breaker opens: it sends one authorization every 10 seconds and holds the rest on its own queue until they succeed again [3]. The provider therefore sees its load fall during an incident, and the held orders have no attempt to reconcile.

<a id="sec-security"></a>

# Security

Mutual authentication and scoped service authorization; credentials rotate without downtime [1]. Access is limited to authorization, status inquiry and void. The handbook's example clause names only the first two; void is added because an order that cannot proceed must release its authorization [4].

- **Transport and identity.** TLS 1.2 or later with a client certificate issued by the provider. The certificate is rotated every 90 days [3]; the provider accepts the old and the new certificate for an overlap period, so rotation needs no downtime.
- **Network.** The provider accepts calls only from Harbourline's fixed egress addresses.
- **Secrets.** The private key is held in a managed key store and mounted only into the Payments service.
- **Data.** No card data crosses this interface; `payment_token` is a single-use token from the hosted fields. Every request carries `traceparent` and a non-sensitive correlation identifier; payment card data is never logged [1].

The threat model lists the threats to this interface and the controls that answer them.

<a id="sec-nfr_sla"></a>

# Non-Functional Requirements and SLA

The handbook states no service levels for the provider; the figures in the front matter are illustrative and listed in the case assumptions [3]. Throughput follows from 500 order submissions per second at peak, one attempt per order.

<a id="tbl-sla"></a>**Table 6.** Service levels

| Requirement | Target | Measured by |
| :--- | :--- | :--- |
| Availability | 99.95% per month | Provider's monthly service report; consumer's own success rate |
| Latency | p95 1 second for authorize | Consumer-side histogram per operation |
| Throughput | 500 authorizations per second at peak | Load test against the provider's performance sandbox, when available |
| Rate limit | 600 requests per second per client certificate [3]: 500 authorizations, 80 status inquiries, 20 for voids and spare | `429` count on the consumer's dashboard |
| Unknown outcomes | Resolved by status inquiry; no new attempt before a conclusive `404` | Reconciliation log |

<a id="tbl-ownership"></a>**Table 7.** Ownership and escalation

| Ownership | Provider | Consumer |
| :--- | :--- | :--- |
| Operational owner | Merchant support desk | Payments team lead |
| Support window | 24 hours, every day | 24 hours, every day, on-call |
| Incident escalation | Provider incident line, then account manager | Payments on-call, then head of engineering |
| Change notification | 60 days before a breaking change [3] | Contract tests in every build |

<a id="sec-versioning"></a>

# Versioning and Deprecation

Backward-compatible changes require passing consumer contract tests; breaking changes require a new major version and an agreed migration window [1]. The major version is in the path (`/payments/v1`). When a v2 is published, v1 stays available for the agreed migration window, and the provider announces its retirement date at least 60 days ahead [3]. Adding an optional field or a new `status` value is a minor change; the consumer ignores fields it does not know and treats an unknown `status` as UNKNOWN.

<a id="sec-conformance"></a>

# Conformance

Before go-live, and on every change to the contract, these tests run against the provider's sandbox:

| Test | Pass condition |
| :--- | :--- |
| Repeat an authorize with the same key and payload | `200` with the original result; one authorization in the provider's records |
| Repeat with the same key and a different amount | `409` with the type `idempotency-key-conflict` |
| Drop the answer to an authorize | Status inquiry returns the outcome the provider recorded |
| Status of an unknown attempt | `404` |
| Second attempt with a token already used | `409` with the type `payment-token-used`; the status of the first attempt gives its outcome; one authorization in the provider's records |
| Void twice | One void; the second call returns the same result |
| Exceed the rate limit | `429` with `Retry-After` |
| Rotate the client certificate | No failed call during the overlap |

<a id="sec-change_log"></a>

# Change Log

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0.0 | 2026-02-27 | Authorization, status inquiry and void |
| 1.1.0 | 2026-03-13 | `PROCESSING` status, problem details, rate limits, examples, timeouts and retries per operation, conformance tests |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.4: Interface control document, example clauses*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
2. European Union (2018). *Commission Delegated Regulation (EU) 2018/389: regulatory technical standards for strong customer authentication*. https://eur-lex.europa.eu/eli/reg_del/2018/389/oj
3. DocForge solutions architecture examples (2026). *Checkout case: illustrative assumptions (cases/checkout/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.1: Reference design, resilient checkout with external payment*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
