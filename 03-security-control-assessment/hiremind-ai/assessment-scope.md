# HireMind AI assessment scope

Review the Next.js web client, FastAPI authentication and candidate/ranking routes, PostgreSQL access, the Redis/Celery work path, local artifacts and CSV export. Use the [existing threat model](../../02-threat-modeling/hiremind-ai/threat-model.md) for architecture and the [privacy review](../../02-threat-modeling/hiremind-ai/privacy-review.md) for lifecycle assumptions.

The [pinned revision](../evidence/source-revisions.md) supplies static implementation evidence. The assessment covers 25 requirements across input validation, authentication, sessions, authorization, tokens, transport, secrets, data protection and errors. The [CIS mapping](cis-controls-mapping.csv) adds dependency and configuration coverage without expanding the ASVS denominator.

Excluded from this draft are Aegis, live infrastructure, real candidate data, production identity and deployment policy verification, an exhaustive ASVS level assessment, unrelated WebSocket and federated identity features, and model fairness or performance evaluation. The worker and data isolation review is limited to design and source references. Runtime coverage is limited to the extracted export handler and controlled stubs.
