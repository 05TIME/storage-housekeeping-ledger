# storage-housekeeping-ledger

A UGREEN AI NAS Skill (Uliya Skill Development Standard) for replayable, auditable home-storage housekeeping.

- **plan**: read-only duplicate scan, deterministic keeper rule, numbered plan, and moves to a confirmed review folder only after exact user approval (never deletes)
- **backup-check**: SHA-256 comparison of a source folder against a backup folder
- **recheck**: verify a saved ledger against current fingerprints, including the destination paths of files previously moved

Every step is written to a ledger with its reason, the actual expert result it used, and SHA-256 evidence.

## Layout

- `storage-housekeeping-ledger/`: Skill package (`SKILL.md` and four Markdown references)
- `docs/`: Round 1 proposal PDF and source answers

## Validation status

This repository is a documentation-only Skill package. It contains no application source code, package manifest, dependency lockfile, runtime scripts, automated tests, or CI/workflow configuration. Consequently, application builds, typechecks, runtime checks and conventional test suites do not apply and cannot be reported as passing.

The original submission states that it passed `uliya-skill-kit` 0.7.3 static validation with zero diagnostics; that result is historical and is not independently reproducible from this repository because the checker/toolchain and its invocation are not included. Real UGREEN NAS expert behavior, approval prompts, file moves, and ledger persistence still require on-device validation.

## License

MIT
