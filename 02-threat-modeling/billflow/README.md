# BillFlow STRIDE case study

BillFlow is a subscription billing demonstration with a Next.js dashboard and API, NextAuth, and Supabase PostgreSQL. The review focuses on account scope, billing consistency, accountability, and defensive requirements for normal application flows.

| Field | Value |
|---|---|
| Assessment | Draft — Pending author review |
| Source | [BillFlow `master` at `c848faf33daa97285f57d01b386782adb54757f7`](https://github.com/ampere207/billflow/commit/c848faf33daa97285f57d01b386782adb54757f7) |
| Review date | 2026-12-27 |
| Method | [Portfolio STRIDE methodology](../methodology.md), static architecture review |
| Scope | Dashboard, sign-in, billing routes, data access and integration records |
| Verification | Pending verification. No runtime checks were performed. |

![BillFlow architecture showing a browser, Next.js application and Supabase PostgreSQL](diagrams/architecture.svg)

| Deliverable | Artifact |
|---|---|
| Executive summary | [Manager overview](executive-summary.md) |
| Threat model | [Scope, architecture and STRIDE review](threat-model.md) |
| Architecture diagram | [SVG](diagrams/architecture.svg) · [Draw.io](diagrams/architecture.drawio) |
| Data flow diagram | [SVG](diagrams/data-flow.svg) · [Draw.io](diagrams/data-flow.drawio) |
| Risk register | [Design hypotheses and pending decisions](risk-register.csv) |
| Security requirements | [Proposed requirements](security-requirements.csv) |
| Control verification | [Verification plan](control-verification.md) |

Confirm the intended permissions by role, the expected billing outcome after a retry, and the required audit and recovery behavior. Payments are simulated, and production deployment and operational controls are outside the evidence reviewed. See the [pinned application README](https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/README.md) for demo scope.
