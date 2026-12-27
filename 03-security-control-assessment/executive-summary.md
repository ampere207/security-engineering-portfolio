# Security control assessment summary

## HireMind AI

Draft pending author review. The assessment focuses on candidate data, identity, object access, data handling and worker processing. It combines static source inspection with three isolated checks of the CSV export handler.

| Unique applicable ASVS controls | PASS | FAIL | PARTIAL | NOT VERIFIED |
|---:|---:|---:|---:|---:|
| 25 | 0 | 0 | 12 | 13 |

The [assessment summary](evidence/assessment-summary.csv) keeps the eight CIS mappings and three passing handler checks separate from ASVS outcomes. No selected requirement was classified not applicable. Full framework coverage, federated session requirements, WebSockets and production controls beyond the listed scope were not assessed. See the [scope](hiremind-ai/assessment-scope.md) for boundaries.

Backend JWT verification, salted bcrypt, and explicit rank-export ownership and completion checks were observed in source. The isolated export checks exercised scoped authorization and serialization. They do not establish end-to-end authentication, database isolation, spreadsheet safety or retention. The source review also found inconsistent error response construction across selected routes.

Prioritize approving candidate visibility, export and lifecycle policy, then verify ordinary permitted and denied cases through the full API. Assign workload, logging and deployment evidence owners before rating unresolved risks. Aegis remains planned.
