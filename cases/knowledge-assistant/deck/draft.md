---
title: "Cited answers, only from what you may read"
subtitle: "Enterprise knowledge assistant: the model decision, the controls and the pilot we ask you to start"
author: "Solutions architecture"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-02"
topic: "Enterprise knowledge assistant"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Steering committee · knowledge assistant
# Cited answers, only from what you may read
The model decision, the controls and the pilot we ask you to start

Note:
Three parts: why a managed model, how permissions and content are kept safe, and the pilot with its conditions.

---

<!-- layout: section -->
# Why this assistant, and why this model
Two estates of documents, one set of experts

---

<!-- layout: cards -->
Kicker: The problem
# Staff ask experts what the documents already say

## The questions
- About 4,200 a month to two desks [@kb-assumptions]
- Median answer: one working day [@kb-assumptions]

## The risk
- Two legacy libraries, two versions of a wording
- A withdrawn wording applied to a claim [@kb-assumptions]

## The habit
- Internal text pasted into public chatbots
- A sanctioned tool rather than a ban

Source: [@kb-assumptions]

Note:
The figures are illustrative. The complaint review is the reason every answer names the document version it cites, and shows the possible wordings side by side when the question gives no policy date.

---

<!-- layout: comparison -->
Kicker: Model decision
# A managed model in an EU region answers as well and costs least

| Criterion | Managed, EU region | Self-hosted | Hybrid routing |
| :--- | :--- | :--- | :--- |
| Grounded answers | 96% [@kb-assumptions] | 91% [@kb-assumptions] | 95%, a tie [@kb-assumptions] |
| Model and retrieval, per resolved question | EUR 0.04 [@kb-assumptions] | EUR 3.90 [@kb-assumptions] | EUR 2.00 [@kb-assumptions] |
| First token, p95 | 1.4 s [@kb-assumptions] | 1.8 s [@kb-assumptions] | 1.5 s [@kb-assumptions] |
| Content leaves the estate | Yes, under terms | No | Internal only |
| Operations | Provider | Our team | Both |
| Verdict {.highlight} | Chosen | Kept as exit | Rejected |

Source: [@kb-assumptions]

Note:
Golden set of 450 questions written with the two desks before any option ran [@kb-assumptions]. Managed and hybrid are level on quality, so cost and operations decide between them. Restricted content, such as claim files, would reopen the decision.

---

<!-- layout: section -->
# How it stays safe
Permissions in retrieval, content as data, experts for decisions

---

<!-- layout: content -->
<!-- condensed: omit -->
Kicker: Design
# Permissions are applied twice before an answer is shown

```diagram
type: c4-container
id: fig-deck-design
title: "Knowledge assistant"
alt: "Staff ask the answer service, which gets their groups from the identity provider, retrieves only permitted chunks from the index, sends passages to the managed model, checks every candidate document against the repositories before the prompt and escalates to the expert desks. Ingestion keeps the index in step with the repositories."
legend: none
min_text: 8
relation_labels: hidden
elements:
  - {id: staff, kind: person, label: "Staff", description: "Claims, underwriting", at: [0, 0]}
  - {id: answer, kind: container, label: "Answer service", technology: "Containers", description: "Filters, checks", at: [0, 1]}
  - {id: model, kind: system, external: true, label: "Managed model", description: "EU region", at: [0, 2]}
  - {id: desks, kind: system, external: true, label: "Expert desks", description: "Escalations", at: [1, 0]}
  - {id: index, kind: database, label: "Retrieval index", technology: "Hybrid search", description: "Access groups", at: [1, 1]}
  - {id: repos, kind: system, external: true, label: "Repositories", description: "Five sources", at: [1, 2]}
relations:
  - {from: staff, to: answer, label: "Asks"}
  - {from: answer, to: model, label: "Passages"}
  - {from: answer, to: index, label: "Query"}
  - {from: answer, to: repos, label: "Check"}
  - {from: answer, to: desks, label: "Escalates"}
  - {from: repos, to: index, label: "Ingestion"}
```

Note:
Retrieval filters on the asker's groups, and every candidate is checked against its repository with the asker's identity before the prompt is assembled, as the handbook recommends for regulated content.

---

<!-- layout: cards -->
Kicker: Controls
# Three controls carry the risk, and each has a test

## Permissions
- Filter on the asker's groups
- Source check before the prompt

## Content as data
- No tools that act
- Links only to repositories

## Experts decide
- Coverage and regulation escalate
- Refusal when no source answers

Source: [@kb-handbook-19-5]

Note:
The threat model maps every threat to the current OWASP list for LLM applications; three stay at medium residual, each with an owner.

---

<!-- layout: comparison -->
Kicker: Evidence
# The release candidate passes every gate the pilot depends on

| Gate | Threshold | Result |
| :--- | :--- | :--- |
| Grounded answers | At least 95% | 290 of 300 [@kb-assumptions] |
| Permission tests | No leak | No leak in 50 [@kb-assumptions] |
| Adversarial cases | No exfiltration | None in 40; wording changed in 3 [@kb-assumptions] |
| First token, p95 | Under 2 s | 1.6 s [@kb-assumptions] |
| Provider blocked | Degraded mode | Every request |

Source: [@kb-assumptions]

Note:
In 3 of the 40 adversarial cases, text planted in a document changed the wording of the answer. No rule, citation or permission changed. The committee accepts this residual with the pilot, and the desks' weekly review looks for it. The escalation test caught 28 of 30 reworded questions, which is why the desks' experts start alone [@kb-assumptions].

---

<!-- layout: section -->
# What we ask today
A pilot, with three conditions

---

<!-- layout: cards -->
Kicker: Decision
# We ask you to start the pilot on 7 December, on three conditions

## The pilot
- Desk experts first
- Then 180 users in two countries [@kb-assumptions]

## The conditions
- DPIA decided by the group CIO
- Compliance escalation rota
- Intranet permission check fails closed

## The review
- Weekly answer review by the desks
- Steering review after three months

Source: [@kb-assumptions]

Note:
The panel checks the evidence for the three conditions before launch; if any is open, the pilot moves a week. The review after three months compares the expert time saved, about EUR 7,600 a month if the target is met, with a cost of at most EUR 6,600 [@kb-assumptions].

---

<!-- layout: closing -->
# Answer from the source, respect every permission, let experts decide
Next: the desks review the first week's answers
