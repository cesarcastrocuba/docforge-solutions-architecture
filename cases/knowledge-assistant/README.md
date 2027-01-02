# Enterprise knowledge assistant

This is the brief the group CIO hands to the solutions architect in September 2026. Requirements
marked *(handbook 19.9)* or similar come from the section of the *Solutions
Architecture Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Client and background

Norvane Insurance Group is the property and casualty insurer of the cloud
migration case: two insurers merged in June 2025, and together they
hold about 1.4 million policies in four countries *(assumed)*. About 400 claims
handlers and 260 underwriters do the work this case is about *(assumed)*. Every day they look up what a
policy wording covers, which underwriting guideline applies, or how a claims
procedure handles an unusual case.

The answers exist, but in two estates. Each legacy insurer kept its own policy
library, its own guidelines and its own intranet, and the integration programme
has merged the identity provider and moved most systems to Azure West Europe,
not the content *(assumed)*.

## 2. Business context and drivers

- **Questions go to a few experts.** The underwriting referral desk and the
  technical claims desk receive about 4,200 questions a month by mail and chat,
  most of them already answered in a document; the median answer takes one
  working day *(assumed)*.
- **The wrong version costs money.** Last year a complaint review found that a
  handler had applied the wording of a product the smaller insurer had withdrawn,
  and the claim was reopened and paid *(assumed)*. A handler searching two
  intranets cannot tell which version applies.
- **Staff already use public chatbots.** A survey found a fifth of handlers had
  pasted internal text into a public assistant; compliance wants a sanctioned
  alternative rather than a ban that is ignored *(assumed)*.
- **Not a decision maker.** The board wants faster, consistent answers, not an
  assistant that decides claims. Uncertain and high-impact questions go to a
  person *(handbook 19.9)*; at Norvane that means the coverage of a specific
  claim, underwriting outside the asker's authority and regulatory
  interpretation *(assumed)*.

## 3. Current state

| Repository | Content | Documents | Classification |
| --- | --- | --- | --- |
| Policy library | Product wordings and endorsements of both legacy insurers, with versions | About 22,000 | Internal |
| Underwriting guidelines | Acceptance rules, referral limits and authority levels | About 8,000 | Confidential |
| Claims procedures | Handling procedures and reserve rules | About 11,000 | Internal |
| Compliance procedures | Conduct, complaints and regulatory procedures | About 3,000 | Confidential |
| Intranet pages | Team pages and frequently asked questions | About 116,000 | Internal |

All figures in the table are assumed. Access comes from about 2,100 groups in the
group's identity provider; about one document in seven has its own permissions
rather than its repository's *(assumed)*. Claim files, medical reports and HR
cases are not in these repositories and are out of scope.

## 4. The problem

Search returns pages, not answers, and it returns both insurers' versions without
saying which is current. An assistant can answer in a sentence with the passage it
relied on, but only if four things hold at once: it uses only documents the asker
may read, it says so when the documents do not answer, it never presents a
coverage decision as settled, and it costs less than the expert time it saves.
A better prompt gives none of the four; the architecture has to *(handbook 19.9, 19.5)*.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Grounded answers | Reviewed answers supported by their cited sources | At least 95% *(handbook 19.9)* |
| Quick enough to use | First token, p95 | Under 2 seconds *(handbook 19.9)* |
| No leakage | Documents shown to a user without permission | Zero *(handbook 19.9)* |
| Fewer expert questions | Questions to the two desks in pilot teams | A third fewer after three months *(assumed)* |
| Known cost | Cost per resolved question, measured | Within the pilot budget *(handbook 19.9; budget assumed)* |
| Worth its cost | Expert time saved in the pilot teams against run and review cost | Saving above cost after three months: about EUR 7,600 against at most EUR 6,600 a month *(assumed)* |

## 6. Scope

**In scope:** the five repositories above; claims handlers and underwriters,
starting with a pilot of 180 users in two countries; cited answers, refusals and
hand-off to the two desks and to compliance; the index, its permissions and its
freshness; evaluation, monitoring and cost.

**Out of scope:** claim files and any other restricted content; deciding claims
or acceptance; actions in the claims or policy systems; customers.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Group CIO (sponsor) | A sanctioned assistant that staff use | Approves the design and the budget; decides on the DPIA for the insurer (A) |
| Heads of claims and underwriting | Faster, consistent answers | Accept the pilot for their teams (A) |
| Underwriting referral desk, technical claims desk | Fewer repeated questions; escalations with context | Answer escalations; own the golden set (R) |
| Chief compliance officer | No regulatory interpretation by a machine | Approves escalation rules (A) |
| Data protection officer | Prompts and logs as personal data | Advises on the DPIA in writing and monitors it (C) |
| Content owners | Current, correct documents | Own their repositories' metadata (R) |
| Security architecture | Permissions, injection, exfiltration | Approves the threat model (A) |
| Architecture board | One defensible choice of model and hosting | Advises the group CIO on it (C) |
| Works councils | Monitoring of staff | Consultation or agreement before launch in each country, as national law requires (C) |

## 8. Requirements

**Functional** *(handbook 19.9)*: a user receives a cited answer or an explicit
refusal; uncertain or high-impact questions go to a human queue with the
conversation attached; every answer shows the version of the document it cites.

**Quality requirements, ranked**

| Rank | Quality | Requirement |
| --- | --- | --- |
| 1 | Confidentiality | No unauthorized document is shown, quoted or summarized *(handbook 19.9)* |
| 2 | Correctness | At least 95% of reviewed answers are grounded *(handbook 19.9)* |
| 3 | Privacy | Confidential content is not used for training; prompts are personal data *(handbook 19.9, 19.5.4)* |
| 4 | Performance | First token under 2 seconds at p95 *(handbook 19.9)* |
| 5 | Cost | Cost per resolved question measured and budgeted *(handbook 19.9)* |
| 6 | Freshness | A document that its owner deletes, or withdraws because it is wrong or superseded, stops being cited within a working day; a policy wording that was once in force stays, with its dates *(assumed)* |

## 9. Constraints

- **Regulatory:** data stays in the EU; a DPIA before launch; works councils
  consulted, or their agreement obtained, as each country's law requires; a
  dated record of which AI and data protection rules apply *(assumed)*.
- **Technical:** the group's identity provider and cloud; no change to the source
  repositories beyond metadata.
- **Organisational:** a team of six engineers and one data scientist; the two
  desks give eight expert days a month to evaluation *(assumed)*.
- **Budget:** a pilot run budget of EUR 3,000 a month for the model, retrieval,
  evaluation runs and the exit model's test environment; the pilot expects about
  4,500 questions a month *(assumed)*.

## 10. Assumptions and open questions

Every assumption is listed in `assumptions.yaml`. Three shape the design most:

- The provider's enterprise terms exclude training on inputs and keep processing
  in the EU.
- The repositories expose permission changes as a feed, so the index can follow
  them within minutes.
- The two desks keep the golden set current as products change.

Open questions for the steering committee:

1. When claim files come into scope, does the assistant stay on a managed model?
2. Who owns an answer that was grounded in a document that was itself wrong?

## 11. What is asked of the architect

| Deliverable | Audience | Decision it supports |
| --- | --- | --- |
| Technology evaluation of models and hosting | Group CIO, advised by the architecture board | Which model and hosting option, on which evidence |
| ADR: model and hosting | Group CIO, advised by the architecture board | The decision, its exit path and the triggers that reopen it |
| Data architecture | Content owners, data protection officer | Which content goes in, how permissions and deletions follow it |
| Threat model | Security architecture | Which threats are controlled, and how that is tested |
| Production readiness review | Steering committee | Whether the pilot may start, and on what conditions |
| Steering deck | Steering committee | Approve the pilot |

| Document or event | Date |
| --- | --- |
| Technology evaluation | 11 September 2026; final 18 September |
| ADR on the model and hosting | 25 September 2026 |
| Data architecture | 2 October 2026; final 9 October |
| Threat model | 16 October 2026; after the first adversarial run, 23 October |
| Readiness review | 27 November 2026 |
| Steering deck | 2 December 2026 |
| DPIA decision; evidence check on the three conditions | 3 and 4 December 2026 |
| Pilot starts with the desks' experts | 7 December 2026 |

## How the documents answer the brief

1. **Choose the model on the workload.** A golden set of 450
   questions written with the two desks scores three options before anyone
   argues for one *(assumed)*. A managed model in an EU region ties hybrid
   routing on quality, and wins on cost and on what the team has to run; a self-hosted
   open-weight model stays evaluated as the exit path *(handbook 19.4)*.
2. **Keep permissions in the retrieval path.** Every chunk carries its document's
   access groups, and retrieval considers only those the asker's groups match.
   Every candidate is then checked against its repository with the asker's
   identity before the prompt is assembled, because content must not reach the
   model unless the asker may read it *(handbook 19.3.5, 19.5)*. The check fails
   closed, and the index follows permission changes from a feed and is
   reconciled nightly.
3. **Keep old wordings, with their dates.** Claims under an old policy still need the
   wording it was sold with, so that wording stays in the index with its product, insurer and
   validity dates. When a question gives no policy date and more than one wording could
   apply, the answer shows them side by side. A document that is wrong, or a guideline or
   procedure that is superseded, is deleted from the index.
4. **Treat content as data.** Retrieved passages are marked as untrusted, the
   model has no tools that act, and the output is checked for citations before
   it is shown *(handbook 19.9)*.
5. **Escalate rather than guess.** A question about the coverage of a specific
   claim, an underwriting decision outside the asker's authority or a regulatory
   interpretation goes to the right desk with the conversation attached.
6. **Launch small, on evidence.** The readiness review checks the golden set,
   the permission tests, the escalation rules, the fallback and the DPIA. The pilot starts with the
   desks' own experts and widens to 180 users in the two countries whose works
   councils have been consulted.

## Trade-offs accepted

- A managed model means content leaves the group's own estate; the design
  accepts it for internal and confidential content and keeps restricted content
  out until the decision is reopened.
- Checking every candidate against its source adds latency to each answer;
  confidentiality ranks above speed.
- Refusing when the documents do not answer frustrates users who want a guess;
  the refusal offers the desk instead.

## What happened next

The three conditions closed in time. On 3 December the group CIO approved the DPIA on
the data protection officer's written advice, and on 4 December the compliance rota was
published and the intranet connector passed its test: when the permission check does not
answer, the document is dropped. The desks' experts started on 7 December.

Their review of the first week read 120 answers. It found 116 grounded and no leak, but
one answer told a handler that a claim was covered. The question had asked about "this
customer's burst pipe" without the word *claim*, and the escalation rule missed it. The
readiness review had warned of this: its test had caught 28 of 30 reworded questions. The
launch plan allows more users only if no answer is presented as a decision, so the 180
pilot users waited from 14 to 17 December. In those three days the rule was corrected and
twelve questions of that kind joined the golden set, which now holds 462 *(assumed)*.

## Views

| View | Diagram | Where |
| --- | --- | --- |
| C4 level 2: containers | The answer service, the index and what they call | Stakeholder deck |
| Data flow | How documents, permissions and questions move | Data architecture |
| Data flow with trust boundaries | What reaches the model, and from where | Threat model |

## Tech stack of the design

| Concern | Choice |
| --- | --- |
| Model | Managed model service of the group's cloud provider, EU region, enterprise terms |
| Exit and fallback | Self-hosted open-weight model, evaluated each quarter; retrieval-only answers |
| Retrieval | Hybrid keyword and vector index with access-group filters and a reranker |
| Identity | The group's identity provider; the asker's groups are read from its directory and passed to retrieval |
| Orchestration | A stateless service in the group's managed containers, with a workload identity |
| Evaluation | Golden set in the pipeline; sampled review of production answers by the desks |

## Provenance

Derived from Sections 19.4 to 19.7 and 19.9 of the *Solutions Architecture
Handbook* by Franz César Castro Cuba, release v6.14.0, under CC BY-SA 4.0. The
handbook gives the method and the requirements, not this scenario: Norvane
Insurance Group, its people and every figure are fictitious and listed in
`assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html)
- *AI systems architecture cases*: [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html)
- *Enterprise architecture cases*: [Governing generative AI in customer service](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/generative-ai/index.html)
- *Data governance cases*: [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html)
- *Data architecture cases*: [Thirty-eight thousand procedures for the store assistant](https://cesarcastrocuba.github.io/docforge-data-architecture/site/procedures-index/index.html)
- *Data engineering cases*: [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html)

## Documents

- [Answer from a managed model in an EU region, with an evaluated exit](adr/0031-managed-model-with-exit/draft.md)
- [Data Architecture: Enterprise Knowledge Assistant](data-architecture/draft.md)
- [Cited answers, only from what you may read](deck/draft.md)
- [Production Readiness Review: Knowledge Assistant Pilot](readiness/draft.md)
- [Technology Evaluation: Model and Hosting for the Knowledge Assistant](tech-eval/draft.md)
- [Threat Model: Enterprise Knowledge Assistant](threat-model/draft.md)

Source: [Solutions Architecture Handbook (release v6.14.0)](https://cesarcastrocuba.github.io/handbook-solutions-architecture/manuscript/chapters/ch19-ai-and-machine-learning-architecture.html), section 19.9.
