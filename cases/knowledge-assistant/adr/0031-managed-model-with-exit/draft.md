# Answer from a managed model in an EU region, with an evaluated exit

2026-09-25
<a id="sec-context"></a>

# Context and Problem Statement

Norvane's claims handlers and underwriters will ask an assistant questions about policy wordings, guidelines and procedures, and must receive a cited answer or an explicit refusal, never a document they may not read [1]. Retrieval, permissions and output checks are the same whichever model answers. Which model answers, and where does it run?

The forces:

- **Quality.** The handbook's target is that 95% of reviewed answers are grounded [1]. The technology evaluation measured 96% for the managed model, 95% for hybrid routing and 91% for the self-hosted candidate on the same golden set of 300 answerable questions [2].
- **Privacy.** Prompts and retrieved passages contain internal and confidential content and staff names; restricted content is out of scope for now.
- **Cost.** At pilot volume the managed model costs about EUR 0.04 in model and retrieval per resolved question; the self-hosted model, on two reserved GPU nodes, about EUR 3.90 [2].
- **Dependency.** A managed model's behaviour, price and lifetime are set by the provider; the handbook asks that the fallback and the exit path be preserved [1].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight, as agreed before the evaluation [3]:

- Grounded answers and correct refusals on Norvane's own questions.
- Whether the content may be processed there, under which terms, and the DPIA's view.
- First token under 2 seconds at p95 and a known cost per resolved question.
- Who carries operations and incidents with a team of six engineers.
- What a change of model or provider would cost.

<a id="sec-considered_options"></a>

# Considered Options

- Managed model in an EU region
- Self-hosted open-weight model
- Hybrid routing

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Managed model in an EU region", because it scored highest on the weighted criteria. On groundedness it is level with hybrid routing, within sampling error, and ahead of the self-hosted model; it costs a small fraction of either and leaves the team no production model to run. Its terms exclude training on inputs and keep processing in the EU [2]. Restricted content stays out of the index, and the self-hosted model is kept as an evaluated exit rather than a running second stack.

<a id="sec-consequences"></a>

## Consequences

- Good, because the pilot can start with a quality no other option beat and the lowest cost per resolved question.
- Good, because the provider carries the model's capacity, patching and serving, which a team of six could not staff alongside the retrieval path.
- Bad, because internal and confidential content leaves the group's own estate for each request; the DPIA must accept it under the enterprise terms, and a refusal reopens this record [2].
- Bad, because the provider can change behaviour or retire the version; the pinned version in the release manifest and the release gate catch a change before staff see it [4].
- Neutral, because the exit model costs a quarterly run of the golden set and a small reserved test environment, not a production stack.

<a id="sec-confirmation"></a>

## Confirmation

| Evidence | When | Expected |
| :--- | :--- | :--- |
| Signed enterprise terms: no training, no retention beyond the request, EU processing | Before the readiness review | Signed and filed with the DPIA |
| Golden set on the pinned version | Every release | At least 95% grounded, reported with its interval; no leak in 50 permission tests |
| Golden set on the exit model | Every quarter | Results recorded; gap to the managed model known |
| Cost per resolved question | Monthly | Model and retrieval at most EUR 0.15 per resolved question; the whole run cost within EUR 3,000 a month |

Review triggers: restricted content comes into scope; the provider's terms change; grounded answers fall below 95% on two consecutive release runs; the model and retrieval cost per resolved question passes EUR 0.15 [2].

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Managed model in an EU region

A large model from the managed model service of the group's cloud provider, in an EU region, under enterprise terms.

- Good, because it was the most grounded on the golden set, level with hybrid routing and clearly ahead of the self-hosted model.
- Good, because it costs cents per resolved question at pilot volume.
- Good, because the provider runs the model; the team runs retrieval, permissions and evaluation, where the risk is.
- Bad, because content leaves the estate for each request, so restricted content must stay out.
- Bad, because behaviour can change on the provider's schedule.

## Self-hosted open-weight model

An open-weight model of about 70 billion parameters on two reserved GPU nodes.

- Good, because nothing leaves the group's estate, and the weights cannot be withdrawn.
- Bad, because it was the least grounded, weakest where an endorsement modifies a base wording.
- Bad, because GPUs, drivers, serving and capacity would fall on a team that has not run them.
- Bad, because the reserved nodes make it the most expensive option at pilot volume.

## Hybrid routing

The managed model for internal content, the self-hosted model for confidential content.

- Good, because confidential content would stay in the estate, at an overall quality within sampling error of the managed model.
- Bad, because it costs about EUR 2.00 in model and retrieval per resolved question, fifty times the managed model.
- Bad, because the team would run both stacks and a router whose misclassification would send confidential content to the managed model anyway.
- Bad, because the confidential share of questions in the pilot does not justify the second stack; it is what restricted content would justify.

<a id="sec-more_information"></a>

# More Information

The technology evaluation holds the matrix, the bake-off results per slice and the sensitivity analysis. The data architecture sets what enters the index; the threat model covers the path from retrieval to output, which no model choice removes.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.9: Worked Example: Enterprise Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
2. DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.4: Model and Platform Selection*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.6: Reliability, Evaluation and Operations*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
