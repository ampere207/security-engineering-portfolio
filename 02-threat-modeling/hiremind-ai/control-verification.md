# HireMind AI control verification

<!-- Compare observed results to acceptance criteria. Record the tested revision, evidence reference and whether verification is pending. -->

## Control, requirement and source revision

CV-01 through CV-08 map to the [proposed requirements](security-requirements.csv). Architecture baseline: [`38fa36a465d8513e9e156878a59f7f79fc16baeb`](https://github.com/ampere207/HireMind-AI/commit/38fa36a465d8513e9e156878a59f7f79fc16baeb). Record the actual tested revision for each future execution.

## Scope and prerequisites

Use approved local infrastructure and synthetic candidate and recruiter fixtures. Establish authorization, data purpose, retention, artifact provenance and resource policies before interpreting test results.

## Expected and observed behavior

The table records expected behavior. The source read did not exercise any control.

## Verification method and evidence

Use the methods in the requirements register. Record fixture scope, run or build reference, result and sanitized evidence.

## Status and remaining limitations

All checks are **Pending verification**. Control ownership, rating and acceptance remain pending. CSV exports already in other hands are outside direct application control.

| Check ID | Expected behavior | Observed behavior | Status | Evidence |
|---|---|---|---|---|
| CV-01 / SR-01 | Anonymous and expired synthetic sessions are denied. An authorized account receives its intended response. | Not observed | Pending verification | Pending test artifact |
| CV-02 / SR-02 | A synthetic run records all approved versions. Unapproved or mismatched artifacts are rejected before scoring. | Not observed | Pending verification | Pending test artifact |
| CV-03 / SR-03 | A reviewer can correlate both actions without raw candidate profiles or credentials in logs. | Not observed | Pending verification | Pending test artifact |
| CV-04 / SR-04 | Synthetic response, CSV and log artifacts contain only approved fields. | Not observed | Pending verification | Pending test artifact |
| CV-05 / SR-05 | Boundary cases enforce approved limits. A synthetic interrupted job reaches a documented terminal or recoverable state. | Not observed | Pending verification | Pending test artifact |
| CV-06 / SR-06 | Each permitted fixture succeeds. Denied fixtures return no protected fields and create no task or export. | Not observed | Pending verification | Pending test artifact |
| CV-07 / SR-07 | A synthetic removal updates or invalidates affected stores and records downstream export limitations. | Not observed | Pending verification | Pending test artifact |
| CV-08 / SR-08 | A synthetic shortlist displays its run context and model-generated scoring rationale. A human review decision is recorded separately. | Not observed | Pending verification | Pending test artifact |
