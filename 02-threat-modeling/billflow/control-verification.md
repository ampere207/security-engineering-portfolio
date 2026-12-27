# BillFlow control verification

<!-- Compare observed results to acceptance criteria. Record the tested revision, evidence reference and whether verification is pending. -->

## Control, requirement and source revision

CV-01 through CV-08 cover SR-01 through SR-08 in the [requirements register](security-requirements.csv). The architecture baseline is [`c848faf33daa97285f57d01b386782adb54757f7`](https://github.com/ampere207/billflow/commit/c848faf33daa97285f57d01b386782adb54757f7). A later test run must record its own tested revision.

## Scope and prerequisites

Use an authorized local environment with synthetic organizations, users, invoices, usage and API credentials. Establish the intended login mode, permission matrix, transaction rules and resource limits with the author first.

## Expected and observed behavior

Expected outcomes below are proposed requirements. No runtime behavior was observed in this review.

## Verification method and evidence

Use unit or integration tests, approved configuration evidence and existing CI artifacts where applicable. Record fixture scope, test revision, result, and a sanitized evidence link.

## Status and remaining limitations

All controls are **Pending verification**. Ownership and risk acceptance are **Pending owner decision**. Source structure alone does not establish effectiveness.

| Check ID | Expected behavior | Observed behavior | Status | Evidence |
|---|---|---|---|---|
| CV-01 / SR-01 | Anonymous fixtures receive denial and produce no billing writes. Authorized fixtures complete the intended action. | Not observed | Pending verification | Pending test artifact |
| CV-02 / SR-02 | Repeated processing of the same operation preserves one intended outcome. Injected storage failures preserve a documented consistent state. | Not observed | Pending verification | Pending test artifact |
| CV-03 / SR-03 | A reviewer reconstructs an approved change from a synthetic event without credentials or sensitive payloads. | Not observed | Pending verification | Pending test artifact |
| CV-04 / SR-04 | Fixtures match approved schemas. Any key issuance disclosure is limited to an owner-approved response and omitted from subsequent responses and diagnostics. | Not observed | Pending verification | Pending test artifact |
| CV-05 / SR-05 | Requests outside approved bounds are rejected without creating usage records. A synthetic interruption recovers within approved criteria. | Not observed | Pending verification | Pending test artifact |
| CV-06 / SR-06 | Approved role and resource fixtures pass only permitted actions. Denied cases produce no data changes. | Not observed | Pending verification | Pending test artifact |
| CV-07 / SR-07 | Invalid amount, currency or quantity fixtures produce a bounded error and no writes. Internal exception text stays out of the response. | Not observed | Pending verification | Pending test artifact |
| CV-08 / SR-08 | Build review confirms server-only privileged configuration. Approved issuance and revocation scenarios match the documented lifecycle. | Not observed | Pending verification | Pending test artifact |
