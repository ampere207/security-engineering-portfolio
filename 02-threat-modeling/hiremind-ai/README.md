# HireMind AI STRIDE and privacy case study

HireMind AI supports candidate discovery and shortlist review. This draft examines candidate intake, background processing, semantic retrieval, ranking, recruiter presentation, and CSV export.

| Field | Value |
|---|---|
| Status | Draft — Pending author review |
| Reviewed revision | [`main` at `38fa36a465d8513e9e156878a59f7f79fc16baeb`](https://github.com/ampere207/HireMind-AI/commit/38fa36a465d8513e9e156878a59f7f79fc16baeb) |
| Review date | 2026-12-27 |
| Method | [Portfolio STRIDE methodology](../methodology.md) and supplementary LINDDUN |
| Evidence | Static source and repository documentation |
| Verification | Pending verification. No runtime controls tested. |

![HireMind AI architecture with recruiter, web app, API, worker, and data stores](diagrams/architecture.svg)

| Deliverable | Link |
|---|---|
| Executive summary | [Product and engineering decisions](executive-summary.md) |
| Threat model | [Architecture, assets, data flows and STRIDE](threat-model.md) |
| Privacy review | [Candidate lifecycle and LINDDUN](privacy-review.md) |
| Architecture | [SVG](diagrams/architecture.svg) · [Draw.io](diagrams/architecture.drawio) |
| Data flow | [SVG](diagrams/data-flow.svg) · [Draw.io](diagrams/data-flow.drawio) |
| Risk register | [Design hypotheses and pending decisions](risk-register.csv) |
| Security requirements | [Proposed controls](security-requirements.csv) |
| Control verification | [Planned checks](control-verification.md) |

Confirm the intended candidate data sources, recruiter access, retention, export handling, model provenance and human review responsibilities before approval. The [application README](https://github.com/ampere207/HireMind-AI/blob/38fa36a465d8513e9e156878a59f7f79fc16baeb/README.md) describes the development context.
