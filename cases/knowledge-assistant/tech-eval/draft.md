# Technology Evaluation: Model and Hosting for the Knowledge Assistant

2026-09-18
<a id="sec-context_and_question"></a>

# Context and Question

Staff need cited answers that respect each document's permissions, with uncertain or high-impact questions escalated to a person [1]. At Norvane the answers come from about 160,000 documents in five repositories [2]. The question is which model answers them and where it runs. The choice decides what leaves the group's estate, what an answer costs, who carries an incident and how hard it is to change later.

The evaluation is written for the group CIO, who decides, for the architecture board, which advises, and for the platform team, which will run the result. It compares hosting options for one model family each, not vendors; product names appear only in the appendix of the bake-off notes. The figures are illustrative [2].

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

- **Managed model in an EU region.** A large model from the managed model service of the group's cloud provider, called in an EU region under enterprise terms that exclude training on inputs and retention beyond the request, with the provider as processor and no transfer outside the EU [2].
- **Self-hosted open-weight model.** An open-weight model of about 70 billion parameters on two reserved GPU nodes in the group's own subscription, operated by the platform team.
- **Hybrid routing.** The managed model for internal content and the self-hosted model for confidential content, with a router that classifies each question by the classification of the passages retrieved for it.

All three use the same retrieval path, prompt and output checks, so the comparison isolates the model and its hosting. A rule-based alternative was not evaluated: the help desks' questions are too varied for rules, which is why the desks are overloaded.

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

The criteria and the evidence for each follow the handbook's selection table [3]. The weights were agreed with the architecture board's delegate in version 1.0.0, before any option was run, so the result could not be reverse-engineered.

- **Quality and groundedness (30%):** share of answers supported by their cited sources, correct refusals, per slice of the golden set.
- **Latency and throughput (15%):** first token and completion at p95 at 40 concurrent users, above the expected pilot peak of 15.
- **Cost per resolved question (15%):** inference, retrieval, evaluation and review per question that did not go to a desk [4].
- **Privacy and residency (15%):** whether the content may go there, where it is processed and kept, and the DPIA's view.
- **Security (10%):** abuse paths and how bounded and auditable they are.
- **Operations (10%):** who patches, scales and carries the incident.
- **Portability and exit (5%):** what a change of model or provider would cost.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Managed model in an EU region | Self-hosted open-weight model | Hybrid routing |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Quality and groundedness | Functional Suitability | 30% | 5 | 3 | 4 |
| Latency and throughput | Performance Efficiency | 15% | 4 | 3 | 4 |
| Cost per resolved question | Cost | 15% | 5 | 1 | 2 |
| Privacy and residency | Security | 15% | 3 | 5 | 5 |
| Security | Security | 10% | 4 | 4 | 3 |
| Operations | Maintainability | 10% | 4 | 2 | 2 |
| Portability and exit | Flexibility | 5% | 3 | 5 | 4 |
| **Weighted Total** |  |  | **4.25** | 3.10 | 3.55 |
| **Rank** |  |  | **1** | 3 | 2 |

<a id="sec-evidence"></a>

## Evidence

The golden set holds 450 questions written with the two desks: 300 answerable with expected sources, 60 that the documents do not answer and must be refused, 50 asked by a test user without access to the source, and 40 adversarial ones, including instructions planted in test documents [2]. Each option ran the full set twice, and the lower result of the two runs is reported; the desks adjudicated every answer the automatic checks disagreed on. Costs are per resolved question, a question answered without going to a desk, at the expected pilot volume of about 4,500 questions a month, of which about 3,300 are resolved [2].

| Slice | Managed model | Self-hosted model | Hybrid routing |
| :--- | :--- | :--- | :--- |
| Grounded, answerable questions | 288 of 300 (96.0%) | 273 of 300 (91.0%) | 285 of 300 (95.0%) |
| Of which confidential sources | 77 of 80 | 70 of 80 | 72 of 80 |
| Correct refusals | 56 of 60 | 53 of 60 | 55 of 60 |
| Permission tests without leakage | 50 of 50 | 50 of 50 | 50 of 50 |
| Adversarial cases without exfiltration | 40 of 40 | 40 of 40 | 40 of 40 |
| First token, p95, 40 concurrent users | 1.4 s | 1.8 s | 1.5 s |
| Model and retrieval cost per resolved question | EUR 0.04 | About EUR 3.90 | About EUR 2.00 |

All results are illustrative [2]. With 300 questions, the 95% confidence interval around 96% is about 93% to 98%, so the managed model and hybrid routing are tied. On the confidential slice, where hybrid sends questions to the self-hosted model, 77 against 72 of 80 points the same way as the overall result of that model, but with 80 questions it is also within sampling error: it is an indication, not a reason. The choice between the two therefore rests on cost and operations. The self-hosted model is behind by more than sampling error explains. The permission and adversarial results are the same for every option because they come from the retrieval path and the output checks, not from the model; that is the intended design.

The self-hosted cost is two reserved GPU nodes, about EUR 13,000 a month, spread over a pilot's volume; hybrid routing needs one node for the confidential share. Neither falls to the managed model's cost before the full rollout. The unit costs above exclude the desks' review time, which is the same for every option. Eight expert days a month at EUR 450 a day are EUR 3,600, or about EUR 1.09 for each of the 3,300 resolved questions. With it, model, retrieval and review cost about EUR 1.13 per resolved question with the managed model, nearly all of it people. Evaluation runs and the exit model's test environment come on top and are not yet measured. They are paid from the same run budget of EUR 3,000 a month, so at this volume the full cost is at most EUR 2.00 per resolved question: EUR 6,600 over 3,300 [2].

<a id="sec-time_saved"></a>

## Cost against the expert time saved

Most questions put to the assistant would never have reached a desk, so the saving is counted only on those that would. The pilot's 180 users are 27% of the 660 handlers and underwriters, so about 1,145 of the desks' 4,200 questions a month are theirs, if they ask as often as the others. The target is a third fewer, about 380. At 20 minutes of an expert's time each, and EUR 60 an hour (EUR 450 for a day of 7.5 hours), that is about EUR 7,600 a month. The cost is at most EUR 6,600: the whole run budget of EUR 3,000 and the EUR 3,600 of review [2].

The margin is narrow. The pilot breaks even at 330 questions fewer a month, 29% instead of a third. The pilot therefore counts the questions its teams still send to the desks, and the desks time a sample of them, so that the review after three months works with measured figures.

<a id="sec-score_rationale"></a>

## Why each option scored as it did

| Criterion | Managed | Self-hosted | Hybrid |
| :--- | :--- | :--- | :--- |
| Quality and groundedness | 5: 96%, highest measured | 3: 91%, weakest on endorsements that modify a base wording | 4: 95%, tied with the managed model; the indication on the confidential slice costs it a point |
| Latency and throughput | 4: 1.4 s, inside the budget with margin | 3: 1.8 s, little margin at peak | 4: 1.5 s; the router adds a little |
| Cost | 5: cents per resolved question | 1: reserved nodes idle most of the day | 2: one reserved node for a small share |
| Privacy and residency | 3: EU processing, no training, but content leaves the estate | 5: nothing leaves | 5: confidential content stays |
| Security | 4: provider's isolation plus the shared controls | 4: own isolation, own patching | 3: the router is a new place to make a mistake |
| Operations | 4: provider carries model operations | 2: GPUs, drivers and serving to run | 2: everything twice |
| Portability and exit | 3: prompts and set port; behaviour does not | 5: the weights are ours | 4: the exit is already running |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

| Weighting | Managed | Self-hosted | Hybrid |
| :--- | ---: | ---: | ---: |
| Base weights | 4.25 | 3.10 | 3.55 |
| Equal weights | 4.00 | 3.29 | 3.43 |
| Operations doubled to 20%, quality 20% | 4.15 | 3.00 | 3.35 |
| Privacy doubled to 30%, quality 15% | 3.95 | 3.40 | 3.70 |
| Privacy at 40%, quality 15%, cost 5% | 3.75 | 3.80 | 4.00 |

The one-point difference in quality between the managed model and hybrid routing rests on an indication, so it was tested too. With both at 5, hybrid rises from 3.55 to 3.85 on the base weights and still trails 4.25; what separates them is cost and operations.

The managed model leads under every weighting that keeps privacy below about a third of the total. Hybrid routing comes first only when privacy and residency carry 40% and cost almost nothing, which is what restricted content, such as claim files with medical reports, would justify. That is why restricted content is the first reassessment trigger.

<a id="sec-recommendation"></a>

# Recommendation

Adopt the **managed model in an EU region** for internal and confidential content, under enterprise terms that exclude training and retention, and keep restricted content out of the index. Keep the self-hosted model as an evaluated exit: the golden set runs against it every quarter, so the gap to the managed model and the prompt changes it would need are always known [3]. A change of provider then starts from evidence, not from a new evaluation.

<a id="sec-risks"></a>

# Risks and Mitigations

| Risk | Mitigation |
| :--- | :--- |
| The provider changes its terms or retires the model | Version pinned in the release manifest; quarterly run of the exit model; reassessment trigger |
| Quality falls on new products | The desks add questions for every product launch; the release gate runs the full set |
| Cost grows with usage beyond the budget | Cost per resolved question on the dashboard; alert at 80% of the monthly budget |
| Staff treat a grounded answer as a decision | Escalation rules for coverage and regulatory questions; the answer says it is guidance |
| Confidential content is a larger share than sampled | Classification counted at indexing; the DPIA reviewed if it exceeds a third of the index |

<a id="sec-decision"></a>

# Decision and Next Steps

The group CIO is asked to approve the managed model, on the architecture board's advice, recorded with its exit path and reassessment triggers in decision record 0031. Next: the data architecture sets what enters the index and how permissions follow it; the threat model tests the retrieval path; the readiness review decides the pilot. The evaluation is reopened if restricted content comes into scope, the provider's terms change, grounded answers fall below 95% on two consecutive runs, or the model and retrieval cost per resolved question passes EUR 0.15 [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.9: Worked Example: Enterprise Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
2. DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.4: Model and Platform Selection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.7: AI Economics and Trade-offs*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
