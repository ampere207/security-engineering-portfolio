# Aegis control verification

## Control, requirement and source revision

AG-CV-01 through AG-CV-03 cover parts of AG-ASVS-11, AG-ASVS-12, and AG-ASVS-14. See the [pinned source revision](../evidence/source-revisions.md).

## Scope and prerequisites

Python 3 with synthetic objects and no external dependencies. No live OAuth calls, database, running service, workspace clone or repository content was used.

## Expected and observed behavior

A matching session version resolves to the synthetic user, and a superseded version does not. The fetch helper returns an owned repository and declines differently owned and missing records.

## Verification method and evidence

Read lines 19–48 of `backend/app/api/deps.py` at the pinned revision. Execute the selected functions with postponed annotations, stub model classes, a no-op dependency marker, and an async store whose `get` returns a synthetic row. For session checks, replace decoding with fixed claims for user 7 at session version 2 and compare user records at versions 2 and 3. For ownership, use caller ID 7 and evaluate rows owned by IDs 7 and 9, then a missing row. Capture the HTTP error status using a stub exception.

## Status and remaining limitations

These results cover helper logic with injected claims and records. Real JWT validation, browser cookie handling, provider grant behavior, database queries, route wiring and worker execution were not tested. The full application suite was not run.

| Check ID | Expected behavior | Observed behavior | Status | Evidence |
|---|---|---|---|---|
| AG-CV-01 | Resolve a matching session version and decline a superseded version | Matching user returned. Superseded version returned no user. | PASS at helper scope | Pinned dependency source, lines 19–29 |
| AG-CV-02 | Return a repository owned by the caller | Synthetic repository returned | PASS at helper scope | Pinned dependency source, lines 43–48 |
| AG-CV-03 | Decline differently owned and missing repositories | Both fixtures raised HTTP 404 | PASS at helper scope | Pinned dependency source, lines 43–48 |
