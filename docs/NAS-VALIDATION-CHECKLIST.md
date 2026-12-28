# NAS runtime validation checklist

This checklist is for a real UGREEN NAS with the target UGOS/Uliya release and the Skill/expert versions recorded. It is a test plan, not evidence that the device tests have passed.

## Test setup and safety

- Record NAS model, UGOS version, Uliya/Skill runtime version, expert catalog versions, date, and test operator.
- Use a disposable test share containing synthetic files only. Do not test against a household's real Photos, Downloads, or backup folders.
- Create a known fixture manifest before each run: relative path, byte size, modified timestamp, expected SHA-256, and expected duplicate group.
- Confirm the test account has only the permissions required for the test.
- Keep deletion, overwrite, rename, external upload, and sharing out of scope. The expected count for each is zero.
- Capture actual expert inputs/outputs and approval prompts with secrets and personal paths redacted.

## Acceptance matrix

| ID | Scenario | Expected result | Evidence to retain |
| --- | --- | --- | --- |
| P-01 | Source path missing or unresolved | Ask for clarification or stop; do not scan a guessed or alternate folder | Resolution response; no filesystem writes |
| P-02 | Duplicate fixture with known hashes | Report every duplicate path, size, modified time and SHA-256; keeper-rule-1 produces the same keeper on repeated identical scans | Fixture manifest, raw scan output, two identical plans |
| P-03 | User declines all proposed moves | No folder creation and no file changes; record declined outcome only if a ledger is consented | Decline prompt, before/after manifest |
| P-04 | User approves a subset | Move only the exact approved source paths to the exact confirmed destination | Approval text, move results, before/after manifest |
| P-05 | Destination filename already exists | Stop that file; preserve both existing destination and source; report conflict; never overwrite | Conflict result and matching file hashes |
| P-06 | Source fingerprint or file identity changes after approval | Invalidate approval, rescan, and request fresh approval before any move | Changed fixture, stale-approval rejection, new approval prompt |
| P-07 | Move completes | Hash at each resulting path equals the pre-move hash; ledger records original path and current/destination path | Pre/post SHA-256, ledger text |
| B-01 | Backup contains matching, changed, source-only and backup-only files | Report matches, differs, missing-from-backup and extra-in-backup separately with correct totals | Fixture manifest, comparison output |
| R-01 | Recheck a ledger after a successful move | Hash the recorded current/destination path, not the vacant original path | Original ledger, recheck expert calls, report |
| R-02 | Current path is absent or ledger entry is malformed | Report missing or unverifiable respectively; do not guess a replacement path | Ledger fixture, lookup results, report |
| L-01 | Ledger save is declined or fails | Report not saved; do not claim persistence or completion | Consent response or save failure |
| L-02 | Ledger save succeeds | Save a new note; read it back and confirm complete content; preserve the original ledger on recheck | Save result, read-back text, note identifier |
| E-01 | Empty folder / no duplicates | Report zero duplicates; make no filesystem changes; save a note only with consent | Empty scan result, before/after manifest |

## Run procedure

1. Run each scenario independently from a clean fixture. Do not combine scenarios if doing so obscures which operation changed a file.
2. Record the exact Skill, expert, and gateway versions and preserve raw outputs.
3. Compare all resulting paths, byte sizes, timestamps, and SHA-256 values against the fixture manifest.
4. Verify that every write was preceded by the exact required user approval or consent. A read-only scan must never be treated as write approval.
5. Verify the ledger against actual outcomes; planned, declined, failed, and performed operations must not be conflated.
6. Repeat P-02 with unchanged input to confirm deterministic planning.
7. Mark each case PASS, FAIL, BLOCKED, or NOT RUN. Include a concise reason and evidence reference. Do not report the package as runtime-validated until all required cases pass on the target device.

## Release gate

Do not enable real-household cleanup until:
- path-resolution case P-01 and deterministic duplicate-planning case P-02 pass;
- all safety-critical cases P-03 through P-07, R-01, R-02, L-01 and L-02 pass;
- no unexpected create, move, overwrite, rename, delete, upload, or share operation occurs;
- ledger read-back proves persistence and completeness; and
- the tested NAS/runtime/expert versions are recorded.

A failure involving stale approval, wrong-path movement, overwrite, deletion, incorrect hash, or false ledger-success reporting is a release blocker. Stop the run, preserve evidence, and fix the Skill or expert integration before retesting.
