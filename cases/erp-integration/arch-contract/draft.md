# Architecture Contract: Distributor Order Integration

*What the integration team and the iPaaS owner commit to*

2026-12-02
<a id="sec-parties"></a>

# Parties

This contract is agreed between four parties of the distributor:

1. **The architecture review board**, which sets the architecture and checks conformance.
2. **The integration team**, which builds and runs the order service, the ERP adapter and the iPaaS partner flows.
3. **The ERP team**, which owns the ERP and its vendor message adapter.
4. **The iPaaS owner**, who runs the licensed integration platform for the whole company and sets its standards.

The contract exists because the review approved the design with conditions, and because the design's protection of the ERP depends on four groups doing their part: a rate limit that the ERP team states and the integration team enforces, on a platform the iPaaS owner runs, checked by the board. Without it, each condition would rest on goodwill.

The dates in this draft are illustrative [1].

This document follows [TOGAF Standard, 10th Edition, architecture governance](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope"></a>

# Scope

The contract covers the order integration described in Appendix A.6 of the handbook [2]:

- the order service with its order store and outbox;
- the ERP adapter, the only component allowed to call the ERP;
- the nightly reconciliation between the order store and the ERP;
- the iPaaS partner flows and their credentials.

It does not cover the ERP itself, which stays the system of record for at least three more years [2].

<a id="sec-architecture_and_principles"></a>

# Architecture and Principles to Comply With

The integration team commits to these principles:

1. **One door to the ERP**: only the ERP adapter calls the ERP, through the vendor message adapter.
2. **Accept first, write later**: the store's orders are accepted into the order store and published through an outbox.
3. **Idempotent writes**: the adapter writes to the ERP using the order identifier, so a redelivery has no second effect.
4. **Agreed rate**: the adapter never exceeds the rate limit agreed with the ERP team, including while draining a backlog.
5. **Portable mappings**: partner mappings live in version control and are promoted through environments; the canonical order contract stays outside the iPaaS.

6. **One identity per flow**: every partner flow has its own credential in the managed credentials store.
7. **Owned differences**: every reconciliation difference has an owner the next morning.

<a id="sec-responsibilities"></a>

## Responsibilities

| Activity | Review board | Integration team | ERP team | iPaaS owner |
| :--- | :--- | :--- | :--- | :--- |
| State and change the rate limit | Informed | Consulted | Accountable | — |
| Enforce the rate limit in the adapter | Informed | Accountable | Consulted | — |
| Build and run partner flows | Informed | Accountable | — | Consulted |
| Run the iPaaS tenant and its promotion pipeline | Informed | Consulted | — | Accountable |
| Issue partner credentials | — | Responsible | — | Accountable |
| Check conformance | Accountable | Responsible | Consulted | Consulted |

<a id="sec-review_conditions"></a>

# Conditions from the Review

The review approved the design on four conditions, which this contract makes binding before online orders go live [1]:

| Condition | Finding | Evidence that closes it | Due |
| :--- | :--- | :--- | :--- |
| The adapter caps its drain rate | AR-01 | A six-hour outage test report within the agreed rate | 2027-03-31 |
| ERP writes are idempotent | AR-02 | A duplicate-delivery test report: one ERP order per identifier | 2027-03-31 |
| Every reconciliation difference has an owner | AR-08 | A signed ownership table by kind of difference | 2027-03-15 |
| Outbox age and drain rate are monitored | AR-09 | An alert fired in test and received by on-call | 2027-03-15 |

<a id="sec-deliverables"></a>

# Deliverables

<a id="tbl-erp-deliverables"></a>**Table 3.** Contract deliverables

| Deliverable | Description | Milestone | Evidence |
| :--- | :--- | :--- | :--- |
| DEL-01 | Rate limit agreed with the ERP team | P1 Foundations | Signed note from the ERP team |
| DEL-02 | Mapping promotion pipeline | P1 Foundations | A mapping promoted from test to production |
| DEL-03 | Partner flows with one identity each | P2 Partner flows | Credential inventory |
| DEL-04 | Order service, outbox and ERP adapter | P3 Online orders | Duplicate and outage test reports |
| DEL-05 | Exit plan export | P4 Target | Exported mappings and interface definitions |

<a id="sec-conformance_requirements"></a>

# Conformance Requirements

Before cut-over, the integration team shows that:

- a duplicate delivery to the adapter leaves one order in the ERP;
- an ERP outage of several hours drains within the agreed rate limit;
- a mapping change reaches production only through the promotion pipeline;
- a malformed partner document reaches the dead-letter path and alerts its owner;
- reconciliation reports every difference with an owner during the parallel period [2].

<a id="sec-measures"></a>

# Measures

The measures run from the first wave and are reported to the board monthly.

| Measure | Threshold | Action when breached | Reported by |
| :--- | :--- | :--- | :--- |
| Outbox age | Older than 15 minutes | Page on-call; incident if older than one hour | Integration team |
| Adapter rate | Above 20 orders per second for any minute | Incident; the ERP team is told the same day | Integration team |
| Reconciliation differences | Any open after one working day | Escalate to the finance director | Integration team |
| Dead-letter documents | Any older than one working day | Escalate to the partner's owner | Integration team |
| Mappings changed outside the pipeline | Any | Non-conformance (below) | iPaaS owner |

The thresholds come from the review's scenarios and the case's objectives [1].

<a id="sec-conformance_checkpoints"></a>

# Conformance Checkpoints

| Checkpoint | When | What the board checks |
| :--- | :--- | :--- |
| End of P1 Foundations | Before partner flows | DEL-01 and DEL-02 |
| End of P2 Partner flows | Before online orders | DEL-03; dead-letter path tested |
| Go/no-go for P3 | 2027-04-16 | The four review conditions; DEL-04 |
| End of the parallel period | Before the order desk moves to exceptions | Reconciliation clean for four weeks |
| Six months after P4 | Steady state | Measures within threshold; DEL-05 |

<a id="sec-governance_and_dispensations"></a>

# Governance and Dispensations

A deviation from a principle needs a written dispensation from the architecture review board. The ERP team must agree to any dispensation that touches the rate limit. A dispensation names its end date and the work that closes it.

A non-conformance found at a checkpoint or by a measure is recorded with an owner and a date. If it touches principles 1 to 4, which protect the ERP and the ledger, the next phase does not start until it closes. Other non-conformances may carry over one checkpoint.

| Dispensation | Principle | Reason | Ends | Closing work |
| :--- | :--- | :--- | :--- | :--- |
| DSP-01 | 5 Portable mappings | The two existing payroll mappings stay in the tenant until the pipeline exists | 2027-02-28 | Move them into version control with DEL-02 |

The register is kept with this contract; the board reviews it at every checkpoint.

<a id="sec-change_process"></a>

# Change Process

1. A party proposes the change in writing, with its impact on the ERP and on the partners.
2. The architecture review board decides, after hearing the ERP team.
3. The board publishes the next version of this contract.

<a id="sec-sign_off"></a>

# Sign-off

By signing, the parties confirm the principles, deliverables and conformance requirements above.

<a id="tbl-contract-signatures"></a>**Table 7.** Architecture contract signatories and approvals

| Signatory | Role / Organization | Date Signed | Status |
| :--- | :--- | :---: | :---: |
| Chair, architecture review board | Architecture review board | 2026-12-02 | Signed |
| Integration team lead | Integration team | 2026-12-02 | Signed |
| ERP team lead | ERP team | 2026-12-02 | Signed |
| iPaaS owner | iPaaS owner | 2026-12-05 | Signed |

# References

1. DocForge solutions architecture examples (2026). *ERP integration case: illustrative assumptions (cases/erp-integration/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Appendix A.6: Legacy ERP integration through an integration platform*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.0.3/manuscript/appendices/appendix-a-worked-architecture-cases.qmd
