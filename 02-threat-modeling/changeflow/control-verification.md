# ChangeFlow control verification

<!-- Compare observed results to acceptance criteria. Record the tested revision, evidence reference and whether verification is pending. -->

## Control, requirement and source revision

CV-01 through CV-07 map to the [requirements register](security-requirements.csv). Architecture baseline: [`5c8470c467bef4d05b2004f14f232ee75049ec6e`](https://github.com/ampere207/ChangeFlow/commit/5c8470c467bef4d05b2004f14f232ee75049ec6e). Record the actual tested revision for each future result.

## Scope and prerequisites

Use authorized local fixtures with synthetic projects, identities, roles, versions, decisions and attachments. Mock the optional AI provider. Confirm the intended approval independence and membership policies first.

## Expected and observed behavior

Acceptance criteria describe future tests. This source review established no runtime outcomes.

## Verification method and evidence

Use the tests in the requirements register and the [RBAC matrix](rbac-matrix.csv). Record both positive and negative decisions, resulting state and sanitized evidence.

## Status and remaining limitations

All checks are **Pending verification**. Author decisions and residual risk acceptance remain pending. The presence of source tests does not establish a passing run.

| Check ID | Expected behavior | Observed behavior | Status | Evidence |
|---|---|---|---|---|
| CV-01 / SR-01 | Synthetic anonymous or removed users receive a denial and no protected state mutation. Eligible users receive the intended result. | Not observed | Pending verification | Pending test artifact |
| CV-02 / SR-02 | In a synthetic competing checkout or stale approval fixture, only a valid transition persists and prior approved versions remain unchanged. | Not observed | Pending verification | Pending test artifact |
| CV-03 / SR-03 | A reviewer reconstructs synthetic events by change and version identifiers without exposing sensitive content. | Not observed | Pending verification | Pending test artifact |
| CV-04 / SR-04 | Synthetic cross-project requests disclose no attachment bytes. AI requests and stored traces match approved fields and remain disabled in the disabled fixture. | Not observed | Pending verification | Pending test artifact |
| CV-05 / SR-05 | Boundary fixtures enforce documented limits and a controlled abandoned-lock case recovers through a permitted, recorded action. | Not observed | Pending verification | Pending test artifact |
| CV-06 / SR-06 | Same-project permitted fixtures succeed; foreign-project, self-review and self-audit fixtures produce no state change. Author-approved self-approval policy is covered separately. | Not observed | Pending verification | Pending test artifact |
| CV-07 / SR-07 | Generation and trace acceptance leave governed states unchanged. Applying a suggestion through a normal action follows the approved role and state checks. | Not observed | Pending verification | Pending test artifact |
