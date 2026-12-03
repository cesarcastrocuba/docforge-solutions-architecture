---
title: "Architecture Contract: Distributor Order Integration"
subtitle: "What the integration team and the iPaaS owner commit to"
doc_type: "arch-contract"
kind: "contract"
initiative: "Order integration programme"
parties:
  - "Architecture review board"
  - "Integration team"
  - "ERP team"
version: "1.0.0"
status: "Draft"
signatories:
  - name: "Chair, architecture review board"
    role: "Architecture review board"
    date: "2026-12-02"
  - name: "Integration team lead"
    role: "Integration team"
    date: "2026-12-02"
  - name: "ERP team lead"
    role: "ERP team"
    date: "2026-12-02"
language: "en"
date: "2026-12-02"
document_control:
  version: "1.0.0"
  status: "Draft"
  owner: "Architecture review board"
  reviewers:
    - "Integration team lead"
    - "ERP team lead"
  approvers:
    - "Head of IT"
  history:
    - version: "1.0.0"
      date: "2026-12-02"
      author: "Architecture review board"
      changes: "Contract drafted from the review's recommendations"
---

# Parties {#sec-parties}

This contract is agreed between three parties of the distributor:

1. **The architecture review board**, which sets the architecture and checks conformance.
2. **The integration team**, which builds and runs the order service, the ERP adapter and the iPaaS partner flows.
3. **The ERP team**, which owns the ERP and its vendor message adapter.

The dates in this draft are illustrative [@erp-assumptions].

<!-- standards -->

# Scope {#sec-scope}

The contract covers the order integration described in Appendix A.6 of the handbook [@erp-handbook-a6]:

- the order service with its order store and outbox;
- the ERP adapter, the only component allowed to call the ERP;
- the nightly reconciliation between the order store and the ERP;
- the iPaaS partner flows and their credentials.

It does not cover the ERP itself, which stays the system of record for at least three more years [@erp-handbook-a6].

# Architecture and Principles to Comply With {#sec-architecture_and_principles}

The integration team commits to these principles:

1. **One door to the ERP**: only the ERP adapter calls the ERP, through the vendor message adapter.
2. **Accept first, write later**: the store's orders are accepted into the order store and published through an outbox.
3. **Idempotent writes**: the adapter writes to the ERP using the order identifier, so a redelivery has no second effect.
4. **Agreed rate**: the adapter never exceeds the rate limit agreed with the ERP team, including while draining a backlog.
5. **Portable mappings**: partner mappings live in version control and are promoted through environments; the canonical order contract stays outside the iPaaS.

# Deliverables {#sec-deliverables}

| Deliverable | Description | Milestone | Evidence |
| :--- | :--- | :--- | :--- |
| DEL-01 | Rate limit agreed with the ERP team | P1 Foundations | Signed note from the ERP team |
| DEL-02 | Mapping promotion pipeline | P1 Foundations | A mapping promoted from test to production |
| DEL-03 | Partner flows with one identity each | P2 Partner flows | Credential inventory |
| DEL-04 | Order service, outbox and ERP adapter | P3 Online orders | Duplicate and outage test reports |
| DEL-05 | Exit plan export | P4 Target | Exported mappings and interface definitions |

: Contract deliverables {#tbl-erp-deliverables}

# Conformance Requirements {#sec-conformance_requirements}

Before cut-over, the integration team shows that:

- a duplicate delivery to the adapter leaves one order in the ERP;
- an ERP outage of several hours drains within the agreed rate limit;
- a mapping change reaches production only through the promotion pipeline;
- a malformed partner document reaches the dead-letter path and alerts its owner;
- reconciliation reports every difference with an owner during the parallel period [@erp-handbook-a6].

# Measures {#sec-measures}

1. **Outbox age**: watched from cut-over; a growing age is an incident.
2. **Drain rate**: the adapter's write rate against the agreed limit, reported weekly.
3. **Reconciliation**: open differences and their owners, reported each morning.

# Governance and Dispensations {#sec-governance_and_dispensations}

A deviation from a principle needs a written dispensation from the architecture review board. The ERP team must agree to any dispensation that touches the rate limit. A dispensation names its end date and the work that closes it.

# Change Process {#sec-change_process}

1. A party proposes the change in writing, with its impact on the ERP and on the partners.
2. The architecture review board decides, after hearing the ERP team.
3. The board publishes the next version of this contract.

# Sign-off {#sec-sign_off}

By signing, the parties confirm the principles, deliverables and conformance requirements above.

<!-- contract-signatures -->
