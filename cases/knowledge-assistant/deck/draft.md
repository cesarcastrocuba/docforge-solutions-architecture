# Cited answers, only from what you may read

*Enterprise knowledge assistant: the model decision, the controls and the pilot we ask you to start*

Solutions architecture · 2026-12-02
# Cited answers, only from what you may read

<sub>STEERING COMMITTEE · KNOWLEDGE ASSISTANT</sub>

The model decision, the controls and the pilot we ask you to start

<details>
<summary>Speaker notes</summary>

Three parts: why a managed model, how permissions and content are kept safe, and the pilot with its conditions.

</details>

## Why this assistant, and why this model

Two estates of documents, one set of experts

<sub>THE PROBLEM</sub>

## Staff ask experts what the documents already say

### The questions

- About 4,200 a month to two desks
- Median answer: one working day

### The risk

- Two legacy libraries, two versions of a wording
- A withdrawn wording applied to a claim

### The habit

- Internal text pasted into public chatbots
- A sanctioned tool rather than a ban

Source: DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The figures are illustrative. The complaint review is the reason every answer names the document version it cites, and shows the possible wordings side by side when the question gives no policy date.

</details>

<sub>MODEL DECISION</sub>

## A managed model in an EU region answers as well and costs least

| Criterion | Managed, EU region | Self-hosted | Hybrid routing |
|:--- |:--- |:--- |:--- |
| Grounded answers | 96% | 91% | 95%, a tie |
| Model and retrieval, per resolved question | EUR 0.04 | EUR 3.90 | EUR 2.00 |
| First token, p95 | 1.4 s | 1.8 s | 1.5 s |
| Content leaves the estate | Yes, under terms | No | Internal only |
| Operations | Provider | Our team | Both |
| Verdict | Chosen | Kept as exit | Rejected |

Source: DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Golden set of 450 questions written with the two desks before any option ran. Managed and hybrid are level on quality, so cost and operations decide between them. Restricted content, such as claim files, would reopen the decision.

</details>

## How it stays safe

Permissions in retrieval, content as data, experts for decisions

<sub>DESIGN</sub>

## Permissions are applied twice before an answer is shown

<a id="fig-deck-design"></a>

![Staff ask the answer service, which gets their groups from the identity provider, retrieves only permitted chunks from the index, sends passages to the managed model, checks every candidate document against the repositories before the prompt and escalates to the expert desks. Ingestion keeps the index in step with the repositories.](draft_files/diagram-1.svg)

Figure 1. Container diagram: Knowledge assistant

<details>
<summary>Speaker notes</summary>

Retrieval filters on the asker's groups, and every candidate is checked against its repository with the asker's identity before the prompt is assembled, as the handbook recommends for regulated content.

</details>

<sub>CONTROLS</sub>

## Three controls carry the risk, and each has a test

### Permissions

- Filter on the asker's groups
- Source check before the prompt

### Content as data

- No tools that act
- Links only to repositories

### Experts decide

- Coverage and regulation escalate
- Refusal when no source answers

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.5: AI Security, Privacy and Governance*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd

<details>
<summary>Speaker notes</summary>

The threat model maps every threat to the current OWASP list for LLM applications; three stay at medium residual, each with an owner.

</details>

<sub>EVIDENCE</sub>

## The release candidate passes every gate the pilot depends on

| Gate | Threshold | Result |
|:--- |:--- |:--- |
| Grounded answers | At least 95% | 290 of 300 |
| Permission tests | No leak | No leak in 50 |
| Adversarial cases | No exfiltration | None in 40; wording changed in 3 |
| First token, p95 | Under 2 s | 1.6 s |
| Provider blocked | Degraded mode | Every request |

Source: DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

In 3 of the 40 adversarial cases, text planted in a document changed the wording of the answer. No rule, citation or permission changed. The committee accepts this residual with the pilot, and the desks' weekly review looks for it. The escalation test caught 28 of 30 reworded questions, which is why the desks' experts start alone.

</details>

## What we ask today

A pilot, with three conditions

<sub>DECISION</sub>

## We ask you to start the pilot on 7 December, on three conditions

### The pilot

- Desk experts first
- Then 180 users in two countries

### The conditions

- DPIA decided by the group CIO
- Compliance escalation rota
- Intranet permission check fails closed

### The review

- Weekly answer review by the desks
- Steering review after three months

Source: DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The panel checks the evidence for the three conditions before launch; if any is open, the pilot moves a week. The review after three months compares the expert time saved, about EUR 7,600 a month if the target is met, with a cost of at most EUR 6,600.

</details>

## Answer from the source, respect every permission, let experts decide

Next: the desks review the first week's answers
