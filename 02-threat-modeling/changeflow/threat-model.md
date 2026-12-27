# ChangeFlow threat model

<!-- Label unverified assumptions. Reference diagram element IDs and link related entries in the risk register. -->

## System context and scope

ChangeFlow models software configuration management as a project-scoped change process. Members register software configuration items (SCIs), propose changes, record decisions, perform authorized work, and review or audit the result. This static review covers the browser interface, project actions, workflow and IAM, persistence, attachments and optional drafts at [`5c8470c467bef4d05b2004f14f232ee75049ec6e`](https://github.com/ampere207/ChangeFlow/commit/5c8470c467bef4d05b2004f14f232ee75049ec6e) on `main`, reviewed 2026-12-27.

The [portfolio methodology](../methodology.md) governs STRIDE, with a supplementary [IAM governance review](iam-governance-review.md). CampusConnect is documented demonstration data and has a source loading path [S1], [S19]. Production identity, transport, hosting, audit retention and control behavior are outside the evidence. Source observations describe implementation structure. Requirements and policy decisions remain proposed.

## Architecture and data flow diagrams

[Architecture SVG](diagrams/architecture.svg) · [Editable Draw.io](diagrams/architecture.drawio)

[Data flow SVG](diagrams/data-flow.svg) · [Editable Draw.io](diagrams/data-flow.drawio)

Blue represents external entities, purple application processes, and green stored data. Dashed arrows denote the optional external AI exchange. Arrows show the initiating flow or material return. TB identifiers mark logical policy or data-handling boundaries.

| ID | Direction | Purpose | Data | Mechanism | Boundary | Evidence |
|---|---|---|---|---|---|---|
| DF-01 | E-01 → P-01 | Project requests | Session context, change data, attachment operations | HTTPS expected; application HTTP interface | TB-01 | [S1], [S5], [S14] |
| DF-02 | P-01 → E-01 | Project views and responses | Artifact data, approvals, attachment data or status | Application HTTP response | TB-01 | [S1], [S14] |
| DF-03 | P-01 → P-02 | Resolve caller and project context | Session and project identifiers | In-process calls | TB-02 | [S3], [S4], [S5] |
| DF-04 | P-02 → DS-01 | Resolve account and membership | User and project role records | Prisma | TB-03 | [S2], [S4] |
| DF-05 | P-01 → P-03 | Submit project action | Validated action inputs and project scope | Server action | TB-02 | [S5], [S8], [S9], [S10] |
| DF-06 | P-03 → DS-01 | Persist governed state changes | Versions, change decisions, baselines, activity and notifications | Prisma transaction | TB-03 | [S5], [S8], [S10], [S11], [S12] |
| DF-07 | P-03 → DS-02 | Manage artifact attachments | Attachment bytes and storage reference | Local storage adapter | TB-04 | [S13], [S15] |
| DF-08 | DS-02 → P-01 | Serve an attachment through its route | Attachment bytes | Local read via adapter | TB-04 | [S13], [S14] |
| DF-09 | P-01 → P-04 | Request or accept an AI draft | Project context, feature inputs or record reference | Next.js route processing | TB-02 | [S16], [S18], [S20] |
| DF-10 | P-04 → E-02 | Request generated draft when enabled | Feature-specific prompt context | Anthropic SDK | TB-05 | [S17], [S20] |
| DF-11 | E-02 → P-04 | Return draft output | Structured response for validation | Anthropic SDK | TB-05 | [S16], [S17], [S20] |
| DF-12 | P-04 → DS-01 | Persist AI trace records | Input/output, project association and acceptance metadata | Prisma | TB-03 | [S16], [S18] |

A project member submits a change request. The workflow service evaluates allowed state transitions, records a decision and may issue an engineering change order (ECO). Assigned developers work with check-out and check-in, then eligible reviewers and auditors examine the changed items. Version and baseline records represent approved configuration state. The workflow source includes decision branches other than approval, so the sequence is a normal example rather than a mandatory path for every request [S2], [S6], [S7], [S8], [S10], [S11].

## Assets and data classification

Classifications are proposed. Public means approved for general release, Internal means project operations, Confidential means project-scoped access, and Restricted applies to credential or especially sensitive material. C/I/A are proposed confidentiality, integrity and availability needs. Accountable owners remain pending.

| ID | Asset | Business purpose | Classification | C / I / A | Evidence |
|---|---|---|---|---|---|
| A-01 | Accounts, sessions and membership roles | Identify project actors and authorize work | Confidential membership; Restricted credential material | High / High / Medium | [S2], [S3], [S4], [S9] |
| A-02 | SCIs, versions, baselines and attachments | Preserve project configurations and artifacts | Confidential; Restricted when artifact content warrants | High / High / Medium | [S2], [S10], [S11], [S13], [S15] |
| A-03 | Requests, decisions, ECO tasks, locks and reviews | Govern change and implementation state | Confidential | Medium / High / High | [S2], [S7], [S8] |
| A-04 | Audit and activity records | Attribute decisions, overrides and changes | Internal; Confidential when carrying project context | Medium / High / Medium | [S2], [S8], [S9], [S12] |
| A-05 | AI draft prompts, outputs and acceptance trace | Support optional assisted drafting and provenance | Confidential; subject to approved disclosure rules | High / High / Medium | [S16], [S17], [S18], [S20] |

## External entities, processes and stores

### External entities

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| E-01 | Project user and browser | Signs in and interacts with project artifacts and change requests. | [S1], [S4] |
| E-02 | Anthropic API, optional | Processes structured AI draft requests when configured. | [S17], [S20] |

### Application processes

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| P-01 | Next.js UI and endpoints | Renders project views and receives server actions, attachment requests and AI requests. | [S1], [S5], [S14] |
| P-02 | Auth.js and project context | Resolves identities and project membership for authorization decisions. | [S3], [S4], [S6] |
| P-03 | Project actions and change service | Validates, authorizes and persists project changes and related events. | [S5], [S7], [S8], [S9], [S10], [S11] |
| P-04 | Optional AI route and client | Produces structured draft suggestions and records generation or acceptance metadata. | [S16], [S17], [S18], [S20] |

### Data stores

| ID | Component | Responsibility | Evidence |
|---|---|---|---|
| DS-01 | PostgreSQL via Prisma | Stores projects, users, roles, versions, changes, decisions, audits and activity or AI records. | [S2], [S5], [S8], [S12], [S16] |
| DS-02 | Local attachment storage | Stores and reads attachment bytes separately from database metadata. | [S13], [S14], [S15] |

Source and repository documentation identify Next.js, Auth.js, Prisma/PostgreSQL and an optional Anthropic client. Local attachment storage is wired through an adapter. No external source-control integration or cloud file store was assumed [S1], [S2], [S3], [S13], [S17].

## Trust boundaries

| ID | Components | Expected property | Responsible component | Flows |
|---|---|---|---|---|
| TB-01 | Browser ↔ Next.js | Authenticate requests and minimize returned project data | Web routes and server actions | DF-01, DF-02 |
| TB-02 | Web boundary ↔ identity and project services | Resolve current membership, confirm resource scope and authorize transitions | Auth context, project actions and workflow rules | DF-03, DF-05, DF-09 |
| TB-03 | Application services ↔ PostgreSQL | Constrain writes and preserve relationships and activity integrity | Application persistence and database policy | DF-04, DF-06, DF-12 |
| TB-04 | Application ↔ attachment storage | Preserve access checks and restrict direct file access | Attachment actions and download route | DF-07, DF-08 |
| TB-05 | AI module ↔ optional external provider | Limit disclosed context and validate draft output | AI route, feature handler and provider client | DF-10, DF-11 |

TB-02 represents an in-process policy boundary. The model does not assert physically separate services, hosting zones or network isolation.

## STRIDE review and risk register

| STRIDE category | Design objective | Risk and control | Author question |
|---|---|---|---|
| Spoofing | Preserve identity and project context [S3], [S4], [S5] | R-01 / SR-01 | When should changes to membership take effect for existing sessions? |
| Tampering | Preserve approved versions, state and advisory draft semantics [S7], [S8], [S10], [S18] | R-02 / SR-02; R-07 / SR-07 | Which approval states and revisions are authoritative? |
| Repudiation | Attribute approvals, lock overrides and role changes [S8], [S9], [S12] | R-03 / SR-03 | Which events require durable evidence and who may review it? |
| Information disclosure | Limit attachment and provider disclosure [S14], [S16], [S20] | R-04 / SR-04 | Which fields may be sent and retained when AI drafting is enabled? |
| Denial of service | Bound processing and recover delayed changes [S8], [S13], [S17] | R-05 / SR-05 | Which workload and lock recovery expectations apply? |
| Elevation of privilege | Enforce project scope and independent oversight [S5], [S6], [S7], [S9] | R-06 / SR-06 | Which combinations of project roles and duties are acceptable? |

The [risk register](risk-register.csv) contains business-level hypotheses. Likelihood, impact and rating are **Pending author review**. Use the shared Low/Medium/High matrix once intended scope and evidence are agreed. No risk has been accepted.

## Security requirements and mitigation decisions

The [requirements register](security-requirements.csv) defines criteria for identity, version integrity, audit evidence, disclosure, workload bounds, least privilege and AI draft separation. The [RBAC matrix](rbac-matrix.csv) records source-derived decisions that must be verified with role, project, resource and state fixtures. Use [IAM governance](iam-governance-review.md) for role assignment and independent approvals.

## Control verification and residual risk

CV-01 through CV-07 in the [verification plan](control-verification.md) remain pending. Source-level rules and repository tests establish review context. Effective behavior and residual risk require authorized local verification and owner decisions.

## Assumptions and limitations

The reviewed revision is `5c8470c467bef4d05b2004f14f232ee75049ec6e`. No deployment, accounts, artifacts, AI requests or workflow transitions were exercised. Demo configuration, identity lifecycle, audit retention, privileged operating practices and provider data governance remain unverified. The optional provider path is source-supported, while its activation in any environment is unknown.

Before approval, settle reviewer independence for each change stage, acceptable role combinations, administrative override approval, membership removal policy, published-version rules and data permitted in provider requests.

AI assistance was used for architecture documentation, source organization and drafting. Architectural assumptions, risk decisions and verification results require author review.

[S1]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/README.md
[S2]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/prisma/schema.prisma
[S3]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/auth.ts
[S4]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/session.ts
[S5]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/_action.ts
[S6]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/core/permissions.ts
[S7]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/core/workflow.ts
[S8]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/services/change-control.ts
[S9]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/members.ts
[S10]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/scis.ts
[S11]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/baselines.ts
[S12]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/activity.ts
[S13]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/storage/index.ts
[S14]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/app/api/files/%5Bid%5D/route.ts
[S15]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/attachments.ts
[S16]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/ai/route.ts
[S17]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/ai/client.ts
[S18]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/app/api/ai/accept/route.ts
[S19]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/lib/actions/demo.ts
[S20]: https://github.com/ampere207/ChangeFlow/blob/5c8470c467bef4d05b2004f14f232ee75049ec6e/app/api/ai/evaluation-draft/route.ts
