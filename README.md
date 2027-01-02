# Security Engineering Portfolio

Independent security engineering work by Aashrith. I use application source, architecture diagrams, and controlled lab evidence to explain how security controls should work, what the evidence supports, and where verification is still needed.

## Start here

| Work | What you can inspect |
|---|---|
| [4 STRIDE case studies](02-threat-modeling/README.md) | Source-pinned architecture and data flows, trust boundaries, risk registers, and proposed controls. The drafts cover billing integrity, candidate privacy, distributed service permissions, and change approvals. |
| [2 application control assessments](03-security-control-assessment/executive-summary.md) | HireMind AI and Aegis, with 25 scoped OWASP ASVS requirements each and separate CIS safeguard mappings. Six synthetic checks passed at isolated handler or helper scope. Broader control verification remains pending. |
| [Hands-on security journal](01-web-and-api-security/security-lab-journal/README.md) | CyLab and TryHackMe write-ups with observations, root-cause reasoning, and defensive takeaways. |
| [12 DVLLM lab write-ups](05-ai-security/dvllm/lab-index.md) | Author-reported training completions covering prompt injection and account isolation, unsafe output handling, resource budgets, supply chain trust, retrieval access, plugin boundaries, approval for outbound actions, source grounding, and model artifact confidentiality. |

## Architecture case studies

| Application | Security question |
|---|---|
| [BillFlow](02-threat-modeling/billflow/README.md) | How should simulated subscription billing preserve authorization, invoice integrity, and accountability across retries? |
| [HireMind AI](02-threat-modeling/hiremind-ai/README.md) | How should a recruiting system govern access to candidate profiles, embeddings, rankings, and CSV exports? |
| [Atlas Flow](02-threat-modeling/atlas-flow/README.md) | What should each service and worker be allowed to do across HTTP, NATS, and shared stores? |
| [ChangeFlow](02-threat-modeling/changeflow/README.md) | How should project roles, artifact versions, and separation of duties govern approval and audit decisions? |

![BillFlow architecture showing the browser, Next.js application, and Supabase PostgreSQL across logical trust boundaries](02-threat-modeling/billflow/diagrams/architecture.svg)

*BillFlow architecture at the reviewed source revision. The [case study](02-threat-modeling/billflow/README.md) includes the editable diagram and detailed data flows.*

## Portfolio map

| Module | Scope | Status |
|---|---|---|
| [01 · Web and API Security](01-web-and-api-security/README.md) | Web and API controls, training notes, and defensive verification | In Progress |
| [02 · Threat Modeling](02-threat-modeling/README.md) | Source-pinned STRIDE models with privacy, IAM, and service authorization reviews where relevant | In Progress |
| [03 · Security Control Assessment](03-security-control-assessment/README.md) | OWASP ASVS, CIS safeguards, and scoped verification for HireMind AI and Aegis | In Progress |
| [04 · Security Operations](04-security-operations/README.md) | Synthetic telemetry, detection, and incident response | Planned |
| [05 · AI Security](05-ai-security/README.md) | Hosted DVLLM and PortSwigger training, framework mappings, and proposed defenses | In Progress |
| [06 · Open Source](06-open-source/README.md) | Upstream contribution records and maintainer feedback | Planned |

## How to read the evidence

Threat models pin the reviewed source revision and identify the design decisions that still need owner input. Control assessments distinguish source observations from executed checks and document their scope. Training write-ups record reported outcomes and the evidence available for each one. The portfolio uses sanitized artifacts and synthetic fixtures where applicable. [Evidence register](evidence-register.csv)

**Planned** marks scoped work. **In Progress** means work has started. **Completed** marks a finished deliverable or recorded lab completion. **Verified** applies when reproducible evidence supports the stated result. [STRIDE methodology](02-threat-modeling/methodology.md) · [Control assessment methodology](03-security-control-assessment/methodology.md) · [Documentation templates](templates/README.md)
