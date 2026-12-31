# System Architecture

## Architecture decision

Use a **hybrid client + worker architecture**.

The Android app is the project workspace and local orchestrator. Compute-heavy tasks are dispatched to compatible workers through a provider-neutral job contract. Workers may be local, free cloud notebook sessions, or approved hosted GPU services. The platform must not assume that any free GPU is always available.

RENAISSANCE remains independently usable without AINUN CORE.

## Logical layers

1. **Experience layer**: Android workspace, project setup, asset browser, timeline, preview, job status, review, and export.
2. **Project domain layer**: project, asset, character, scene, script, audio, timeline, render profile, and production-run records.
3. **Engine adapter layer**: image processing, segmentation, character animation, lip-sync, TTS/audio, compositing, and encoding adapters.
4. **Orchestration layer**: dependency planning, job creation, worker selection, retries, cancellation, progress, and result validation.
5. **Worker layer**: local CPU/GPU or approved remote compute. Each worker advertises capabilities and resource constraints.
6. **Artifact layer**: immutable inputs, generated intermediates, final outputs, manifests, checksums, and provenance.
7. **Governance layer**: approval records, provider/data-transfer policy, cost limits, licensing, audit events, and release gates.

## Current implementation evidence in the source snapshot

The inspected Android workspace contains:
- Kotlin/Jetpack Compose application shell and navigation.
- Pak Guru Aidan rig and asset-pack contracts.
- Animation timeline, Android canvas renderer, and MP4 encoder/exporter.
- Production run repository/coordinator and pipeline scaffolding.
- GPU worker job protocol and manager.
- Unit tests for several of these contracts.

These are foundations, not proof that the complete AI image/video production chain is operational.

## Target production flow

1. Create a project and choose a delivery profile.
2. Import an approved source image/character, script, and optional audio.
3. Validate file type, dimensions, checksum, ownership, and asset permissions.
4. Create an execution plan from the requested output and available engine capabilities.
5. Run image/character preparation where needed.
6. Generate or ingest audio and align timing.
7. Generate animation segments using the selected engine.
8. Compose scenes and encode the output.
9. Verify output duration, resolution, audio presence, checksums, and playback.
10. Run visual/audio QC and request human review.
11. Export the approved package. Publishing is a later, separately authorized capability.

## Hybrid worker routing

Worker selection must consider:
- Required engine and model revision.
- Supported input/output formats.
- Available RAM/VRAM and accelerator type.
- Expected runtime and output size.
- Provider availability, quotas, and network requirements.
- Data sensitivity and whether external transfer is approved.
- License compatibility and estimated cost.

If no worker satisfies the policy, the job must stop with a clear BLOCKED reason. It must not silently switch to a paid provider.

## Failure and recovery

- Every job has a stable ID and explicit state.
- Inputs and outputs are content-hashed.
- Workers return a signed or otherwise verifiable receipt in a future hardened implementation.
- Retries are idempotent and bounded.
- Partial artifacts are quarantined until validation passes.
- A failed worker must not corrupt the project source or canonical assets.
- Local project metadata remains readable when remote services are unavailable.

## Non-goals for MVP30

No autonomous publishing, automatic paid GPU fallback, unrestricted remote shell, silent upload of private artwork, self-approval, or dependency on AINUN CORE.
