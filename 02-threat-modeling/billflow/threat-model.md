# BillFlow threat model

<!-- Label unverified assumptions. Reference diagram element IDs and link related entries in the risk register. -->

## System context and scope

BillFlow demonstrates company-associated subscription billing for users who manage plans, invoices and usage. The review evaluates the design objectives needed to keep billing records consistent, accesses attributable and protected data within its intended scope.

| Field | Value |
|---|---|
| Status | Draft — Pending author review |
| Source | [BillFlow `master` at `c848faf33daa97285f57d01b386782adb54757f7`](https://github.com/ampere207/billflow/commit/c848faf33daa97285f57d01b386782adb54757f7) |
| Review date | 2026-12-27 |
| Method | [Portfolio STRIDE methodology](../methodology.md), static source review |
| Context | Educational application with simulated payments and demo webhook logging [S1] |

The reviewed surface includes the dashboard, NextAuth integration, Next.js routes, Supabase clients and SQL schema. Company-linked records and roles are visible in source. The operational isolation guarantees, hosting arrangement and deployment configuration are open questions. Exclusions include runtime testing, real payments, external deployment, third-party delivery, compliance and live infrastructure.

## Architecture and data flow diagrams

- [System architecture](diagrams/architecture.svg) · [Editable Draw.io](diagrams/architecture.drawio)
- [Logical data flow](diagrams/data-flow.svg) · [Editable Draw.io](diagrams/data-flow.drawio)

**Legend.** Entities represent actors, processes represent responsibilities and stores represent persisted records. Arrows show logical direction. Dashed boundaries mark changes in trust or responsibility. Process arrows may aggregate multiple flows in the diagram.

| ID | Source → destination | Purpose and data | Mechanism | Boundary | Evidence |
|---|---|---|---|---|---|
| DF-01 | E-01 → P-02 | Sign-in and session request; identity material | NextAuth route | TB-01 | [S3] |
| DF-02 | P-02 → E-01 | Sign-in outcome and session state | NextAuth response | TB-01 | [S3] |
| DF-03 | E-01 → P-01 | Dashboard navigation; session context | Next.js request | TB-01 | [S2] |
| DF-04 | P-01 → E-01 | Rendered dashboard and billing information | Next.js response | TB-01 | [S1], [S2] |
| DF-05 | E-01 → P-03 | Billing and settings operations; company and resource references | Next.js HTTP routes | TB-01 | [S6], [S9], [S11] |
| DF-06 | P-03 → DS-01 | Subscription lookup and invoice or line-item records | Supabase client calls | TB-02 | [S4], [S6] |
| DF-07 | P-03 → DS-01 | Simulated payment, invoice-state update and event log records | Supabase client calls | TB-02 | [S7] |
| DF-08 | P-03 → DS-01 | Usage record associated with a subscription | Supabase client calls | TB-02 | [S8] |
| DF-09 | P-03 → DS-01 | Integration key record administration | Supabase client calls | TB-02 | [S10] |
| DF-10 | P-02 → DS-01 | Account record lookup during sign-in | Supabase client calls | TB-02 | [S3] |
| DF-11 | DS-01 → P-03 | Query results and write outcomes used in billing processing | Supabase client results | TB-02 | [S6], [S7] |
| DF-12 | P-03 → E-01 | API operation results | Next.js HTTP responses | TB-01 | [S6], [S7], [S8] |
| DF-13 | DS-01 → P-02 | Account lookup results | Supabase client results | TB-02 | [S3] |
| DF-14 | P-01 → P-02 | Session lookup for dashboard navigation | Server-side helper | Within application | [S2], [S12] |
| DF-15 | P-03 → P-02 | Session lookup in reviewed billing handlers | Server-side helper | Within application | [S7], [S12] |

The component inventory below defines the entities used in both diagrams. Directional arrows summarize principal requests and data movement and omit the helper's return values. The diagram shows logical responsibilities. Hosting, transport configuration and network layout remain unconfirmed.

## Assets and data classification

**Design classification.** Public means approved for general release. Internal means intended for project operations. Confidential means limited to authorized recipients. Restricted means credential or session material requiring the tightest handling. Ratings below are proposed needs for confidentiality (C), integrity (I) and availability (A). Accountable roles are pending owner decision.

| ID | Asset and purpose | Classification | C / I / A | Evidence |
|---|---|---|---|---|
| A-01 | Account, role and session information for identity and access | Confidential account data; Restricted session material | High / High / Medium | [S3], [S5] |
| A-02 | Plans, subscriptions, invoices, line items, payment records and usage for billing state | Confidential business data | High / High / Medium | [S5], [S6], [S7], [S8], [S9] |
| A-03 | API key material and integration key records | Restricted material; Confidential metadata | High / High / Medium | [S5], [S10] |
| A-04 | Billing event records for reconstruction and accountability | Internal; Confidential where events include billing data | Medium / High / Medium | [S5], [S7] |
| A-05 | Company billing settings for pricing and payment terms | Confidential business data | Medium / High / Medium | [S5], [S11] |

The schema indicates account data, but the use of real personal information is unconfirmed. Billing records matter to business-state correctness even when the dataset is synthetic.

## External entities, processes and stores

### External entities

| ID | Entity | Responsibility and data | Evidence |
|---|---|---|---|
| E-01 | User and browser | Sign-in, dashboard use and billing requests with account and billing context | [S1], [S2], [S3] |

### Application processes

| ID | Component | Responsibility and data | Evidence |
|---|---|---|---|
| P-01 | Next.js dashboard | Dashboard rendering and session-aware navigation | [S1], [S2] |
| P-02 | NextAuth and session helper | Sign-in route, user lookup and session retrieval | [S3], [S12] |
| P-03 | Next.js billing API | Subscription, invoice, usage, simulated payment, settings and API key operations | [S6], [S7], [S8], [S9], [S10], [S11] |

### Data stores

| ID | Store | Responsibility and data | Evidence |
|---|---|---|---|
| DS-01 | Supabase PostgreSQL | Stores company and user records, plans, subscriptions, invoices, line items, usage, simulated payment records, integration key records, billing settings and webhook event records | [S4], [S5] |

### Documented dependencies

| Dependency | Role | Evidence |
|---|---|---|
| Next.js App Router | Dashboard, authentication and billing route hosting in the application | [S1], [S2], [S6] |
| NextAuth and Supabase adapter | Application authentication and session integration | [S3], [S12] |
| Supabase client and PostgreSQL | Application data access and persistence | [S4], [S5] |

## Trust boundaries

| ID | Components | Basis and expected properties | Data | Enforcement responsibility | Flows and limitations |
|---|---|---|---|---|---|
| TB-01 | E-01 ↔ P-01, P-02, P-03 | Browser-to-application boundary. Authenticate requests and authorize protected actions server-side. | Account, session and billing data | Web application and route handlers | DF-01 through DF-05, DF-12. Transport and deployment rules pending. |
| TB-02 | P-02, P-03 ↔ DS-01 | Application-to-data-service boundary. Keep privileged access scoped to intended operations and preserve record integrity. | Account, billing and integration data | Application data-access layer and database configuration | DF-06 through DF-11, DF-13. Network placement and actual policy effectiveness pending. |

These are logical boundaries. Company membership and role distinctions are proposed authorization policy dimensions within the application and data layer.

## STRIDE review and risk register

The [risk register](risk-register.csv) records design hypotheses. Source references establish components and records. The security objectives and requirements below are proposed.

| STRIDE | Scope and business objective | Requirement | Author question |
|---|---|---|---|
| Spoofing | A-01 / DF-01. Bind billing actions to the right account [S2], [S3]. | R-01 → SR-01 | Which sign-in modes are intended? |
| Tampering | A-02 / DF-06, DF-07. Preserve invoice and simulated-payment state [S5], [S6], [S7]. | R-02 → SR-02, SR-07 | What should happen on retries or partial writes? |
| Repudiation | A-04 / DF-07. Reconstruct actions reliably [S5], [S7]. | R-03 → SR-03 | Which actors, changes and retention periods are required? |
| Information disclosure | A-01, A-03 / DF-04, DF-09. Limit account and integration material to intended recipients [S2], [S5], [S10]. | R-04 → SR-04 | Which fields can be returned or retained? |
| Denial of service | A-02 / DF-06, DF-08. Keep billing and usage functions usable and recoverable [S6], [S8]. | R-05 → SR-05 | What workload and recovery objectives are realistic? |
| Elevation of privilege | A-02, A-03 / DF-05, DF-09. Enforce company, role and resource scope [S5], [S9], [S10], [S11]. | R-06 → SR-06, SR-08 | Which roles may manage billing and integrations? |

Likelihood depends on the intended operating environment, exposure and confirmed controls. Impact depends on approved business scope, data and recovery targets. Both inputs remain **Pending author review** for each record. Once agreed, derive the rating from the shared matrix. For example, Medium likelihood and High impact yield High. No risk ownership or acceptance is implied.

## Security requirements and mitigation decisions

Use the [requirements register](security-requirements.csv) for measurable acceptance criteria and methods. Prioritize resolving identity, company scope and state-transition rules before choosing an implementation. The register also addresses resource bounds, error handling, audit events and privileged server configuration. Requirement status is **Proposed**. Architectural source URLs describe context for each requirement.

## Control verification and residual risk

The [verification plan](control-verification.md) maps CV-01 through CV-08 to the proposed requirements. Source-confirmed architecture and repository documentation describe structure and intent. Verified behavior requires independent runtime or configuration evidence. No checks were executed. Verification remains pending and residual risk remains **Pending owner decision**.

## Assumptions and limitations

The review is pinned to `c848faf33daa97285f57d01b386782adb54757f7`. It covers selected architecture and normal application flows. It does not establish production deployment, operating controls, policy coverage, external webhook delivery, compliance or real payment processing. Provider settings, real datasets, performance targets and CI evidence were not reviewed.

Before approval, confirm the demo-versus-deployment scope, role and company permissions, expected invoice transitions, event coverage and retention, resource and recovery targets, and ownership.

AI assistance was used for architecture documentation, source organization and drafting. Architectural assumptions, risk decisions and verification results require author review.

[S1]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/README.md
[S2]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/dashboard/layout.tsx
[S3]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/auth/%5B...nextauth%5D/route.ts
[S4]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/lib/supabase/server.ts
[S5]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/supabase/schema.sql
[S6]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/generate-invoice/route.ts
[S7]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/pay-invoice/route.ts
[S8]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/record-usage/route.ts
[S9]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/subscriptions/route.ts
[S10]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/api-keys/route.ts
[S11]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/app/api/settings/route.ts
[S12]: https://github.com/ampere207/billflow/blob/c848faf33daa97285f57d01b386782adb54757f7/lib/auth.ts
