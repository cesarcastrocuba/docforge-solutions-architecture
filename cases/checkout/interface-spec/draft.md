---
title: "PAYMENT-AUTH-v1: Payments Service to External Payment Provider"
subtitle: "Interface control document for card payment authorization"
doc_type: "interface-spec"
interface_id: "PAYMENT-AUTH-v1"
version: "1.1.0"
provider: "External payment provider"
consumers:
  - "Payments service (checkout platform)"
style: "rest"
contract: "contracts/payment-auth.yaml"
sla:
  availability: "99.95% (illustrative)"
  latency_p95_ms: 1000
  throughput: "500 authorizations per second at peak"
language: "en"
date: "2026-12-05"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Payments team"
  reviewers:
    - "Checkout architecture"
    - "Security engineering"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-02"
      author: "Payments team"
      changes: "First version, from the handbook's example clauses"
    - version: "1.1.0"
      date: "2026-12-05"
      author: "Payments team"
      changes: "Problem details, rate limits, examples, timeouts and retries per operation, conformance tests"
---

# Overview and Parties {#sec-overview}

PAYMENT-AUTH-v1 is the interface between the Payments service of the checkout platform and the external payment provider [@checkout-handbook-a4]. It covers authorization, status inquiry and void. Capture, refunds and settlement files stay outside this interface; they are governed by the acquiring contract.

This document is the interface control document both parties sign. It is written for the Payments team, who build the consumer, and the provider's integration team, who confirm that their API behaves as stated. Where the provider's own documentation and this document differ, the OpenAPI contract decides, and the difference is raised as a change request.

- **Provider:** the external payment provider; operational owner is the provider's merchant support desk.
- **Consumer:** the Payments service, the only component of the checkout platform allowed to call the provider; operational owner is the Payments team lead.
- **Contract:** the OpenAPI specification at `contracts/payment-auth.yaml` is the authoritative schema.
- **Version:** 1.1.0, following Semantic Versioning 2.0.0.

<!-- standards -->

## Scope and purpose {#sec-scope}

The interface lets the checkout take card payments without ever handling card data. The customer enters the card in the provider's hosted fields; the storefront receives a `payment_token`, and the Payments service authorizes against that token. The platform stores the token reference and the provider's authorization reference, never the card number [@checkout-assumptions].

The interface must make three behaviours safe at 500 authorizations per second [@checkout-assumptions]: repeating a request, losing an answer, and undoing an authorization after the order cannot proceed.

# Interaction Diagram {#sec-interaction}

@fig-auth shows an authorization whose answer is lost, followed by the status inquiry that resolves it. A network timeout does not imply decline.

```diagram
type: sequence
id: fig-auth
title: "Authorization with an unknown outcome"
alt: "Payments sends an authorization with its payment_attempt_id; the call times out; Payments later asks the provider for the status of the same attempt and receives AUTHORIZED."
participants:
  - {id: payments, kind: container, label: "Payments service"}
  - {id: provider, kind: system, external: true, label: "Payment provider"}
messages:
  - {from: payments, to: provider, label: "POST /authorizations, Idempotency-Key = payment_attempt_id"}
  - {from: provider, to: payments, label: "No answer: timeout, outcome UNKNOWN", kind: reply}
  - {from: payments, to: provider, label: "GET /authorizations/{payment_attempt_id}"}
  - {from: provider, to: payments, label: "200 AUTHORIZED", kind: reply}
```

# Operations or Messages {#sec-operations}

The table is generated from the OpenAPI contract named in the front matter.

<!-- interface-operations -->

## Authorize a payment attempt {#sec-op-authorize}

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

## Query the status of an attempt {#sec-op-status}

`GET /authorizations/{payment_attempt_id}` returns the recorded outcome of an attempt. Reconciliation calls it for every attempt whose authorization timed out. A `404` means the provider never received the attempt; only then may the Payments service start a new attempt, with a new `payment_attempt_id`.

## Void an authorization {#sec-op-void}

`POST /authorizations/{payment_attempt_id}/void` cancels an authorization when the order cannot proceed. It is a new business action, not a rollback [@checkout-handbook-a1]. It carries its own idempotency key, derived from the attempt, so a repeated void has one effect. A `409` means the funds were captured; the consumer then requests a refund through the acquiring process, outside this interface.

# Data Model {#sec-data_model}

| Field | Type | Required | Rule |
| :--- | :--- | :--- | :--- |
| `payment_attempt_id` | string, up to 64 characters | yes | One per attempt; sent as the idempotency key |
| `order_id` | string, up to 64 characters | yes | The order the attempt pays for; also the correlation identifier |
| `amount` | integer | yes | Minor units, greater than zero |
| `currency` | string | yes | ISO 4217 three-letter code [@checkout-handbook-a4] |
| `payment_token` | string | yes | Token from the provider's hosted fields; never card data |

: Authorization request fields {#tbl-auth-fields}

| Field | Type | Rule |
| :--- | :--- | :--- |
| `status` | string | `AUTHORIZED`, `DECLINED` or `VOIDED` |
| `provider_reference` | string | The provider's identifier of the authorization; stored by Payments |
| `decline_code` | string | Present when declined; mapped to customer wording by the platform, never shown verbatim |

: Authorization result fields {#tbl-result-fields}

# Idempotency {#sec-idempotency}

`payment_attempt_id` is sent as the provider idempotency key [@checkout-handbook-a4]. The rules both parties follow:

- The Payments service creates one `payment_attempt_id` per attempt and records it, in the same transaction as the attempt, before calling the provider.
- The provider keeps the key and its result for at least 7 days [@checkout-assumptions]; a repeat within that time returns the original result.
- A repeated key with a conflicting payload is rejected or escalated per the provider contract [@checkout-handbook-a4].
- This interface rejects such a repeat with `409`, and the consumer does not retry it.
- A new attempt for the same order, after a decline or a `404` on status, gets a new key. One order may have several attempts; one attempt has at most one charge.

# Errors {#sec-errors}

Errors are returned as RFC 9457 problem details (`application/problem+json`), with a `type` URI the consumer can act on.

| Status | Operation | Meaning | Consumer action |
| :--- | :--- | :--- | :--- |
| 409 | Authorize | The key is known with a different payload | Do not retry; raise an incident; escalate per the provider contract |
| 422 | Any | The request failed validation | Fix the request; do not retry unchanged |
| 429 | Any | Rate limit reached | Wait for `Retry-After`; for authorize, the attempt was not processed |
| 503 or timeout | Authorize | The outcome is unknown | Record UNKNOWN; query the status before any new attempt |
| 503 or timeout | Status, void | No answer now | Retry with backoff; the call is safe to repeat |
| 404 | Status | The provider never received the attempt | A new attempt with a new key is allowed |
| 409 | Void | The funds were captured | Issue a refund as a new business action |

: Errors and consumer actions {#tbl-errors}

# Timeouts and Retries {#sec-timeouts}

A network timeout does not imply decline [@checkout-handbook-a4]. Each operation has its own rule, because only one of them can charge a customer.

| Operation | Client timeout | Retry | Why |
| :--- | :--- | :--- | :--- |
| Authorize | 3 seconds [@checkout-assumptions] | Never with a new key; the outcome is resolved by status inquiry | A blind retry is how double charges happen |
| Status inquiry | 3 seconds | Up to 3 times with exponential backoff, then left to the next reconciliation run | Read-only; safe to repeat |
| Void | 3 seconds | With backoff until accepted or `409` | Idempotent by its own key |

Reconciliation runs every 5 minutes and queries every attempt recorded as UNKNOWN [@checkout-assumptions].

# Security {#sec-security}

Mutual authentication and scoped service authorization; credentials rotate without downtime, and access is limited to authorization, status inquiry and void [@checkout-handbook-a4].

- **Transport and identity.** TLS 1.2 or later with a client certificate issued by the provider. The certificate is rotated every 90 days [@checkout-assumptions]; the provider accepts the old and the new certificate for an overlap period, so rotation needs no downtime.
- **Network.** The provider accepts calls only from Harbourline's fixed egress addresses.
- **Secrets.** The private key is held in a managed key store and mounted only into the Payments service.
- **Data.** No card data crosses this interface; `payment_token` is a single-use token from the hosted fields. Every request carries `traceparent` and a non-sensitive correlation identifier; payment card data is never logged [@checkout-handbook-a4].

The threat model lists the threats to this interface and the controls that answer them.

# Non-Functional Requirements and SLA {#sec-nfr_sla}

The handbook states no service levels for the provider; the figures in the front matter are illustrative and listed in the case assumptions [@checkout-assumptions]. Throughput follows from 500 order submissions per second at peak, one attempt per order.

| Requirement | Target | Measured by |
| :--- | :--- | :--- |
| Availability | 99.95% per month | Provider's monthly service report; consumer's own success rate |
| Latency | p95 1 second for authorize | Consumer-side histogram per operation |
| Throughput | 500 authorizations per second at peak | Load test against the provider's performance sandbox, when available |
| Rate limit | 600 requests per second per client certificate [@checkout-assumptions] | `429` count on the consumer's dashboard |
| Unknown outcomes | Resolved by status inquiry, never by a new attempt with a new key | Reconciliation log |

: Service levels {#tbl-sla}

| Ownership | Provider | Consumer |
| :--- | :--- | :--- |
| Operational owner | Merchant support desk | Payments team lead |
| Support window | 24 hours, every day | 24 hours, every day, on-call |
| Incident escalation | Provider incident line, then account manager | Payments on-call, then head of engineering |
| Change notification | 60 days before a breaking change [@checkout-assumptions] | Contract tests in every build |

: Ownership and escalation {#tbl-ownership}

# Versioning and Deprecation {#sec-versioning}

Backward-compatible changes require passing consumer contract tests; breaking changes require a new major version and an agreed migration window [@checkout-handbook-a4]. The major version is in the path (`/payments/v1`). When a v2 is published, v1 stays available for the agreed migration window, and the provider announces its retirement date at least 60 days ahead [@checkout-assumptions]. Adding an optional field or a new `status` value is a minor change; the consumer ignores fields it does not know and treats an unknown `status` as UNKNOWN.

# Conformance {#sec-conformance}

Before go-live, and on every change to the contract, these tests run against the provider's sandbox:

| Test | Pass condition |
| :--- | :--- |
| Repeat an authorize with the same key and payload | `200` with the original result; one authorization in the provider's records |
| Repeat with the same key and a different amount | `409` problem details |
| Drop the answer to an authorize | Status inquiry returns the outcome the provider recorded |
| Status of an unknown attempt | `404` |
| Void twice | One void; the second call returns the same result |
| Exceed the rate limit | `429` with `Retry-After` |
| Rotate the client certificate | No failed call during the overlap |

# Change Log {#sec-change_log}

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0.0 | 2026-12-02 | Authorization, status inquiry and void |
| 1.1.0 | 2026-12-05 | Problem details, rate limits, examples, timeouts and retries per operation, conformance tests |
