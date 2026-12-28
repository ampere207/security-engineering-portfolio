# Gap analysis

| ID | Area and evidence | Open decision or limitation |
|---|---|---|
| AG-G-01 | OAuth scope and resource access, AG-ASVS-13–15 and AG-ASVS-19 | The OAuth request includes repository and organization scopes. Their necessity is pending owner approval. The ownership fixture covers a helper, while provider revocation, route coverage, and queued work still need integration evidence. |
| AG-G-02 | Session and provider-token lifecycle, AG-ASVS-06 and AG-ASVS-10–12 and AG-ASVS-21 | Logout updates session version and removes local token records. The token store supports opportunistic encryption for older records. Upstream grant revocation, legacy conversion coverage, key rotation, and effective cookie behavior were not verified. |
| AG-G-03 | Confidential source and derived artifacts, AG-ASVS-20 and AG-ASVS-22–23 | The PR path can include diff excerpts in optional model context. Provider field policy and cleanup across repository copies, results, and derived stores remain open. |
| AG-G-04 | Worker bounds and public diagnostics, AG-ASVS-04–05 and AG-ASVS-24–25 | Size and timeout checks cover selected operations. Worker isolation, admission budgets and recovery remain unverified. The import route derives a public upstream error message from an exception, so the public error contract needs review. |

The register treats these as scoped assurance gaps or design hypotheses. No confirmed deployment exposure or exploitation was established. Likelihood, impact and residual risk require owner review. See the [risk register](risk-register.csv).
