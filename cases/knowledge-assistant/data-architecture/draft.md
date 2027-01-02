# Data Architecture: Enterprise Knowledge Assistant

*What enters the index, how permissions and deletions follow it, and what the assistant keeps*

2026-10-09
<a id="sec-scope"></a>

# Scope

This document covers the data of the knowledge assistant: the source documents it may answer from, their permissions, the index derived from them, the conversations, escalations and reviews it creates, and the golden set that evaluates it. The handbook asks for authoritative repositories with owners, rights, classification, freshness and retention, for source ids and versions on every passage, and for edits and deletions to propagate [1]. Claim files, medical reports and HR cases are restricted and out of scope; decision record 0031 reopens the model decision if they come in.

In scope are about 160,000 documents in five repositories, of which about 11,000 are confidential: the underwriting guidelines and the compliance procedures [2].

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Five domains own the data. **Content** stays with the owners of the source repositories: the assistant never becomes a second system of record for a wording or a guideline. **Retrieval** owns the index, a derived store that can be rebuilt from Content at any time. **Conversation** owns what users ask and receive, and the escalations to the desks. **Evaluation** owns the golden set and the reviews, which the two desks curate. **Operations** owns traces. Owners decide what the data means; stewards run it day to day.

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Content | 2 | Content owner of each repository | Identity and access team, Repository administrators |
| Conversation | 2 | Heads of the referral and technical claims desks, Knowledge assistant product owner | Desk leads, Knowledge platform team |
| Evaluation | 2 | Heads of the referral and technical claims desks | Data scientist |
| Operations | 1 | Platform team lead | Platform team |
| Retrieval | 1 | Knowledge assistant product owner | Knowledge platform team |
| **Total** | **8** |  |  |

<a id="sec-conceptual_model"></a>

# Conceptual Model

A **source document** has versions and **document permissions**. Each version is split into **chunks**; a chunk carries its document's id, version, classification, product and validity dates, and the access groups copied from its permissions. A **conversation** holds turns; each answer cites chunks by document id and version. A conversation can raise an **escalation** to a desk, and a sample of answers receives a **review**. **Golden set questions** name the documents that should answer them.

<a id="sec-volumes"></a>

## Volumes

| Store | Holds | Approximate size | Grows with |
| :--- | :--- | :--- | :--- |
| Retrieval index | About 2.4 million chunks with vectors and access groups | About 40 GB | Documents and versions kept |
| Conversation store | 30 days of conversations, pilot of 180 users | Under 5 GB | Users |
| Review store | 12 months of reviewed answers | Under 1 GB | The review sample |
| Evaluation repository | 450 golden questions and every past version | Under 100 MB | Products and rules |

The sizes are illustrative [2]. None is large; the design effort goes into keeping the index correct, not into scale.

<a id="tbl-data-catalog"></a>**Table 3.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Chunk with access groups | Retrieval | Knowledge assistant product owner | Knowledge platform team |
| Conversation | Conversation | Knowledge assistant product owner | Knowledge platform team |
| Document permission | Content | Content owner of each repository | Identity and access team |
| Escalation | Conversation | Heads of the referral and technical claims desks | Desk leads |
| Golden set question | Evaluation | Heads of the referral and technical claims desks | Data scientist |
| Review and feedback | Evaluation | Heads of the referral and technical claims desks | Data scientist |
| Source document | Content | Content owner of each repository | Repository administrators |
| Trace | Operations | Platform team lead | Platform team |

<a id="tbl-data-classification"></a>**Table 4.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Chunk with access groups | Confidential | Retrieval index | Until its document is deleted; or withdrawn as wrong or superseded; past policy wordings stay | Consistency, Timeliness |
| Conversation | Confidential | Conversation store | 30 days | Completeness |
| Document permission | Internal | Source repositories and the identity provider | As set by each repository | Accuracy, Timeliness |
| Escalation | Confidential | Desk queue | As set for desk records | Completeness |
| Golden set question | Confidential | Evaluation repository | Every version kept | Validity, Timeliness |
| Review and feedback | Confidential | Review store | 12 months with the asker pseudonymised | Accuracy |
| Source document | Confidential | The five source repositories | As set by each repository | Validity, Timeliness |
| Trace | Internal | Observability platform | 90 days without message text | Completeness |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

[Figure 1](#fig-data-flow) shows the flows. Ingestion reads documents and permission changes from the repositories and writes chunks with their access groups to the index. The answer service resolves the asker's groups, retrieves candidate chunks whose groups match, checks every candidate's document against its repository with the asker's identity before the prompt is assembled, sends only the passages that pass to the managed model, checks the output, and returns the answer or a refusal. Conversations and escalations are stored; reviewers read a sample.

<a id="fig-data-flow"></a>

![Staff send questions to the answer service, which reads their group membership from the identity provider's directory. The answer service queries the retrieval index with those groups and receives permitted passages, sends the prompt to the managed model and receives a draft answer, checks candidate documents against the source repositories before the prompt, writes the conversation to the conversation store and sends escalations to the expert desks. Ingestion reads documents and permission changes from the repositories and writes chunks with access groups to the index. Review and evaluation reads sampled conversations and sends review tasks to the desks.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Knowledge assistant data flow

Lineage runs from the chunk to the document id and version it came from, and from each answer to the chunks it cited. A reviewer can open the exact version an answer relied on, which is what the complaint review last year could not do [2].

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

Each repository is the master for its documents and their permissions; the identity provider is the master for group membership. The product catalogue is reference data: it maps each policy wording to its product, its legacy insurer and its validity dates, so the index can tell the wording of a product on sale from one no longer sold. Ingestion rejects a document whose product is not in the catalogue, and the content owner is told.

Both legacy insurers' wordings stay in the index, because claims under old policies are still handled under them. The word *withdrawn* covers two events, and they have opposite effects:

| Event | Effect in the index | Who records it |
| :--- | :--- | :--- |
| A product is withdrawn from sale, or a wording is replaced by a new version for new policies | The old wording stays, with the end of its validity set from the product catalogue | Owner of the policy library |
| A document is withdrawn because it is wrong, or a guideline, procedure or page is superseded | Its chunks are deleted within one working day; a corrected or new version is indexed in its place | Owner of the repository |

A wording leaves the index only when its owner deletes it from the policy library, once no claim can arise under it.

The wording that applies is the one in force when the policy was issued or last renewed. If the question gives the product, the insurer and that date, retrieval keeps the wording valid then. If something is missing and more than one wording could apply, the assistant does not choose: the answer shows the candidate wordings side by side, each with its insurer, product and validity dates, and asks for what is missing. The answer always names the product, version and validity it cites. In the golden set, 24 of the 300 answerable questions turn on the version of a wording, and 8 of them give no date; there, an answer that shows a single wording fails [2].

<a id="sec-data_quality"></a>

# Data Quality

| Dimension | Measure | Threshold | Owner |
| :--- | :--- | :--- | :--- |
| Timeliness | Time from a permission change in a repository to the index | 15 minutes at p95 | Knowledge platform team |
| Timeliness | Time from the deletion of a document, or its withdrawal as wrong or superseded, to removal from the index | Within one working day | Knowledge platform team |
| Consistency | Chunks whose access groups differ from their document's in the nightly reconciliation | Zero after the reconciliation run | Knowledge platform team |
| Validity | Policy wordings without product and validity dates | Zero; ingestion rejects them | Content owners |
| Accuracy | Reviewed answers grounded in their citations | At least 95% | Heads of the two desks |

The thresholds are illustrative [2]; the 95% comes from the handbook's requirement [1].

<a id="sec-metadata"></a>

# Metadata

Every chunk carries the document id, version, repository, classification, product, validity dates, language, heading path and access groups. The catalog above records each entity's owner, steward, classification, system of record and retention. The release manifest records the index version together with the model, prompt and golden-set versions, so a change of chunking or embedding is released like a change of model [3].

<a id="sec-security_and_classification"></a>

# Security and Classification

Authorization is enforced at ingestion and at query time, as the handbook recommends for regulated content [4]:

- **In the index.** Every chunk carries the access groups copied from its document's permissions, so retrieval only considers candidates the asker is likely to be allowed to read. Group membership is resolved from the identity provider's directory at each request, not taken from the token, because some staff belong to more groups than a token can carry; the result is cached for five minutes [2].
- **At the source, before the prompt.** The answer service checks each of the top 20 candidates against its repository's permission interface with the asker's identity, and drops any the source refuses, before the prompt is assembled. A permission removed in a repository therefore takes effect at the next question, even before the feed updates the index. Content must not reach the model's context unless the asker may read it, because a filter applied after generation is too late [5].
- **At output.** The answer must cite the passages it uses; a sentence that cites nothing checked is removed, and an answer with no supported sentence becomes a refusal.

If a repository's permission interface does not answer, its candidates are dropped, never passed through: the check fails closed. The index copy of the permissions is an efficiency and a second line, not the authority; the nightly reconciliation compares the two, and any difference is a defect for the knowledge platform team.

Prompts and conversations are personal data of the staff who ask, and sometimes of customers they mention. Before a question leaves the estate, the answer service replaces customer names, policy numbers and claim numbers with placeholders; the passages sent are policy text, not customer records. The DPIA records the purposes, legitimate interest as the basis for processing staff questions, the 30-day retention, the pseudonymised review store and the provider's terms: no training on inputs, no retention beyond the request, processing in the EU, the provider acting as processor with its subprocessors listed [2]. Escalations go only to desk members whose groups include the documents cited.

| Role | Retrieval index | Conversation store | Review store | Evaluation repository |
| :--- | :--- | :--- | :--- | :--- |
| Staff | Through the answer service, own groups only | Own conversations | — | — |
| Desk reviewers | — | Sampled conversations, pseudonymised | Read and write | Read and write |
| Data scientist | — | — | Read | Read and write |
| Knowledge platform team | Administer | Administer, no message text in tooling | — | Read |
| Answer service | Read with the asker's groups; source check with the asker's identity | Write | — | — |

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

| Store | How data leaves it | Checked by |
| :--- | :--- | :--- |
| Retrieval index | Chunks deleted when their document is deleted, or withdrawn as wrong or superseded; a policy wording that was once in force stays ([Master and Reference Data](#sec-master_and_reference_data)); rebuilt from the repositories when chunking changes | Nightly reconciliation against the repositories |
| Conversation store | Deleted after 30 days | Expiry setting; monthly count of conversations past their age |
| Review store | Deleted after 12 months | Quarterly retention review |
| Trace data | Deleted after 90 days; never holds message text | Configuration review |
| Managed model | Nothing kept beyond the request, under the enterprise terms | Terms reviewed each year with the DPIA |

Such a deletion or withdrawal in a repository reaches the index within a working day, and the nightly reconciliation proves it; conversations that cited the deleted document keep only its id and version until they expire. Thirty days is short for a claim, so when an answer informs a claim decision the handler copies the citation, document id and version, into the claim file with one action; the claim file keeps it for as long as claim records are kept [2].

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

Ingestion depends on each repository's change feed for documents and permissions. Two of the five repositories, the claims procedures and the intranet pages, emit permission changes only as a daily export; until their owners enable the feed, their index copy of permissions can be a day old [2]. The source check before the prompt keeps that from becoming a leak; what staff notice is that a document they were just granted may not be found until the next day. The index's schema is versioned; a change of chunking or embedding model rebuilds the index in parallel and switches only after the golden set passes on it.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.9: Worked Example: Enterprise Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
2. DocForge solutions architecture examples (2026). *Knowledge assistant case: illustrative assumptions (cases/knowledge-assistant/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.6: Reliability, Evaluation and Operations*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.5: AI Security, Privacy and Governance*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Solutions Architecture Handbook, Section 19.3: Data and Knowledge Architecture for AI*. https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/v6.14.0/manuscript/chapters/ch19-ai-and-machine-learning-architecture.qmd
