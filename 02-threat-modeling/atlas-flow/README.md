# Atlas Flow STRIDE and Zero Trust case study

Atlas Flow coordinates asynchronous workflows across a gateway, application services, a NATS broker and worker processes. This draft traces workflow state, task assignment, results and event history, then sets proposed defensive requirements for each service boundary.

| Field | Value |
|---|---|
| Status | Draft — Pending author review |
| Reviewed source | [`main` at `ca82e5c5eee3fa195a031a541c9dee3f607e9edb`](https://github.com/ampere207/atlas-flow/commit/ca82e5c5eee3fa195a031a541c9dee3f607e9edb) |
| Review date | 2026-12-27 |
| Method | [Portfolio STRIDE methodology](../methodology.md) and supplementary Zero Trust design review |
| Scope | Workflow API, worker coordination, broker messaging, leases and persistence |
| Verification | Pending verification. No runtime controls tested. |

![Atlas Flow service architecture](diagrams/architecture.svg)

| Deliverable | Link |
|---|---|
| Executive summary | [Key decisions](executive-summary.md) |
| Threat model | [Architecture and STRIDE](threat-model.md) |
| Zero Trust review | [Service boundaries and policy decisions](zero-trust-review.md) |
| Authorization matrix | [Proposed service permissions](service-authorization-matrix.csv) |
| Architecture | [SVG](diagrams/architecture.svg) · [Draw.io](diagrams/architecture.drawio) |
| Data flow | [SVG](diagrams/data-flow.svg) · [Draw.io](diagrams/data-flow.drawio) |
| Risk register | [Design hypotheses](risk-register.csv) |
| Requirements | [Acceptance criteria](security-requirements.csv) |
| Verification | [Planned checks](control-verification.md) |

Confirm supported worker paths, service identity, assignment ownership, retry semantics and audit expectations before approval. Source scope is described in the [application README](https://github.com/ampere207/atlas-flow/blob/ca82e5c5eee3fa195a031a541c9dee3f607e9edb/README.md).
