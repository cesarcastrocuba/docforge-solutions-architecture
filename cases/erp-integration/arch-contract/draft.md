---
title: "Architecture Contract: Distributor Order Integration"
subtitle: "What the teams that build, run and supply the order integration commit to"
doc_type: "arch-contract"
kind: "contract"
initiative: "Order integration programme"
parties:
  - "Architecture review board"
  - "Order team"
  - "Integration team"
  - "ERP team"
  - "Finance director"
  - "iPaaS owner"
version: "1.1.0"
status: "Signed"
signatories:
  - name: "Chair, architecture review board"
    role: "Architecture review board"
    date: "2026-12-11"
  - name: "Order team lead"
    role: "Order team"
    date: "2026-12-11"
  - name: "Integration team lead"
    role: "Integration team"
    date: "2026-12-11"
  - name: "ERP team lead"
    role: "ERP team"
    date: "2026-12-11"
  - name: "Finance director"
    role: "Finance"
    date: "2026-12-11"
  - name: "iPaaS owner"
    role: "iPaaS owner"
    date: "2026-12-11"
language: "en"
date: "2026-12-11"
document_control:
  version: "1.1.0"
  status: "Signed"
  owner: "Architecture review board"
  reviewers:
    - "Order team lead"
    - "Integration team lead"
    - "ERP team lead"
  approvers:
    - "Head of IT"
  history:
    - version: "1.0.0"
      date: "2026-12-04"
      author: "Architecture review board"
      changes: "Contract drafted from the review's recommendations"
    - version: "1.1.0"
      date: "2026-12-09"
      author: "Architecture review board"
      changes: "Rate limit stated for any single minute, at the ERP team's request; order team, finance director and iPaaS owner as parties; measures with thresholds; exit export due before go-live. Signed on 2026-12-11"
---

# Parties {#sec-parties}

This contract is agreed between six parties of the distributor:

1. **The architecture review board**, which sets the architecture and checks conformance.
2. **The order team**, an integration engineer as lead and two contractors, which builds the order service, its outbox and the ERP adapter.
3. **The integration team**, which builds and runs the partner flows and their promotion pipeline on the iPaaS, and takes over the order path at the handover.
4. **The ERP team**, which owns the ERP, its nightly export and its vendor message adapter.
5. **The finance director**, who approves the reconciliation rules, names the owner of each kind of difference and answers for the finance systems team that builds the nightly job.
6. **The iPaaS owner**, in the infrastructure team, who runs the licensed integration platform for the whole company, sets its standards and issues the partner credentials.

The contract exists because the review approved the design with conditions, and each condition is signed by the party that can meet it. The ERP team states a rate limit and extends its export, the order team enforces the limit, finance owns what the reconciliation finds, and the board checks the evidence. The dates in this contract are illustrative [@erp-assumptions].

<!-- standards -->

# Scope {#sec-scope}

The contract covers the order integration described in Appendix A.6 of the handbook [@erp-handbook-a6]:

- the order service with its order store and outbox;
- the ERP adapter, the only component allowed to call the ERP;
- the nightly reconciliation, order by order, between the order store and the ERP;
- the iPaaS partner flows and their credentials.

It does not cover the ERP itself, which stays the system of record for at least three more years [@erp-handbook-a6].

# Architecture and Principles to Comply With {#sec-architecture_and_principles}

The parties commit to these principles. The order team answers for 1 to 4, the integration team for 5 and 6, and the finance director for 7:

1. **One door to the ERP**: only the ERP adapter calls the ERP, through the vendor message adapter.
2. **Accept first, write later**: the store's orders are accepted into the order store and published through an outbox.
3. **Idempotent writes**: the adapter writes the order identifier as the ERP's external document number, which the ERP accepts once, so a redelivery has no second effect.
4. **Agreed rate**: the adapter submits one order at a time and at most 20 in any minute, including while draining a backlog. An average does not count. An order the ERP rejects goes to the order desk and does not hold up the next one; when the desk releases it, the adapter submits it under the same identifier.
5. **Portable mappings**: partner mappings live in version control and are promoted through environments; the canonical order contract stays outside the iPaaS.
6. **One identity per flow**: every partner flow has its own credential in the managed credentials store.
7. **Owned differences**: every reconciliation difference has an owner the next morning. An order that waits longer than one working day, in the outbox or with the order desk, is a difference.

## Responsibilities {#sec-responsibilities}

R does the work, A answers for it, C is consulted and I is informed.

| Activity | Board | Order | Integration | ERP | Finance | iPaaS owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| State and change the rate limit | I | C | — | A, R | — | — |
| Enforce the rate limit; write each order once | I | A, R | — | C | — | — |
| Add order lines and dispatch list to the export | I | C | C | A, R | C | — |
| Build and run partner flows and their pipeline | I | — | A, R | — | — | C |
| Run the iPaaS tenant | I | — | C | — | — | A, R |
| Issue partner credentials | I | — | C | — | — | A, R |
| Reconcile every night; own each difference | I | C | — | C | A, R | — |
| Answer the order path's alerts, day and night | I | A, R | R | — | — | — |
| Check conformance | A, R | C | C | C | C | C |

# Conditions from the Review {#sec-review_conditions}

The review approved the design on four conditions, which this contract makes binding before online orders go live [@erp-assumptions]:

| Condition | Finding | Party | Evidence that closes it | Due |
| :--- | :--- | :--- | :--- | :--- |
| The adapter caps its drain rate | AR-01 | Order team | A six-hour outage test report: about 300 orders, never above 20 in any minute | 2027-04-09 |
| ERP writes are idempotent | AR-02 | Order team | A duplicate-delivery test report: one ERP order per identifier | 2027-04-09 |
| Every reconciliation difference has an owner | AR-08 | Finance director | A signed ownership table by kind of difference | 2027-03-15 |
| Outbox age and drain rate are monitored | AR-09 | Order team | An alert fired in test and received by on-call | 2027-04-09 |

# Deliverables {#sec-deliverables}

| Deliverable | Description | Party | Milestone and date | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| DEL-01 | Rate limit agreed with the ERP team | ERP team | P1 Foundations, 2027-02-26 | Signed note from the ERP team |
| DEL-02 | Mapping promotion pipeline | Integration team | P1 Foundations, 2027-02-26 | A mapping promoted from test to production |
| DEL-03 | Partner flows with one identity each | Integration team | P2 Partner flows, 2027-04-09 | Credential inventory |
| DEL-04 | Order service, outbox and ERP adapter, ready for the first live order | Order team | P3 Online orders, 2027-04-09 | Duplicate and outage test reports |
| DEL-05 | Exit plan export | Integration team | P3 Online orders, 2027-05-21 | Exported mappings and interface definitions |
| DEL-06 | Nightly reconciliation of each store order | Finance director | P3 Online orders, 2027-04-09 | A test night with a planted difference, reported by order identifier to the owner named in the table that closes AR-08 |
| DEL-07 | Order path handed over to the integration team | Order team | P4 Target, 2027-06-18 | A release and an outage drill run from the runbook without the contractors |
| DEL-08 | Dispatch list and store order lines in the nightly export | ERP team | P1 Foundations, 2027-02-26 | An export file with both sections, the order lines filled from test orders |

: Contract deliverables {#tbl-erp-deliverables}

# Conformance Requirements {#sec-conformance_requirements}

Before cut-over, the party that builds each part shows that:

- a duplicate delivery to the adapter leaves one order in the ERP;
- an ERP outage of several hours drains within the agreed rate limit;
- an order the ERP rejects reaches the order desk, the order behind it is written, and the rejected order is written once when the desk releases it;
- a mapping change reaches production only through the promotion pipeline;
- a malformed partner document reaches the dead-letter path and alerts its owner;
- reconciliation reports every difference with an owner during the parallel period [@erp-handbook-a6].

# Measures {#sec-measures}

Each measure runs from the day its part is in production, and the review board receives them monthly, with the cause of every breach and what was done about it.

| Measure | Threshold | Action when breached | Reported by |
| :--- | :--- | :--- | :--- |
| Outbox age | Older than 15 minutes | Page the on-call engineer; incident if older than one hour | Order team |
| Adapter rate | Above 20 orders in any minute | Incident; the ERP team is told the same day | Order team |
| Reconciliation differences | Any open after one working day | Escalate to the finance director | Finance systems |
| Dead-letter documents | Any older than one working day | Escalate to the partner's owner | Integration team |
| Mappings changed outside the pipeline | Any | Non-conformance (below) | iPaaS owner |

The thresholds come from the review's scenarios and the case's objectives [@erp-assumptions].

## On-call and Handover {#sec-on_call_and_handover}

The store takes orders at any hour, so the order path has an on-call rota from the first live order, on 26 April 2027. Five engineers take one week in five: the three of the integration team, one of whom leads the order team, and two from infrastructure, whom the head of IT assigns in approving this contract. The order team lead owns the rota, and the contractors are the second line [@erp-assumptions].

The contractors leave on 25 June 2027. By 18 June the order team hands the order service, the outbox and the adapter to the integration team (DEL-07). From 25 June the integration team holds the order team's commitments in this contract, its lead owns the rota, and the order team lead returns to that team. If a contractor leaves earlier, the handover moves forward.

# Conformance Checkpoints {#sec-conformance_checkpoints}

| Checkpoint | When | What the board checks |
| :--- | :--- | :--- |
| End of P1 Foundations | Before partner flows | DEL-01, DEL-02 and DEL-08 |
| End of P2 Partner flows | Before online orders | DEL-03; dead-letter path tested |
| Go/no-go for live orders in P3 | 2027-04-16 | The four review conditions; DEL-04 and DEL-06; the on-call rota staffed |
| End of P3 Online orders | 2027-05-28, a week after the parallel period and before the store is announced to every customer | Every difference of the four weeks explained and closed; DEL-05 |
| End of P4 Target | 2027-06-25 | DEL-07; the integration team holds the order team's commitments |
| Six months after P4 | Steady state | Measures within threshold; the yearly exit export planned |

# Governance and Dispensations {#sec-governance_and_dispensations}

A deviation from a principle needs a written dispensation from the architecture review board. The ERP team must agree to any dispensation that touches the rate limit. A dispensation names its end date and the work that closes it.

A non-conformance found at a checkpoint or by a measure is recorded with an owner and a date. If it touches principles 1 to 4, which protect the ERP and the ledger, the next phase does not start until it closes. Other non-conformances may carry over one checkpoint.

| Dispensation | Principle | Reason | Ends | Closing work |
| :--- | :--- | :--- | :--- | :--- |
| DSP-01 | 5 Portable mappings | The two existing payroll mappings stay in the tenant until the pipeline exists | 2027-02-26 | Move them into version control with DEL-02 |

The register is kept with this contract; the board reviews it at every checkpoint.

# Change Process {#sec-change_process}

1. A party proposes the change in writing, with its impact on the ERP and on the partners.
2. The architecture review board decides, after hearing the ERP team.
3. The board publishes the next version of this contract.

# Sign-off {#sec-sign_off}

By signing, the parties confirm the principles, deliverables and conformance requirements above.

<!-- contract-signatures -->
