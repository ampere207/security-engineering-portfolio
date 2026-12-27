# HireMind AI control verification

## Control, requirement and source revision

HM-CV-01 through HM-CV-03 cover a subset of HM-ASVS-02, HM-ASVS-14, HM-ASVS-15 and HM-ASVS-16. Use the [pinned revision](../evidence/source-revisions.md) for the source baseline.

## Scope and prerequisites

The check used Python 3 and synthetic data only. The source function was extracted from the pinned Git object without importing the application or starting services. The local Python environment had no pytest installation. The full application test suite was not run.

## Expected and observed behavior

A completed run can be exported by its owner. A different actor cannot export it. An incomplete run cannot be exported. The ordinary CSV output should preserve a text field containing a comma and newline and omit fields beyond the four-column projection.

## Verification method and evidence

Read `apps/api/app/routers/rank.py` at the pinned SHA with `git show`. Parse it with Python's `ast` module, select `export_ranking_run_csv`, omit the route decorator, and compile that function only. Use real standard-library `io` and `csv`, a stub repository returning a synthetic run, and stubs for FastAPI dependency markers, HTTP errors and the streaming response. Pass caller IDs directly. For the completed fixture, use a synthetic record with candidate ID, rank, score, a two-line explanation containing a comma, and an extra private marker. Parse the resulting response back with `csv.reader` and compare all fields.

## Status and remaining limitations

The checks below passed at isolated handler scope. HTTP routing, bearer validation, real database lookup, browser sessions, deployed storage, spreadsheet formula handling, and audit delivery remain outside this fixture. Run an authorized synthetic integration suite after agreeing on policy and provisioning an isolated runtime.

| Check ID | Expected behavior | Observed behavior | Status | Evidence |
|---|---|---|---|---|
| HM-CV-01 | Completed owner can export exactly four fields and round-trip commas and newlines | Returned text/csv; header and synthetic row matched; extra field omitted | PASS at handler scope | Pinned rank route, lines 156–198 |
| HM-CV-02 | Different user cannot export the synthetic run | Handler raised 404 | PASS at handler scope | Pinned rank route, lines 166–168 |
| HM-CV-03 | Owner cannot export a pending run | Handler raised 400 | PASS at handler scope | Pinned rank route, lines 170–171 |
