# ChangeFlow STRIDE and IAM governance case study

ChangeFlow governs software configuration items, version history, change requests, approvals and audits within projects. This draft traces role, resource and state decisions across the change lifecycle, including the optional AI drafting boundary.

| Field | Value |
|---|---|
| Status | Draft — Pending author review |
| Reviewed source | [`main` at `5c8470c467bef4d05b2004f14f232ee75049ec6e`](https://github.com/ampere207/ChangeFlow/commit/5c8470c467bef4d05b2004f14f232ee75049ec6e) |
| Review date | 2026-12-27 |
| Method | [Portfolio STRIDE methodology](../methodology.md), IAM governance, RBAC and separation of duties |
| Evidence | Static source and repository documentation |
| Verification | Pending verification. No application tests were run. |

![ChangeFlow architecture with project users, application processes, stores and optional AI provider](diagrams/architecture.svg)

| Deliverable | Artifact |
|---|---|
| Executive summary | [Key decisions](executive-summary.md) |
| Threat model | [Architecture and STRIDE](threat-model.md) |
| IAM governance | [Identity, approvals and oversight](iam-governance-review.md) |
| RBAC | [Project permission matrix](rbac-matrix.csv) |
| Architecture | [SVG](diagrams/architecture.svg) · [Draw.io](diagrams/architecture.drawio) |
| Data flow | [SVG](diagrams/data-flow.svg) · [Draw.io](diagrams/data-flow.drawio) |
| Risk register | [Design hypotheses](risk-register.csv) |
| Requirements | [Proposed control criteria](security-requirements.csv) |
| Control verification | [Planned checks](control-verification.md) |

The model calls for author decisions on combined roles, self-approval, overrides and evidence retention. The [application README](https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/README.md) describes the project and demo context.
