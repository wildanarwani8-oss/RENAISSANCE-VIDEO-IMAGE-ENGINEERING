# Source Migration Record

## Selected source snapshot

- Source repository: `wildanarwani8-oss/RENAISSANCE`
- Selected branch at audit time: `feature/android-stage-2-core-app`
- Snapshot commit: `595f0ca2642220bb12cbaa2f37ce6b0af76e5558`
- Commit date: 2026-12-23
- Commit message: `docs(gpu-worker): explain synthetic Kaggle smoke test`
- Source tree: 165 files total; 74 files under `apps/android/`.
- Recorded CI evidence: run `51291000055` completed successfully on 2026-12-23. This is historical evidence for that source snapshot, not a current CI result for this repository.

## Migration boundary

The independent product keeps the native Android workspace under `apps/android/` and the relevant Android/character/GPU-worker documentation.

The following source areas are intentionally not included in the independent product baseline:
- The source repository's Next.js learning/academy web application.
- Its LYCEUM Imperial Academy learning catalogue and learning-progress backend.
- Source-specific server identity/session/database integration unless separately reviewed and redesigned for RENAISSANCE.
- Friend's separate persistence-engine branch/workstream `feature/core-01-2-task-persistence`.

This boundary avoids importing unrelated LYCEUM application responsibilities into the independent image/video engineering product.

## Important findings

- Source README describes RENAISSANCE as engineering repository for LYCEUM | IX — Imperial Academy. This independent repository adopts the CEO's broader product identity: RENAISSANCE VIDEO AND IMAGE ENGINEERING.
- The Android workspace contains a Pak Guru Aidan rig/asset-pack contract, timeline, Android renderer, MP4 encoder/exporter, production-run scaffolding, and GPU-worker job protocol.
- The Kaggle smoke-test notebook creates synthetic fixtures. Its own documentation says it does not run See-through, SAM, or another real segmentation model and does not prove a production 24-layer character pack.
- The GPU worker runbook is marked ready for a local GPU trial, not as proof that segmentation, hidden anatomy, 24-layer export, rigging, or Android playback has passed.
- The Android README explicitly says mobile identity/login and token handling are dormant scaffolding and must not be activated without separate review and CEO approval.

## License and public repository review

The source repository contains a LICENSE file and the destination repository was created with an MIT LICENSE. Before copying any additional third-party model weights, images, datasets, or generated artwork, review the exact license and ownership of each asset. Do not copy secrets, signing keys, user tokens, or private artwork into this public repository.

## Verification boundary

This record documents source inspection and the selected migration boundary. It does not claim that the Android project has been rebuilt or tested in the destination repository. Destination CI must run after the code migration is complete.
