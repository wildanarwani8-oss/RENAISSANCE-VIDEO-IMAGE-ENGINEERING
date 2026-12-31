# SadTalker POC Archive Package

**Project:** RENAISSANCE VIDEO AND IMAGE ENGINEERING  
**Scope:** SadTalker POC-01 through POC-03A  
**Status:** Archived in the repository on 2026-12-31.  
**Prepared:** 2026-12-31

## Purpose

Preserve the verified technical findings and checkpoint history from the Kaggle SadTalker experiments as a portable project record.

## Package contents

- `00-README.md` — scope, handling rules, and archive index.
- `01-POC-CHECKPOINTS.md` — POC-01, POC-02, and POC-03A results.
- `02-ENVIRONMENT-AND-REPRODUCIBILITY.md` — recorded runtime and execution constraints.
- `03-POC-03A-SOURCE-INVENTORY.md` — the 34 pipeline-related source files reported by the READ-ONLY audit.
- `04-ARTIFACT-MANIFEST.json` — explicit list of known model files and their recorded sizes/hashes.
- `05-OPEN-ITEMS-AND-NEXT-GATES.md` — unresolved checks before POC-03B.
- `SHA256SUMS.txt` — hashes for the six report/manifest files.

## Important evidence boundary

This is a **report-level archive reconstructed from the recorded conversation and pasted audit output**. It does not contain the original Kaggle notebook, raw execution logs, SadTalker source tree, model weights, Pak Guru Aidan private assets, or generated videos. Those items were not retrieved or copied into this package.

The report records results as previously observed. It does not claim that the Kaggle session is still available or that all model dependencies are ready for end-to-end generation.

## Security and licensing

- Do not upload model weights to the public GitHub repository until each model's license, redistribution rights, size, and provenance are reviewed.
- Do not include private portraits, voice recordings, tokens, credentials, or other private assets.
- Keep the package report-only unless the CEO approves a separate evidence/artifact collection step.
- No source code was changed and no model inference was run as part of this archive preparation.

## Repository location

`docs/evidence/sadtalker-poc-01-to-03a/`

This archive was added as documentation files on branch `ainun/independent-mvp30-foundation`. It was not merged to `main`.