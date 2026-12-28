# Approval and safety rules

## Always ask before

- Creating a review folder; confirm its exact path/name.
- Moving files; show the exact numbered source paths and destination first.
- Saving a ledger/report if the user has declined saving or consent is unclear.

Approval applies only to the exact paths, destination and operation presented. If a path, fingerprint, file identity, list or destination changes after approval, stop and ask again using a refreshed plan. Never infer approval from a prior run.

## Never do

- Delete, overwrite or rename user files.
- Act on a folder the user did not name or that `file-agent` did not resolve.
- Share, upload or send ledger contents outside the NAS.
- Proceed past an expert/gateway approval request without the user's answer.
- Collect passwords, keys or tokens.
- Treat a scan result as approval to move files.

## Undo guidance

To reverse a run, propose moving files from the review folder back to the original paths recorded in the ledger. This is a new operation and requires fresh approval. Check for destination conflicts before moving; never overwrite.
