# Security Engineering Portfolio

A practical portfolio for assessing software security, modeling threats, and verifying defensive controls. Each case study connects an engineering decision to evidence at a specific source revision.

## Areas of work

| Module | Scope | Status |
|---|---|---|
| [01-web-application-security](01-web-application-security/README.md) | Web control review and remediation | Planned |
| [02-api-security](02-api-security/README.md) | API inventory, authorization matrix, and verification | Planned |
| [03-threat-modeling](03-threat-modeling/README.md) | BillFlow, HireMind AI, Atlas Flow, and ChangeFlow STRIDE models | Planned |
| [04-secure-development](04-secure-development/README.md) | Aegis and UploadGuard defensive fixes and tests | Planned |
| [05-devsecops](05-devsecops/README.md) | UploadGuard CI, dependency inventory, and release controls | Planned |
| [06-security-operations](06-security-operations/README.md) | Synthetic telemetry, detections, and incident response | Planned |
| [07-ai-security](07-ai-security/README.md) | AgentBound authorization and approval checks | Planned |
| [08-open-source](08-open-source/README.md) | Upstream contribution record | Planned |

## Architecture review projects

| Project | Planned focus |
|---|---|
| [BillFlow](https://github.com/ampere207/billflow) | Subscription billing with simulated payments. Financial data integrity, authorization, accountability and business logic. |
| [HireMind AI](https://github.com/ampere207/HireMind-AI) | Recruitment and AI processing boundaries, candidate data privacy and access control. |
| [Atlas Flow](https://github.com/ampere207/atlas-flow) | Distributed workflow orchestration, service identity, message integrity, worker authorization, isolation and availability. |
| [ChangeFlow](https://github.com/ampere207/ChangeFlow) | Change approvals, RBAC, separation of duties, accountability and governance. |

## Engineering and assessment methodology

Define scope and requirements, document architecture and assumptions, prioritize risks, then trace mitigations through implementation and verification. Source changes and regression tests belong in the original application repositories. Use the [STRIDE methodology](03-threat-modeling/methodology.md) and [templates](templates/README.md) to document the work here.

## Evidence and verification

**Planned** means scope is proposed. **In Progress** means work has started. **Completed** means the intended artifact exists. **Verified** means cited evidence supports the stated result. Label training, simulations, and design hypotheses in the artifact. Link revisions, commits, pull requests, diagrams, reports and CI runs where available. Log supported measurements in the [evidence register](evidence-register.csv).

## Security and privacy

Use synthetic data when possible. Keep raw captures, credentials and working notes local. Review sanitized excerpts for identifiers, secrets and confidential details before publishing. Use an upstream private channel for responsible disclosure.

## Additional training

TryHackMe, PortSwigger and CyLab challenge notes are in the [Security Lab Journal](https://github.com/ampere207/security-lab-journal).
