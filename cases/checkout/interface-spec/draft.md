---
title: "PAYMENT-AUTH-v1: Payments Service to External Payment Provider"
subtitle: "Interface control document for card payment authorization"
doc_type: "interface-spec"
interface_id: "PAYMENT-AUTH-v1"
version: "1.0.0"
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
date: "2026-12-02"
document_control:
  version: "1.0.0"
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
---

# Overview and Parties {#sec-overview}

PAYMENT-AUTH-v1 is the interface between the Payments service of the checkout platform and the external payment provider [@checkout-handbook-a4]. It covers authorization, status inquiry and void. Capture, refunds and settlement files stay outside this interface.

- **Provider:** the external payment provider.
- **Consumer:** the Payments service, the only component allowed to call the provider.
- **Contract:** the OpenAPI specification at `contracts/payment-auth.yaml` is the authoritative schema.
- **Version:** 1.0.0, following Semantic Versioning 2.0.0.

<!-- standards -->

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

# Data Model {#sec-data_model}

| Field | Type | Required | Rule |
| :--- | :--- | :--- | :--- |
| `payment_attempt_id` | string | yes | One per attempt; sent as the idempotency key |
| `order_id` | string | yes | The order the attempt pays for |
| `amount` | integer | yes | Minor units, greater than zero |
| `currency` | string | yes | ISO 4217 three-letter code [@checkout-handbook-a4] |
| `payment_token` | string | yes | Token from the provider's hosted fields; never card data |

: Authorization request fields {#tbl-auth-fields}

# Errors {#sec-errors}

| Status | Meaning | Consumer action |
| :--- | :--- | :--- |
| 409 on authorize | The key is known with a different payload | Do not retry; escalate per the provider contract |
| 422 | The request failed validation | Fix the request; do not retry unchanged |
| 503 or timeout | The outcome is unknown | Query the status before any new attempt |
| 409 on void | The funds were captured | Issue a refund as a new business action |

: Errors and consumer actions {#tbl-errors}

A repeated key with a conflicting payload is rejected or escalated per the provider contract [@checkout-handbook-a4].

# Security {#sec-security}

Mutual authentication and scoped service authorization; credentials rotate without downtime, and access is limited to authorization and status inquiry [@checkout-handbook-a4]. The illustrative rotation period is in the case assumptions [@checkout-assumptions].

Every request carries `traceparent` and a non-sensitive correlation identifier; payment card data is never logged.

# Non-Functional Requirements and SLA {#sec-nfr_sla}

The handbook states no service levels for the provider; the figures in the front matter are illustrative and listed in the case assumptions [@checkout-assumptions], as is the consumer's client timeout. Throughput follows from 500 order submissions per second at peak, one attempt per order. A timeout is treated as an unknown outcome, never as a decline.

| Requirement | Rule |
| :--- | :--- |
| Unknown outcomes | Resolved by status inquiry, never by a new attempt with a new key |
| Support | Each party names an operational owner, support window, incident escalation path and change-notification channel |

: Operational rules {#tbl-sla}

# Versioning and Deprecation {#sec-versioning}

Backward-compatible changes require passing consumer contract tests; breaking changes require a new major version and an agreed migration window [@checkout-handbook-a4].

# Change Log {#sec-change_log}

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0.0 | 2026-12-02 | Authorization, status inquiry and void |
