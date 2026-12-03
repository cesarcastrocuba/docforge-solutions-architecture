---
title: "Threat Model: Checkout Platform"
subtitle: "STRIDE analysis of order acceptance and payment"
doc_type: "threat-model"
system: "Checkout platform"
version: "1.0.0"
language: "en"
date: "2026-12-02"
diagram_style: "classic"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Security engineering"
  reviewers:
    - "Security engineering"
    - "Payments team lead"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2026-12-02"
      author: "Security engineering"
      changes: "First model of the checkout design in the case's SAD"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the checkout platform described in the case's architecture document, from the customer's request to the external payment provider. It applies STRIDE to each element of the data-flow diagram. Likelihood and impact are illustrative ratings for the example [@checkout-assumptions].

The assets in scope are:

- **Orders**: what the customer bought, the amount and the delivery address, with the outbox rows written beside them.
- **Payment attempts**: each `payment_attempt_id`, its outcome and the provider reference.
- **Events**: the order and payment events on the broker.
- **Logs and traces**: the operational record, which must never hold card data.
- **Provider credentials**: the client certificate and scopes for PAYMENT-AUTH-v1.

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
- **Processes to logs**: every process may append to logs and traces; none may write card data there.

# Threats {#sec-threats}

Each threat is rated with three levels of likelihood and impact; the risk level is their product: 1 to 2 is low, 3 to 4 is medium and 6 to 9 is high.

<!-- threat-table -->

# Mitigations {#sec-mitigations}

- **Provider boundary (T-01, T-06, T-08)**: mutual TLS, scoped service authorization, rotation without downtime, and `payment_attempt_id` as the idempotency key, following the interface specification's clauses.
- **Request integrity (T-02)**: amounts are integers in minor units and are recomputed on the server.
- **Duplicates (T-07)**: every consumer keeps an inbox in the same transaction as its state change.
- **Sensitive data (T-04, T-09)**: card data never enters logs; backups are encrypted and restores are restricted.
- **Availability (T-05)**: rate limits and load shedding once storage or backlog limits are reached.

# Residual Risk {#sec-residual_risk}

The matrix places each threat by likelihood and impact. An open mitigation keeps its residual rating until it closes.

<!-- risk-matrix -->

Two residual risks remain medium: the order flood at peak (T-05), which load shedding bounds but does not remove, and database backups (T-09), whose encryption is still open. Both have an owner in the readiness review.

# Assumptions {#sec-assumptions}

- The payment provider authenticates the platform with mutual TLS and honours the idempotency key.
- The Order service is the only writer to the order store.
- Card data never reaches the platform; the provider's hosted fields collect it.

# Validation {#sec-validation}

Security engineering reviewed the diagram with the checkout and payments teams. The model is reviewed again when PAYMENT-AUTH-v1 changes major version or a new element joins the diagram.
