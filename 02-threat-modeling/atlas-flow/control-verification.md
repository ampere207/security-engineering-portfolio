# Atlas Flow control verification

<!-- Compare observed results to acceptance criteria. Record the tested revision, evidence reference and whether verification is pending. -->

## Control, requirement and source revision

CV-01 through CV-07 map to the [proposed requirements](security-requirements.csv). Architecture baseline is [`ca82e5c5eee3fa195a031a541c9dee3f607e9edb`](https://github.com/ampere207/atlas-flow/commit/ca82e5c5eee3fa195a031a541c9dee3f607e9edb). Record the actual tested revision with each future result.

## Scope and prerequisites

Use authorized local infrastructure and synthetic workflow, actor, worker, lease and event fixtures. Agree on supported execution paths, handler policy and intended operational guarantees first.

## Expected and observed behavior

The acceptance criteria below describe expected behavior. This source review did not execute any control.

## Verification method and evidence

Use the methods in the requirements register and the [service authorization matrix](service-authorization-matrix.csv). Record test variation, expected and observed state, artifact reference and limitations.

## Status and remaining limitations

All checks are **Pending verification**. Ownership and risk acceptance remain **Pending owner decision**. Use separate evidence for broker permissions, application authorization, container hardening and failure recovery.

| Check ID | Expected behavior | Observed behavior | Status | Evidence |
|---|---|---|---|---|
| CV-01 / SR-01 | Approved synthetic identities can complete their assigned operations. Unknown or expired identities are rejected. | Not observed | Pending verification | Pending test artifact |
| CV-02 / SR-02 | Repeated or outdated fixture results produce one permitted state outcome. Unrelated fixture results do not mutate state. | Not observed | Pending verification | Pending test artifact |
| CV-03 / SR-03 | A reviewer reconstructs a synthetic run from correlated events and persistence records. | Not observed | Pending verification | Pending test artifact |
| CV-04 / SR-04 | Synthetic responses and events contain only approved fields. Transport and storage settings match the approved profile. | Not observed | Pending verification | Pending test artifact |
| CV-05 / SR-05 | Synthetic interruption and restart meet approved recovery rules without exceeding configured retry or capacity budgets. | Not observed | Pending verification | Pending test artifact |
| CV-06 / SR-06 | Approved operations succeed. Out-of-scope fixtures do not dispatch work or modify protected records. | Not observed | Pending verification | Pending test artifact |
| CV-07 / SR-07 | A controlled expiry and reassignment fixture permits only the accepted owner to commit. | Not observed | Pending verification | Pending test artifact |
