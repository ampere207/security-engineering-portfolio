# Security control assessment

**Status: In Progress.** This module will assess how HireMind AI and Aegis implement selected application security controls using source evidence and scoped defensive verification.

| Application | Assessment focus |
|---|---|
| [HireMind AI assessment draft](hiremind-ai/README.md) | Candidate data throughout import, storage, ranking, and export. Cover identity, access, retention, API validation, worker processing, and auditability. Start with the [existing threat model and privacy review](../02-threat-modeling/hiremind-ai/README.md). |
| [Aegis](https://github.com/ampere207/aegis) | GitHub OAuth, session and token lifecycle, repository permissions, source confidentiality, background jobs, and third-party data handling. |

Both reviews will also consider data isolation, secrets handling, dependency and configuration security, error handling, and resource limits. Keep application-wide AI security work in the [AI Security module](../05-ai-security/README.md).

## Assessment approach

Pin the reviewed source revision for each application. Select approximately 20–30 applicable OWASP ASVS requirements per application. Map applicable CIS safeguards separately and use the OWASP API Security Top 10 for supplementary context. Record the official framework versions and requirement identifiers when assessment work begins.

Record expected behavior and distinguish design review, source evidence, and runtime evidence. Use authorized local environments and synthetic data for defensive verification. Assign **PASS**, **FAIL**, **PARTIAL**, **NOT APPLICABLE**, or **NOT VERIFIED** only where evidence supports the decision. A documentation claim alone cannot establish PASS.

## Assessment records

- [Methodology](methodology.md), [framework references](framework-references.md), and [executive summary](executive-summary.md).
- The HireMind AI case study is pending author review. Aegis remains planned.
- [Pinned source references](evidence/source-revisions.md) and [assessment counts](evidence/assessment-summary.csv). Use the portfolio [verification template](../templates/control-verification.md) and record measured outcomes in the [evidence register](../evidence-register.csv).
