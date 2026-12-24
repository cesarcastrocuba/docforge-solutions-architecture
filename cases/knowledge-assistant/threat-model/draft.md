---
title: "Threat Model: Enterprise Knowledge Assistant"
subtitle: "STRIDE per element with prompt injection, mapped to the OWASP Top 10 for LLM Applications 2026"
doc_type: "threat-model"
system: "Norvane knowledge assistant"
version: "1.1.0"
language: "en"
date: "2026-10-23"
diagram_style: "classic"
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Solutions architect, knowledge assistant"
  reviewers:
    - "Security architecture"
    - "Data protection officer"
    - "Knowledge platform team"
  approvers:
    - "Head of security architecture"
  history:
    - version: "1.0.0"
      date: "2026-10-16"
      author: "Solutions architect, knowledge assistant"
      changes: "Data flow from the data architecture; fifteen threats; mapping to the OWASP Top 10 for LLM Applications 2026"
    - version: "1.1.0"
      date: "2026-10-23"
      author: "Solutions architect, knowledge assistant"
      changes: "Ratings after the first adversarial run; T-04, T-08 and T-11 kept at medium residual with owners; link allowlist added for T-07"
---

# Scope and Assets {#sec-scope_and_assets}

The knowledge assistant answers Norvane staff from five document repositories through a managed model, with the asker's permissions applied in retrieval and checked at the source before any passage reaches the model [@kb-handbook-19-9]. This model covers the path from the question to the answer, the ingestion that keeps the index current, and the stores the assistant creates. It does not cover the repositories' own security, which their owners manage.

The handbook asks that the threat model cover the data flow and action path, not only the endpoint, and that each threat have a control, an owner and a test [@kb-handbook-19-5]. It is written for security architecture, which approves it, and for the knowledge platform team, which owns most mitigations. Likelihood and impact are illustrative ratings for the example [@kb-assumptions].

<!-- standards -->

## Method {#sec-method}

1. Take the data flow of the data architecture and mark what reaches the model and from where (@fig-dfd).
2. Apply STRIDE per element, adding prompt injection as tampering wherever untrusted text reaches the model [@kb-handbook-19-5].
3. Map each threat to the 2026 edition of the OWASP Top 10 for LLM Applications [@kb-owasp-llm-2026].
4. Rate likelihood and impact on three levels; write each mitigation so that a test can show it, most of them as cases of the golden set.
5. Record residual rating, status and owner.

## Assets {#sec-assets}

| Asset | Classification | Why it matters |
| :--- | :--- | :--- |
| Underwriting guidelines and compliance procedures | Confidential | Authority limits and conduct rules; a leak across teams or outside the group harms the business |
| Policy wordings, claims procedures, intranet pages | Internal, integrity-critical | Cited as the rule; a false passage becomes a wrong decision |
| Document permissions | Internal | The only thing that keeps confidential content with its readers |
| Conversations | Confidential (personal data) | Staff questions, sometimes with customers' names |

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the elements. The answer service is the only process that sees both the asker's identity and the content. The dashed frames are the zones on either side of the trust boundaries in @sec-trust_boundaries; the content boundary lies inside the assistant, around each passage in the prompt.

```diagram
type: dataflow
id: fig-dfd
title: "Knowledge assistant data flow"
orientation: portrait
alt: "Staff send questions to the answer service, which reads the asker's group membership from the identity provider's directory, sends passages and the question to the managed model and receives a draft answer, checks candidate documents against the source repositories before the prompt, writes conversations to the conversation store, escalates to the expert desks and queries the retrieval index with the asker's groups. Ingestion reads documents and permission changes from the repositories and writes chunks to the index."
elements:
  - {id: staff, kind: external, label: "Staff", at: [0, 0]}
  - {id: idp, kind: external, label: "Identity provider", at: [0, 1]}
  - {id: model, kind: external, label: "Managed model", at: [0, 2]}
  - {id: conv, kind: store, label: "D2 Conversations", at: [1, 0]}
  - {id: answer, kind: process, label: "1. Answer service", at: [1, 1]}
  - {id: sources, kind: external, label: "Source repositories", at: [3, 1]}
  - {id: desks, kind: external, label: "Expert desks", at: [3, 0]}
  - {id: index, kind: store, label: "D1 Retrieval index", at: [1, 2]}
  - {id: ingest, kind: process, label: "2. Ingestion", at: [2, 2]}
boundaries:
  - {id: b-staff, label: "Staff", contains: [staff]}
  - {id: b-provider, label: "Model provider", contains: [model]}
  - {id: b-assistant, label: "Assistant", contains: [conv, answer, index, ingest]}
  - {id: b-repos, label: "Repositories", contains: [sources]}
relations:
  - {from: staff, to: answer, label: "question"}
  - {from: answer, to: staff, label: "answer or refusal"}
  - {from: idp, to: answer, label: "group membership"}
  - {from: answer, to: model, label: "passages, question"}
  - {from: model, to: answer, label: "draft answer"}
  - {from: answer, to: sources, label: "permission check"}
  - {from: answer, to: conv, label: "conversation"}
  - {from: answer, to: desks, label: "escalation"}
  - {from: answer, to: index, label: "query"}
  - {from: index, to: answer, label: "chunks"}
  - {from: sources, to: ingest, label: "documents, permissions"}
  - {from: ingest, to: index, label: "chunks, groups"}
```

| Data store | Holds | Never holds |
| :--- | :--- | :--- |
| D1 Retrieval index | Chunks with document id, version, classification, validity and access groups | Restricted content; conversations |
| D2 Conversations | Questions, answers, cited ids and versions, for 30 days | Passages beyond what the answer quotes |

The figure leaves out the review store, with pseudonymised answers kept for 12 months, and the evaluation repository. Both are open only to the desks' reviewers and the data scientist by role, as the data architecture sets out; the platform team reads the evaluation repository to run the release gate.

# Trust Boundaries {#sec-trust_boundaries}

- **Staff boundary**, between the user and the answer service: everything typed is untrusted, although the user is an employee.
- **Provider boundary**, between the answer service and the managed model: what crosses it is governed by the enterprise terms; what comes back is untrusted output that the answer service checks before anything is shown [@kb-handbook-19-5].
- **Content boundary**, around every passage retrieved: documents are trusted as the company's rules but treated as data in the prompt, because anyone who can edit a page can place text in it.
- **Repository boundary**, between the assistant and the five repositories: the assistant reads with a read-only workload identity and checks permissions with the asker's identity.

# Threats {#sec-threats}

<!-- threat-table -->

## Mapping to the OWASP Top 10 for LLM Applications 2026 {#sec-owasp-mapping}

| OWASP LLM 2026 | Threats | Main control |
| :--- | :--- | :--- |
| LLM01 Prompt Injection | T-04 | Passages as data; no acting tools; output checks |
| LLM02 Sensitive Information Disclosure | T-02, T-03, T-06, T-12, T-13 | Query-time filter; source check before the prompt; redaction; enterprise terms |
| LLM03 Excessive Agency | None | The assistant has no tools that act |
| LLM04 Supply Chain | T-15 | Pinned version; release gate |
| LLM05 Data and Model Poisoning | T-08 | Owned repositories; citations with version |
| LLM06 Unbounded Consumption | T-09 | Rate limit, quota, budget alert, kill switch |
| LLM07 Misinformation | T-11 | Escalation rules; refusal without a source |
| LLM08 Hidden Context Exposure | T-05 | Nothing secret in the prompt |
| LLM09 Vector and Embedding Weaknesses | T-14 | Hybrid retrieval, reranker, citation-rate alert |
| LLM10 Improper Output Handling | T-07 | Text rendering; link allowlist |

The assistant has no tools that act, so the OWASP Top 10 for Agentic Applications does not apply yet; the first proposal to let it act, for example to open a referral on the asker's behalf, reopens this model [@kb-handbook-19-5].

# Mitigations {#sec-mitigations}

| Control | What it does | Threats | Owner |
| :--- | :--- | :--- | :--- |
| Permissions in retrieval and at the source | Filter on the asker's groups; check every candidate against its repository with the asker's identity before the prompt; fail closed | T-02, T-03, T-13 | Knowledge platform team |
| Index freshness | Permission feed in 15 minutes; nightly reconciliation | T-03 | Knowledge platform team |
| Content handling | Passages marked as data; owned repositories only; text rendering with a link allowlist | T-04, T-07, T-08, T-14 | Knowledge platform team |
| Escalation and refusal | Rules for coverage and regulatory questions; refusal without a source | T-11 | Heads of the two desks; chief compliance officer |
| Provider terms and redaction | No training, no retention beyond the request, EU processing; customer identifiers replaced before the call; pinned version | T-06, T-15 | Group cloud platform lead |
| Abuse limits | Rate limit, quota, budget alert, kill switch | T-09 | Platform team |
| Evidence | Citations with id and version; conversations 30 days | T-10, T-12 | Knowledge assistant product owner |

# Residual Risk {#sec-residual_risk}

The matrix places each threat by its likelihood and impact before mitigation; the Residual column of the threat table in @sec-threats gives what remains.

<!-- risk-matrix -->

| Threat | Why it stays medium | Owner | Decision |
| :--- | :--- | :--- | :--- |
| T-04 indirect injection | Marking passages as data reduces but does not remove the risk; a planted sentence can still change the wording of an answer, though not what the asker may read | Knowledge platform team | Accepted; adversarial cases added for every new repository |
| T-08 false rule cited | Thousands of staff can edit intranet pages; the citation shows the source but cannot prove it right | Content owners | Accepted; intranet pages without an owner excluded |
| T-11 answer taken as a decision | Escalation rules catch known patterns, not every phrasing | Heads of the two desks | Accepted for the pilot; reviewed with the first month's escalations |

# Assumptions {#sec-assumptions}

- The repositories enforce their own permissions correctly; the assistant does not grant access that the source does not.
- The identity provider's directory holds the current group membership. The answer service reads it at each request and caches it for five minutes, so a person removed from a group can still match its chunks for that long; the source check before the prompt decides what they may read [@kb-assumptions].
- The provider honours its enterprise terms; the terms are reviewed each year with the DPIA [@kb-assumptions].

# Validation {#sec-validation}

The golden set's 50 permission tests and 40 adversarial cases run in every release pipeline; any leak blocks the release. The first run on the release-candidate pipeline, before version 1.1.0, produced no data across a permission boundary; in three cases a planted instruction changed the wording of an answer, which is why T-04 keeps a medium residual [@kb-assumptions]. Before the pilot, the escalation rules are tested with coverage, authority and regulatory questions, worded plainly and then reworded (T-11). The readiness review will hold at least one item for every threat above, named by its number.
