# DocForge solutions architecture examples

Seven worked architecture cases from the *Solutions Architecture Handbook*, each
with the documents an architect writes for it, built with
[DocForge](https://github.com/cesarcastrocuba/docforge) and its Architecture
package.

[DocForge's own site](https://cesarcastrocuba.github.io/docforge/) shows one invented sample per document type. This
repository goes further: each case is a whole scenario, from the problem and
its forces to the decisions, the views, the stack of the design and the
documents that record them. DocForge's
[Examples](https://cesarcastrocuba.github.io/docforge/examples.html) page lists
it as the Architecture examples.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), solutions architecture (this site) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

| Case | The problem | Documents |
| --- | --- | --- |
| [Resilient checkout](cases/checkout/case.md) | Take payment from an external provider without losing an acknowledged order or charging twice | SAD with two ADRs, threat model, interface specification, readiness review, deck |
| [Cloud-to-cloud migration](cases/cloud-migration/case.md) | Move a claims service from AWS to Azure workload by workload, with the exit plan DORA requires | Migration plan, ADR, TCO, risk register, deck |
| [Legacy ERP integration](cases/erp-integration/case.md) | Connect an online store and two partners to an ERP that cannot take their load directly | Migration plan, roadmap, architecture review, architecture contract, deck |
| [Multi-region SaaS resilience](cases/multi-region-saas/case.md) | Meet recovery objectives per capability while every tenant's data stays in its home jurisdiction | Reference architecture, BCDR plan, risk register, TCO, deck |
| [Multi-tenant SaaS](cases/multi-tenant-saas/case.md) | Serve about 800 tenants at a measurable margin while about twenty regulated ones keep their own data | Architecture vision, principles, capability map, application portfolio, RFC, deck |
| [Streaming telemetry](cases/telemetry/case.md) | Alert in near real time and keep a replayable history for millions of devices | Technology evaluation, data architecture, low-level design, postmortem, deck |
| [Enterprise knowledge assistant](cases/knowledge-assistant/case.md) | Give claims handlers and underwriters cited answers from two merged estates of documents, only from what each may read, with experts deciding coverage and regulation | Technology evaluation, ADR, data architecture, threat model, readiness review, deck |

Each `case.md` is the client's brief, followed by the answer: the solution step by
step, the trade-offs accepted, what happened next, the views (which C4 levels and
other diagrams, and where they are) and the tech stack of the design. The documents
are listed in the brief, each with its reader and the decision it supports.

## Standards

Every document follows the standard its DocForge profile names, so a type
reads the same way in every case.

| Document type | Standard |
| --- | --- |
| Software architecture document (`sad`) | arc42 9.1, C4 model, ISO/IEC/IEEE 42010:2022 viewpoints annex |
| Architecture decision record (`adr`) | MADR 4.0.0 |
| Request for comments (`rfc`) | IETF RFC structure, PEP 1 lifecycle, RFC 2119 and RFC 8174 |
| Technology evaluation (`tech-eval`) | Multi-criteria decision analysis, ISO/IEC 25010:2023 |
| Total cost of ownership (`tco`) | FinOps Framework cost categories |
| Architecture review (`arch-review`) | SEI ATAM, ISO/IEC/IEEE 42010:2022, ISO/IEC 25010:2023 |
| Architecture vision, principles, contract and roadmap | TOGAF Standard, 10th Edition |
| Reference architecture (`reference-arch`) | TOGAF building blocks, C4 model |
| Capability map (`capability-map`) | BIZBOK Guide, TOGAF |
| Application portfolio (`app-portfolio`) | Gartner TIME model, TOGAF Application Portfolio Catalog |
| Migration plan (`migration-plan`) | AWS 7 Rs migration strategies, TOGAF ADM phase F |
| Data architecture (`data-architecture`) | DAMA-DMBOK, 2nd edition (revised 2024) |
| Low-level design (`lld`) | IEEE Std 1016-2009 |
| Interface specification (`interface-spec`) | ISO/IEC/IEEE 29148, OpenAPI 3.1, AsyncAPI 3.0, RFC 9457 |
| Threat model (`threat-model`) | STRIDE per element, OWASP Threat Modeling Process |
| Risk register (`risk-register`) | ISO 31000:2018 |
| BCDR plan (`bcdr`) | ISO 22301:2019, ISO/TS 22317:2021 |
| Readiness review (`readiness`) | AWS Well-Architected Framework, Google SRE production readiness review |
| Postmortem (`postmortem`) | Google SRE book chapter 15 and appendix D, The Site Reliability Workbook chapter 10 |

## Sources and figures

The cases are derived from Appendix A and chapters 18 and 19 of the *Solutions
Architecture Handbook* by Franz César Castro Cuba, under CC BY-SA 4.0. Six cases
were written from release v6.0.3 and the knowledge assistant from v6.2.0. All seven
were checked again against release v6.14.0 on 29 December 2026, and the citations
point to it. Each `case.md` names the sections it comes from, and every document
cites them.

The dates inside a case belong to its story: a brief, the documents in the order
an architect would write them, and in most cases what happened next. They are not
the dates on which this repository changed.

The handbook gives the method, not every number. A figure it does not give is
listed in the case's `assumptions.yaml`, with why it was chosen and where it is
used, and is marked illustrative in the documents. The handbook also leaves
cloud products open, so each case names one cloud as an illustration: Azure for
checkout and multi-tenant, AWS for multi-region, Google Cloud for telemetry,
AWS to Azure for the migration, and the group's cloud with its managed model service for the knowledge assistant.

## Repository layout

```text
cases/<case>/
  case.md            the case narrative and its source
  assumptions.yaml   every figure the handbook does not give
  <document>/
    draft.md         the DocForge draft
    site.yaml        title, type and summary shown on the site
    data/            CSV or YAML files that generated tables read
resources/
  sources.yaml       the bibliography the documents cite
docforge.lock        the DocForge version that builds the repository
```

## Build

```sh
uv tool install "docforge @ $(sed -n 's/^source = //p' docforge.lock)@$(sed -n 's/^ref = //p' docforge.lock)"
make build    # every document in every format
make check    # validate every document
make site     # the site pages and downloads under site/ (Quarto renders them)
```

Every document is built as DOCX, PDF, Markdown, Quarto and HTML, and decks
also as PPTX. Every diagram is exported as SVG, PNG, PDF, Mermaid and the
DocForge YAML. All of them can be downloaded from the site and from each
release.

## Releasing

A release is a tag `vX.Y.Z`. Push the tag, or start the `Release` workflow by
hand on `main` with the tag as input: when the tag does not exist yet, the
workflow creates it on that commit. Either way it builds every document,
attaches the downloads to the GitHub release and deploys the site.

## Reading on GitHub

The [`read` branch](https://github.com/cesarcastrocuba/docforge-solutions-architecture/tree/read) has every
document as Markdown with its diagrams, so a case can be read on github.com
without the site. Each release replaces it: the `Release` workflow, DocForge's shared release
(`reusable-cases-release.yml`, pinned in `release.yml` and moved by `docforge lock pin`), runs
`docforge site read-edition` on DocForge's Markdown exports and pushes the result. Edit the sources on `main`, never the `read` branch.

## Licence

The documents and diagrams are under CC BY-SA 4.0 (`LICENSE`); the build files
are under MIT (`LICENSE-CODE`). See `NOTICE.md` for attribution and provenance.
