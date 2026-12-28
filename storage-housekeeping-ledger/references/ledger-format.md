# Ledger format

The ledger is plain text and must be readable without tools.

## Header

- Ledger title: source folder name and run date.
- Mode: plan, backup-check or recheck.
- Source folder and, when used, backup and review folders, exactly as resolved/confirmed.
- Keeper rule version: `keeper-rule-1`.

## Entries

Number entries in execution order. Include:

| Field | Meaning |
| --- | --- |
| Entry | Sequence number |
| Step | Step name |
| Expert | `file-agent` or `knowledge-agent` |
| Based on | Actual result used |
| Original path | Path before a move, if applicable |
| Current path | Path to fingerprint during recheck; for moved files this is the destination |
| Fingerprint | SHA-256 returned by `file-agent`, if available |
| Decision | proposed-keep, proposed-move, approved, declined, performed, failed, matches, differs, missing, extra |
| Reason | Plain-language explanation |

Never record a planned move as performed. Preserve both original and current paths after a move. For an un-moved file, current path equals original path. Recheck uses **Current path**, not Original path.

## Deterministic keeper rule (keeper-rule-1)

Within a duplicate group, all files have the same SHA-256. Keep exactly one file, chosen by:

1. Earliest modified time.
2. If equal, shortest full path.
3. If still equal, alphabetically first full path.

Every other file is proposed for moving, with the reason "same SHA-256 as keeper <entry number>; later modified time or tie-breaker". The same scan result therefore produces the same plan.

## Backup-check comparisons

Compare by relative path and record all four outcomes: matches, differs, missing from backup (source-only), and extra in backup (backup-only). Do not silently ignore backup-only files.

## Summary

End with totals for groups, files proposed, approved, moved, fingerprint matches, mismatches, missing files, backup-only files and failures. Use zero where a category is empty.
