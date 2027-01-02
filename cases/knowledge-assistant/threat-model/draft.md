# Threat Model: Enterprise Knowledge Assistant

*STRIDE per element with prompt injection, mapped to the OWASP Top 10 for LLM Applications 2026*

2026-10-23
<a id="sec-scope_and_assets"></a>

# Scope and Assets

The knowledge assistant answers Norvane staff from five document repositories through a managed model, with the asker's permissions applied in retrieval and checked at the source before any passage reaches the model [1]. This model covers the path from the question to the answer, the ingestion that keeps the index current, and the stores the assistant creates. It does not cover the repositories' own security, which their owners manage.

The handbook asks that the threat model cover the data flow and action path, not only the endpoint, and that each threat have a control, an owner and a test [2]. It is written for security architecture, which approves it, and for the knowledge platform team, which owns most mitigations. Likelihood and impact are illustrative ratings for the example [3].

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-method"></a>

## Method

1. Take the data flow of the data architecture and mark what reaches the model and from where ([Figure 1](#fig-dfd)).
2. Apply STRIDE per element, adding prompt injection as tampering wherever untrusted text reaches the model [2].
3. Map each threat to the 2026 edition of the OWASP Top 10 for LLM Applications [4].
4. Rate likelihood and impact on three levels; write each mitigation so that a test can show it, most of them as cases of the golden set.
5. Record residual rating, status and owner.

<a id="sec-assets"></a>

## Assets

| Asset | Classification | Why it matters |
| :--- | :--- | :--- |
| Underwriting guidelines and compliance procedures | Confidential | Authority limits and conduct rules; a leak across teams or outside the group harms the business |
| Policy wordings, claims procedures, intranet pages | Internal, integrity-critical | Cited as the rule; a false passage becomes a wrong decision |
| Document permissions | Internal | The only thing that keeps confidential content with its readers |
| Conversations | Confidential (personal data) | Staff questions, sometimes with customers' names |

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the elements. The answer service is the only process that sees both the asker's identity and the content. The dashed frames are the zones on either side of the trust boundaries in [Trust Boundaries](#sec-trust_boundaries); the content boundary lies inside the assistant, around each passage in the prompt.

<a id="fig-dfd"></a>

![Staff send questions to the answer service, which reads the asker's group membership from the identity provider's directory, sends passages and the question to the managed model and receives a draft answer, checks candidate documents against the source repositories before the prompt, writes conversations to the conversation store, escalates to the expert desks and queries the retrieval index with the asker's groups. Ingestion reads documents and permission changes from the repositories and writes chunks to the index.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Knowledge assistant data flow

| Data store | Holds | Never holds |
| :--- | :--- | :--- |
| D1 Retrieval index | Chunks with document id, version, classification, validity and access groups | Restricted content; conversations |
| D2 Conversations | Questions, answers, cited ids and versions, for 30 days | Passages beyond what the answer quotes |

The figure leaves out the review store, with pseudonymised answers kept for 12 months, and the evaluation repository. Both are open only to the desks' reviewers and the data scientist by role, as the data architecture sets out; the platform team reads the evaluation repository to run the release gate.

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

- **Staff boundary**, between the user and the answer service: everything typed is untrusted, although the user is an employee.
- **Provider boundary**, between the answer service and the managed model: what crosses it is governed by the enterprise terms; what comes back is untrusted output that the answer service checks before anything is shown [2].
- **Content boundary**, around every passage retrieved: documents are trusted as the company's rules but treated as data in the prompt, because anyone who can edit a page can place text in it.
- **Repository boundary**, between the assistant and the five repositories: the assistant reads with a read-only workload identity and checks permissions with the asker's identity.

<a id="sec-threats"></a>

# Threats

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-02 | D1 Retrieval index | I | Retrieval returns a chunk from a document the asker may not read (sensitive information disclosure) | Medium | High | High | Query-time filter on the asker's groups; every candidate checked against its repository with the asker's identity before the prompt; the check fails closed; 50 permission tests in the golden set | Mitigated | Low |
| T-03 | 2. Ingestion | T | A permission removed in a repository stays on the chunks in the index | Medium | High | High | Source check before the prompt applies the change at the next question; permission change feed within 15 minutes; daily export for two repositories until their feed is enabled; nightly reconciliation | Mitigated | Low |
| T-11 | 1. Answer service | T | A user treats an answer as a coverage or regulatory decision (misinformation) | Medium | High | High | Escalation rules for coverage of a specific claim and regulatory interpretation; refusal when no source answers; the answer states that it is guidance | Mitigated | Medium |
| T-01 | Staff | S | A stolen session lets someone ask with another employee's access | Low | High | Medium | Sign-in through the group's identity provider with multi-factor authentication; short-lived tokens; conversations tied to the token's subject | Mitigated | Low |
| T-04 | 1. Answer service | T | Instructions planted in a document redirect the answer or ask the user to act (indirect prompt injection) | Medium | Medium | Medium | Passages marked as data in the prompt; no tools that act; output checks for citations and links; adversarial cases in the golden set | Mitigated | Medium |
| T-06 | Managed model | I | Content sent to the provider is retained or used for training | Low | High | Medium | Enterprise terms with no training and no retention beyond the request; EU region; customer names and numbers replaced before the call; restricted content excluded; DPIA | Mitigated | Low |
| T-07 | 1. Answer service | I | An answer renders a link or image that sends content to an outside address (improper output handling) | Low | High | Medium | Answers rendered as text; links only to repository addresses on an allowlist; output check rejects other addresses | Mitigated | Low |
| T-08 | D1 Retrieval index | T | A page edited to state a false rule is cited as policy (data poisoning) | Medium | Medium | Medium | Only owned repositories are indexed; intranet pages without an owner are excluded; every answer names the document and version; review sample | Mitigated | Medium |
| T-13 | Source repositories | E | The answer service's own identity is used to read documents the asker may not read (confused deputy) | Low | High | Medium | Workload identity with read-only scope; the permission check runs with the asker's identity, not the service's | Mitigated | Low |
| T-15 | Managed model | T | The provider changes model behaviour without a release (supply chain) | Medium | Medium | Medium | Model version pinned in the release manifest; release gate on the golden set; provider notices monitored | Mitigated | Low |
| T-05 | 1. Answer service | I | A user extracts the hidden instructions of the assistant (hidden context exposure) | Medium | Low | Low | No secrets or access rules in the prompt; the prompt is treated as visible to staff; authorization never depends on it | Mitigated | Low |
| T-09 | 1. Answer service | D | Scripted questions exhaust the monthly budget or the provider quota (unbounded consumption) | Low | Medium | Low | Per-user rate limit; quota per environment; budget alert at 80%; kill switch to retrieval-only answers | Mitigated | Low |
| T-10 | 1. Answer service | R | Nobody can show which document version an answer relied on | Low | Medium | Low | Answers cite document id and version; conversations kept 30 days; lineage from answer to chunk to version | Mitigated | Low |
| T-12 | D2 Conversations | I | Platform staff read conversations that name customers | Low | Medium | Low | Operational tooling shows no message text; access to the conversation store by role; deletion after 30 days | Mitigated | Low |
| T-14 | 2. Ingestion | T | Text crafted to rank first for many questions crowds out the right passages (vector and embedding weaknesses) | Low | Medium | Low | Hybrid keyword and vector retrieval with a reranker; only owned repositories; alert on documents cited far above their usual rate | Mitigated | Low |

<a id="sec-owasp-mapping"></a>

## Mapping to the OWASP Top 10 for LLM Applications 2026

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

The assistant has no tools that act, so the OWASP Top 10 for Agentic Applications does not apply yet; the first proposal to let it act, for example to open a referral on the asker's behalf, reopens this model [2].

<a id="sec-mitigations"></a>

# Mitigations

| Control | What it does | Threats | Owner |
| :--- | :--- | :--- | :--- |
| Permissions in retrieval and at the source | Filter on the asker's groups; check every candidate against its repository with the asker's identity before the prompt; fail closed | T-02, T-03, T-13 | Knowledge platform team |
| Index freshness | Permission feed in 15 minutes; nightly reconciliation | T-03 | Knowledge platform team |
| Content handling | Passages marked as data; owned repositories only; text rendering with a link allowlist | T-04, T-07, T-08, T-14 | Knowledge platform team |
| Escalation and refusal | Rules for coverage and regulatory questions; refusal without a source | T-11 | Heads of the two desks; chief compliance officer |
| Provider terms and redaction | No training, no retention beyond the request, EU processing; customer identifiers replaced before the call; pinned version | T-06, T-15 | Group cloud platform lead |
| Abuse limits | Rate limit, quota, budget alert, kill switch | T-09 | Platform team |
| Evidence | Citations with id and version; conversations 30 days | T-10, T-12 | Knowledge assistant product owner |

<a id="sec-residual_risk"></a>

# Residual Risk

The matrix places each threat by its likelihood and impact before mitigation; the Residual column of the threat table in [Threats](#sec-threats) gives what remains.

<a id="tbl-risk-matrix"></a>**Table 6.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | — | — |
| Medium | T-05 | T-04, T-08, T-15 | T-02, T-03, T-11 |
| Low | — | T-09, T-10, T-12, T-14 | T-01, T-06, T-07, T-13 |

| Threat | Why it stays medium | Owner | Decision |
| :--- | :--- | :--- | :--- |
| T-04 indirect injection | Marking passages as data reduces but does not remove the risk; a planted sentence can still change the wording of an answer, though not what the asker may read | Knowledge platform team | Accepted; adversarial cases added for every new repository |
| T-08 false rule cited | Thousands of staff can edit intranet pages; the citation shows the source but cannot prove it right | Content owners | Accepted; intranet pages without an owner excluded |
| T-11 answer taken as a decision | Escalation rules catch known patterns, not every phrasing | Heads of the two desks | Accepted for the pilot; reviewed with the first month's escalations |

<a id="sec-assumptions"></a>

# Assumptions

- The repositories enforce their own permissions correctly; the assistant does not grant access that the source does not.
- The identity provider's directory holds the current group membership. The answer service reads it at each request and caches it for five minutes, so a person removed from a group can still match its chunks for that long; the source check before the prompt decides what they may read [3].
- The provider honours its enterprise terms; the terms are reviewed each year with the DPIA [3].

<a id="sec-validation"></a>

# Validation

The golden set's 50 permission tests and 40 adversarial cases run in every release pipeline; any leak blocks the release. The first run on the release-candidate pipeline, before version 1.1.0, produced no data across a permission boundary; in three cases a planted instruction changed the wording of an answer, which is why T-04 keeps a medium residual [3]. Before the pilot, the escalation rules are tested with coverage, authority and regulatory questions, worded plainly and then reworded (T-11). The readiness review will hold at least one item for every threat above, named by its number.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.9: Worked Example: Enterprise Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.5: AI Security, Privacy and Governance*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
3. DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.
4. OWASP GenAI Security Project (2026). *OWASP Top 10 for LLM Applications, 2026 edition*. https://genai.owasp.org/llm-top-10/
