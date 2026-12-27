# Gap analysis

| ID | Area and evidence | Interpretation and impact |
|---|---|---|
| HM-G-01 | Candidate and export scope, HM-ASVS-13 through HM-ASVS-16 | Export ownership was exercised in isolation. Recruiter visibility and field permissions across candidate search, retrieval and nested results still need an approved policy and integration checks. |
| HM-G-02 | Candidate lifecycle, HM-ASVS-20 through HM-ASVS-23 | Source and prior modeling identify multiple stores and derivatives. Effective access, encryption, retention and deletion across systems are unverified. |
| HM-G-03 | Import and ranking budgets, HM-ASVS-05 through HM-ASVS-07 | Typed requests and algorithmic ranking bounds provide partial context. Job admission and worker recovery policies could not be confirmed. |
| HM-G-04 | Error and logging contracts, HM-ASVS-24 and HM-ASVS-25 | The candidate-list handler returns a generic error, while selected ranking paths construct messages from exception text. This is a source-level inconsistency. Actual exception content and deployed log handling were not tested. |

Priority follows verification dependencies. Approve data and access policy first, then exercise the controls and resolve any findings with evidence. The [risk register](risk-register.csv) preserves unresolved ratings and residual risk decisions.
