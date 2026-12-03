---
title: "Migration Plan: Distributor Order Integration"
subtitle: "Connecting the online store and two logistics partners to the ERP in three waves"
doc_type: "migration-plan"
program: "Order integration programme"
version: "1.0.0"
status: "Review"
owner: "Integration architecture"
start: "2027-01-11"
end: "2027-06-25"
language: "en"
date: "2026-12-02"
diagram_style: "outline"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.0.0"
  status: "Review"
  owner: "Integration architecture"
  reviewers:
    - "ERP team lead"
    - "Order team lead"
    - "Finance systems lead"
  approvers:
    - "Head of IT"
  history:
    - version: "1.0.0"
      date: "2026-12-02"
      author: "Integration architecture"
      changes: "Waves, cut-over and rollback ready for review"
---

# Context and Scope {#sec-context_and_scope}

The distributor's ERP stays the system of record for inventory and invoices for at least three more years [@erp-handbook-a6]. Its only supported interfaces are a nightly flat-file export and a vendor message adapter. The programme connects a new online store, which must submit orders in near real time, and two logistics partners, which must exchange shipment updates. The schedule and its dates are illustrative [@erp-assumptions].

In scope: order submission, partner shipment exchange, partner credentials and reconciliation. Out of scope: replacing the ERP, and the ERP's own reports.

<!-- standards -->

# Baseline {#sec-baseline}

@fig-today shows the estate today: the ERP, its nightly export and the vendor message adapter, with no real-time path from outside.

```diagram
type: deployment
id: fig-today
title: "Order integration today"
alt: "Today the ERP, its nightly export and the vendor message adapter sit in the distributor's data centre; the integration cloud holds the licensed iPaaS tenant with no flows; the logistics partners have no connection."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/erp.yaml
view: {as_of: today, level: 3}
```

| Area | Baseline | Constraint |
| :--- | :--- | :--- |
| ERP interfaces | Nightly flat-file export and vendor message adapter | No other supported interface [@erp-handbook-a6] |
| Orders | No online channel | The store needs near real-time submission |
| Partners | No integration | Two partners need shipment updates |

# Target {#sec-target}

@fig-target shows the target. Orders are accepted into the order service's store and published through an outbox, so the store stays available when the ERP is down. The ERP adapter is the only component that calls the ERP; it applies the rate limit agreed with the ERP team and writes idempotently using the order identifier. The iPaaS handles partner connectivity and mapping, with mappings kept in version control and promoted through environments.

```diagram
type: deployment
id: fig-target
title: "Order integration target"
alt: "In the target, the online store submits orders to the order service, which keeps orders and outbox rows in the order store; the ERP adapter reads the outbox and submits orders through the vendor adapter; reconciliation compares totals between the order store and the ERP; the iPaaS partner flows read the nightly export and exchange shipment updates with both partners, using credentials from a managed store."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/erp.yaml
view: {level: 3, at: {store: [0, 0], orders: [0, 1], order-db: [0, 2], secrets: [0, 3], partner-b: [0, 4], adapter: [1, 1], recon: [1, 2], ipaas: [1, 3], partner-a: [1, 4], vendor-adapter: [2, 1], erp: [2, 2], export: [2, 3]}}
```

Acceptance for a wave means: the workload serves production traffic from the target, its checks pass, and the reconciliation shows no unexplained difference for the parallel period.

# Strategy by Workload {#sec-strategy_by_workload}

The ERP and its interfaces are retained. Partner exchange moves to the licensed iPaaS's standard connectors, and order submission is built new around an outbox and an adapter.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

@fig-transition shows the transition: every new item is marked, and the existing ERP interfaces stay as they are.

```diagram
type: deployment
id: fig-transition
title: "Order integration transition"
alt: "The transition view marks the order network, the order service, the order store, the ERP adapter, reconciliation, the partner flows, the credentials store and the online store as new; the ERP and its interfaces stay."
orientation: landscape
spacing: compact
key: right
relation_labels: technology
model: ../model/erp.yaml
view: {transition: true, level: 3, at: {store: [0, 0], orders: [0, 1], order-db: [0, 2], secrets: [0, 3], partner-b: [0, 4], adapter: [1, 1], recon: [1, 2], ipaas: [1, 3], partner-a: [1, 4], vendor-adapter: [2, 1], erp: [2, 2], export: [2, 3]}}
```

Wave 1 agrees the ERP adapter's rate limit with the ERP team and sets up the iPaaS environments and promotion pipeline. Wave 2 moves the partner credentials and builds the partner flows. Wave 3 builds order submission and runs reconciliation in a parallel period before cut-over.

<!-- migration-waves -->

# Dependencies {#sec-dependencies}

- Partner flows depend on the managed credentials store: each partner flow has its own identity.
- Order submission depends on the vendor message adapter and on the rate limit agreed for it.
- Reconciliation depends on order submission: it compares order and invoice totals between the two systems.

# Cutover {#sec-cutover}

Order submission goes live after the parallel period, in this order:

1. Confirm that reconciliation reported no unexplained difference during the parallel period.
2. Switch the online store from its test endpoint to production.
3. Watch the outbox age and the adapter's drain rate against the agreed limit.
4. Confirm the first ERP confirmations reach the store.

# Rollback {#sec-rollback}

The store keeps accepting orders during a rollback, because orders wait in the order store's outbox. Rolling back means pausing the ERP adapter, fixing the cause and draining the backlog within the rate limit. No order is re-entered by hand.

# Validation and Acceptance {#sec-validation_and_acceptance}

Tests cover duplicate delivery to the adapter, an ERP outage of several hours followed by a controlled drain within the rate limit, a mapping change promoted through environments, and a partner sending a malformed document to the dead-letter path [@erp-handbook-a6]. Reconciliation runs in the parallel period before cut-over.

# Decommissioning {#sec-decommissioning}

Partner files from the nightly export stop once both partner flows are accepted. The export itself stays in use for reference data, whose daily freshness has been accepted by the business [@erp-handbook-a6].

# Risks {#sec-risks}

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Platform-specific mappings deepen lock-in | Medium | The ERP adapter and the canonical order contract stay outside the iPaaS |
| Per-transaction pricing grows with volume | Medium | Track iPaaS cost per flow each month |
| Stock figures are approximate while orders wait | Medium | The store shows availability bands; the ERP's confirmation is final |
| An ERP outage builds a backlog | High | Drain within the agreed rate limit, tested before cut-over |

# Communication {#sec-communication}

The programme board receives a weekly note with the wave, the open risks and the next gate. The ERP team is told before every change to the adapter's drain rate.

# Exit Plan {#sec-exit_plan}

The exit plan is exercised by exporting all mappings and interface definitions [@erp-handbook-a6]; the export is kept with the programme records.
