# Re-check procedure

Use this when the user asks to verify an earlier housekeeping or backup ledger.

1. Ask for the exact ledger note title if it was not given.
2. Ask `file-agent` to find that note in the user's directory and return its location and full text unchanged. If no exact match is found, stop; do not select a similar note.
3. Parse every entry with both a **Current path** and a SHA-256 fingerprint. Retain its entry number. For moved files, use the recorded destination/current path, not the original source path.
4. Ask `file-agent` whether each current path exists and, if so, its current SHA-256. Read only.
5. Compare:
   - same hash: matches
   - different hash: differs
   - current path absent: missing
   - malformed or absent path/hash: unverifiable (do not guess)
6. Report counts and all differing, missing and unverifiable entries, citing ledger entry numbers. Do not treat a moved file's now-vacant original path as a missing file.
7. With user consent, save the report as a new note titled "Re-check of" plus the original ledger title. Never edit the original ledger.

A recheck never moves, repairs, copies or deletes files. If the user wants action on findings, start a new plan and request fresh approval.
