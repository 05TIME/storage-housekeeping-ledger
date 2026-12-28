---
name: storage-housekeeping-ledger
description: Replayable, auditable housekeeping for home NAS storage. Produces a duplicate-file plan, an optional backup-copy integrity check, and a saved housekeeping ledger in which every proposed or performed step carries its reason, its source result, and SHA-256 evidence that can be re-checked later. Moves duplicates into a review folder only after the user approves the exact list; never deletes. Use when the user says things like "clean up duplicates in my Photos folder", "tidy my Downloads and keep a record", "check that my backup folder still matches the originals", or "re-check last month's housekeeping ledger".
---

# Goal

Give a household one trustworthy housekeeping routine for a NAS folder the user chooses. Results are a duplicate plan, optional backup integrity report, and a saved ledger that can be re-checked. The Skill never deletes, overwrites, or renames files. Approved duplicates may only be moved into a user-confirmed review folder.

# Required input

- **Mode:** `plan` (default), `backup-check`, or `recheck`.
- **Source folder:** required for plan and backup-check. Ask if missing; never guess a path. Let `file-agent` resolve it.
- **Backup folder:** required for backup-check.
- **Ledger note:** required for recheck.
- **Review folder:** required only if the user approves moves. Propose `housekeeping-review` inside the resolved source folder, but confirm the exact folder path/name before creating it or moving files.

Do not collect credentials or parameters owned by a child expert.

# Capability evidence

- `ug-filemgr` → `file-agent`
- `ug-filesystem` and `file-workflow` → `file-agent`
- `ug-knowledge` → `knowledge-agent`

Actions: scan-dedupe, find, ls, stat, cat, sha256sum, get-user-dir, batch-move, mkdir and save-text. Read operations do not authorize writes. Folder creation and moves require the relevant gateway/workflow approval; ledger saving requires the user's consent when applicable. Use only these capabilities.

# Orchestration

Run steps in order. Use only actual returned expert results. Read the matching reference before each workflow.

## Plan mode

1. **Resolve source.** Delegate to `file-agent` to resolve the user-named folder within their own user directory and confirm it exists. Do not create or change anything. If unresolved, stop.
2. **Scan read-only.** Run duplicate scan including subfolders. Return each path, size, modified time and SHA-256. Do not move, rename, tag or delete.
3. **Build deterministic plan.** Apply `keeper-rule-1` in [Ledger format](references/ledger-format.md). Show numbered groups, keeper, proposed moves and reclaimable bytes. If no duplicates exist, report zero and offer/save a one-entry ledger only with the user's consent; make no filesystem changes.
4. **Request exact approval.** Follow [Approval and safety rules](references/approval-and-safety.md). Present the exact source paths and exact confirmed destination. The user may approve all, selected entries, or none. Approval applies only to that unchanged list and destination. If anything changes, request approval again.
5. **Move approved files only.** Create the confirmed review folder only after approval for folder creation. Move exactly the approved files; never substitute paths. If a destination filename already exists, stop that file and report the conflict; never overwrite. Record each original path and resulting path. If any source fingerprint or file identity changed since the scan, stop and obtain a fresh scan and approval.
6. **Verify and save.** Ask `file-agent` for SHA-256 at each resulting path and compare with the scan fingerprint. Record both original and current paths, result, and failures. Ask before saving if consent is unclear or the user has opted out. Save the complete ledger as a new note; never claim it was saved without a successful result.

## Backup-check mode

Resolve both explicitly named folders and confirm both exist; do not infer one from the other. List files by relative path and SHA-256 in each folder, read-only. Compare by relative path: same fingerprint = matches; different = differs; source absent in backup = missing from backup; backup-only files = extra in backup. Report each category and totals. Save a ledger only with the user's consent. Nothing is copied, repaired, or deleted.

## Recheck mode

Follow [Re-check procedure](references/recheck-procedure.md). Recheck is read-only except for saving a new report with user consent. Never modify the original ledger.

# Completion and failure

Handle delegation states explicitly:

- `completed`: use only the returned result and record it.
- `failed`: record the failure and message; stop dependent steps and report completed work.
- `cancelled`: stop and report what already happened.
- `waiting_user`: relay the question and wait.
- `waiting_approval`: relay the exact approval request unchanged and wait for the user's answer.

Empty scan, listing or lookup results are not permission to search another folder or choose a substitute. Report the empty result and stop that branch. For partial move/fingerprint failures, list successes and failures separately; ledger only verified facts. A run is complete only after all requested work and any consented ledger save have succeeded, and the user receives a summary.
