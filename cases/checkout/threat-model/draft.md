---
title: "Threat Model: Checkout Platform"
subtitle: "STRIDE analysis of order acceptance and payment"
doc_type: "threat-model"
system: "Checkout platform"
version: "1.2.0"
language: "en"
date: "2026-09-25"
diagram_style: "classic"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.2.0"
  status: "Reviewed"
  owner: "Security engineering"
  reviewers:
    - "Security engineering"
    - "Payments team lead"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2026-02-27"
      author: "Security engineering"
      changes: "First model of the checkout design in the case's SAD"
    - version: "1.1.0"
      date: "2026-03-13"
      author: "Security engineering"
      changes: "STRIDE per element for every element of the diagram; controls mapped to the security baseline; residual owners; every mitigation planned"
    - version: "1.2.0"
      date: "2026-09-25"
      author: "Security engineering"
      changes: "Statuses set from the evidence of the build; T-09 still open and handed to the readiness review"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the checkout platform described in the case's architecture document, from the customer's request to the external payment provider. It applies STRIDE to each element of the data-flow diagram: every process, store and external party, for every category that applies to that kind of element. Likelihood and impact are illustrative ratings for the example [@checkout-assumptions].

It is written for security engineering, who approve it, and for the checkout and payments teams, who own the mitigations. The model is an input to the readiness review: an open mitigation with a medium or high residual rating blocks go-live unless its owner accepts it in writing.

## Method {#sec-method}

1. Draw the data flow of the design in the SAD, with its trust boundaries (@fig-dfd).
2. For each element, ask the STRIDE questions that apply to its kind: processes face all six; stores face tampering, repudiation, information disclosure and denial of service; external parties face spoofing and repudiation.
3. Rate each threat's likelihood and impact on three levels; the risk level is their product.
4. Map each threat to a mitigation and, where it exists, a control of the security baseline [@checkout-handbook-f].
5. Record the residual rating after the mitigation, its status and its owner.

## Assets {#sec-assets}

| Asset | Classification | Why it matters |
| :--- | :--- | :--- |
| Orders, with the outbox rows written beside them | Confidential (personal data) | What the customer bought, the amount and the delivery address |
| Payment attempts | Confidential | Each `payment_attempt_id`, its outcome and the provider reference; the proof of what was charged |
| Events on the broker | Internal | Drive reservation, payment and notification; a forged or replayed one has a business effect |
| Logs and traces | Internal | The operational record; must never hold card data |
| Provider credentials | Secret | The client certificate and scopes for PAYMENT-AUTH-v1; whoever holds them can authorize payments |

Card numbers are not an asset of the platform: they are entered in the provider's hosted fields and never reach it [@checkout-assumptions]. That is the most important control in this model. The page that embeds the hosted fields can still be attacked, by a script that shows a false form; it stays in PCI DSS scope and in the storefront programme's own threat model.

<!-- standards -->

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the processes, stores and external parties. The dashed frame is the checkout platform's trust boundary: the customer and the payment provider are outside it.

```diagram
type: dataflow
id: fig-dfd
title: "Checkout data flow"
alt: "Inside the checkout platform's trust boundary, the customer's order request reaches the checkout API, which writes traces to the logs and passes PlaceOrder to the order workflow; the workflow writes the order and outbox row to the order store and OrderAccepted to the event broker; payments takes the payment command from the broker, asks the external payment provider to authorize and receives the outcome."
elements:
  - {id: customer, kind: external, label: "Customer", at: [0, 0]}
  - {id: api, kind: process, label: "1. Checkout API", at: [0, 1]}
  - {id: orders, kind: process, label: "2. Order workflow", at: [0, 2]}
  - {id: db, kind: store, label: "D1 Orders and outbox", at: [0, 3]}
  - {id: logs, kind: store, label: "D3 Logs and traces", at: [1, 1]}
  - {id: broker, kind: store, label: "D2 Event broker", at: [1, 2]}
  - {id: payments, kind: process, label: "3. Payments", at: [1, 3]}
  - {id: provider, kind: external, label: "Payment provider", at: [2, 3]}
boundaries:
  - {id: platform, label: "Checkout platform", contains: [api, orders, db, logs, broker, payments]}
relations:
  - {from: customer, to: api, label: "order request"}
  - {from: api, to: orders, label: "PlaceOrder"}
  - {from: orders, to: db, label: "order, outbox row"}
  - {from: orders, to: broker, label: "OrderAccepted"}
  - {from: broker, to: payments, label: "payment command"}
  - {from: payments, to: provider, label: "authorize"}
  - {from: provider, to: payments, label: "outcome"}
  - {from: api, to: logs, label: "trace"}
```

# Trust Boundaries {#sec-trust_boundaries}

- **Customer to platform**: the customer's client is untrusted. Every PlaceOrder is authenticated and validated at the checkout API, and the server recomputes the amount.
- **Platform to payment provider**: requests leave the boundary over mutual TLS with scoped service authorization; responses re-enter it and are never trusted for an unknown outcome without a status inquiry.
- **Processes to logs**: every process may append to logs and traces; none may write card data there, and none may change what was written.
- **Inside the platform**: services authenticate each other, and the broker grants send and listen rights per subscription, so a compromised service cannot speak for another.

# Threats {#sec-threats}

Each threat is rated with three levels of likelihood and impact; the risk level is their product: 1 to 2 is low, 3 to 4 is medium and 6 to 9 is high.

<!-- threat-table -->

## Coverage per element {#sec-coverage}

Every element of @fig-dfd was examined for every STRIDE category that applies to its kind. A dash means the category does not apply to that kind of element.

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

# Mitigations {#sec-mitigations}

Mitigations are grouped by the area of the security baseline they implement [@checkout-handbook-f], so the review can check them against the organisation's requirements.

| Control area | Mitigation | Threats | Owner |
| :--- | :--- | :--- | :--- |
| Access control and identity (F.4) | Mutual TLS and scoped authorization to the provider; key in a managed key store, rotated every 90 days [@checkout-assumptions]; service identities inside the cluster; per-subscription broker rights | T-01, T-06, T-12, T-15, T-26, T-27 | Platform team |
| Data protection (F.6) | Hosted fields keep card data out; TLS 1.2 or later everywhere; encrypted backups with managed keys; append-only log store | T-04, T-09, T-22 | Security engineering |
| Application security (F.7) | Server-side price recomputation; state-machine checks; problem details without internals; static analysis, dependency scanning and authenticated dynamic scans in the pipeline | T-02, T-13, T-14, T-16, T-23 | Checkout team |
| System security (F.5) | Hardened container images; patching by criticality; logged administrative sessions; continuous security monitoring | T-14, T-18, T-28 | Platform team |
| Resilience | Rate limits and load shedding; zone-redundant database; dead-letter queues; circuit breaker before the provider; reconciliation of unknown payments | T-05, T-17, T-19, T-21, T-24 | Checkout and Payments teams |
| Idempotency | Client idempotency key; consumer inboxes; `payment_attempt_id` as the provider's idempotency key | T-07, T-08 | Payments team |

# Residual Risk {#sec-residual_risk}

The matrix places each threat by its likelihood and impact before mitigation; the Residual column of the threat table in @sec-threats gives what remains. While a mitigation is open, the residual rating does not count on it.

<!-- risk-matrix -->

Four residual risks remain medium:

| Threat | Why it stays medium | Owner | Decision |
| :--- | :--- | :--- | :--- |
| T-05 order flood at peak | Load shedding bounds it but turns some customers away | Head of engineering | Accepted; durability ranks above availability of acknowledgment |
| T-09 backups readable | Backups are encrypted with the cloud platform's keys, so anyone with restore rights can read them; the customer-managed key that would separate the two is not in place | Security engineering | Open; a launch condition (SE-04), because the managed database takes such a key only when a server is created |
| T-19 database exhaustion | A zone-redundant standby does not help if storage fills | Checkout team | Accepted with storage alerts and load shedding |
| T-24 provider stall at peak | The platform cannot make the provider answer | Payments team lead | Accepted; the circuit breaker limits unknown outcomes, customers see "payment pending" and reconciliation resolves |

# Assumptions and Out of Scope {#sec-assumptions}

- The payment provider authenticates the platform with mutual TLS and honours the idempotency key.
- The provider's hosted fields authenticate the cardholder with 3-D Secure before the order is placed.
- The Order service is the only writer to the order store.
- Card data never reaches the platform; the provider's hosted fields collect it [@checkout-assumptions].
- The storefront, customer accounts and their login are out of scope; this model starts at the gateway and trusts its session validation.
- The provider's own security and the acquiring process (capture, refunds, disputes) are out of scope; they are governed by the acquiring contract.
- Insider threats from administrators are mitigated by logged sessions but not modelled in detail.

# Validation {#sec-validation}

Security engineering reviewed the diagram and the threat list with the checkout and payments teams in March, and in September checked the evidence behind each status: a test, a configuration or a scan report for every threat marked mitigated. The readiness review checks that every mitigation marked mitigated has evidence and that open ones have a date. The model is reviewed again when PAYMENT-AUTH-v1 changes major version, a new element joins the diagram, or a security incident touches the checkout.
