# Security control assessment summary

## HireMind AI

Draft pending author review. The assessment focuses on candidate data, identity, object access, data handling and worker processing. It combines static source inspection with three isolated checks of the CSV export handler.

| Unique applicable ASVS controls | PASS | FAIL | PARTIAL | NOT VERIFIED |
|---:|---:|---:|---:|---:|
| 25 | 0 | 0 | 12 | 13 |

The [assessment summary](evidence/assessment-summary.csv) keeps the eight CIS mappings and three passing handler checks separate from ASVS outcomes. No selected requirement was classified not applicable. Full framework coverage, federated session requirements, WebSockets and production controls beyond the listed scope were not assessed. See the [scope](hiremind-ai/assessment-scope.md) for boundaries.

Backend JWT verification, salted bcrypt, and explicit rank-export ownership and completion checks were observed in source. The isolated export checks exercised scoped authorization and serialization. They do not establish end-to-end authentication, database isolation, spreadsheet safety or retention. The source review also found inconsistent error response construction across selected routes.

Prioritize approving candidate visibility, export and lifecycle policy, then verify ordinary permitted and denied cases through the full API. Assign workload, logging and deployment evidence owners before rating unresolved risks.

## Aegis

Draft pending author review. This assessment covers GitHub OAuth, session and token lifecycle, repository data access, worker boundaries, and optional model context handling.

| Unique applicable ASVS controls | PASS | FAIL | PARTIAL | NOT VERIFIED |
|---:|---:|---:|---:|---:|
| 25 | 0 | 0 | 18 | 7 |

Eight CIS safeguards are separately mapped. Three isolated helper checks passed. The observed controls include OAuth state comparison, session-version checks, repository ownership checks, and encryption on new GitHub token writes. These observations leave broader ASVS obligations pending.

Confirm minimum GitHub scopes, upstream revocation expectations, and approved repository data handling before evaluating end-to-end controls. Review worker budgets and sanitized audit evidence once the operating context is agreed. See the [scope](aegis/assessment-scope.md), [remediation plan](aegis/remediation-plan.md), and [verification record](aegis/control-verification.md).
