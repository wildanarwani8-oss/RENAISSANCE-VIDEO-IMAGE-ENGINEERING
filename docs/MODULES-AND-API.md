# Module Map and API Contracts

Status labels: **Existing foundation** means code/contracts were found in the inspected Android source snapshot. **Proposed** means a target interface for MVP30 and beyond, not an implemented production API.

## Module map

| Module | Responsibility | Status |
|---|---|---|
| Project Workspace | Projects, metadata, source assets, delivery profiles | Proposed |
| Asset Registry | Asset versions, checksums, provenance, permissions | Proposed |
| Image Engineering | Segmentation, cleanup, reconstruction, compositing | Proposed |
| Character Engine | Rig, reusable character pack, animation controls | Existing foundation for Pak Guru Aidan; production art acceptance pending |
| Script & Audio | Script, TTS/audio input, alignment | Proposed |
| Animation Engine | Timeline, frame generation, animation engine adapters | Timeline foundation exists; AI animation adapter pending |
| Render & Composer | Scene composition, MP4 encoding, export | Android renderer/encoder foundation exists |
| GPU Worker Manager | Worker capability, dispatch, job receipt, result validation | Protocol/manager foundation exists; live worker integration not proven |
| QC & Review | Technical checks, visual/audio review, acceptance gates | Proposed |
| Publishing | Authorized destination adapters | Future |
| AINUN Integration | External orchestration interface | Future; RENAISSANCE remains standalone |

## Existing API surface

The Android source contains an API environment/client and a small set of versioned application endpoints in the source repository. Those endpoints are tied to the existing source application's identity/learning foundation. They are not automatically the canonical API for this independent image/video product.

Do not enable identity, cloud sync, or provider calls just because client scaffolding exists. Review the exact contract and security boundary first.

## Proposed internal API

The following is a target, provider-neutral contract. It is not yet implemented as a public server API.

### Project
- `POST /api/v1/projects`: create a project.
- `GET /api/v1/projects/{projectId}`: retrieve project metadata.
- `PATCH /api/v1/projects/{projectId}`: update allowed project metadata.

### Assets
- `POST /api/v1/projects/{projectId}/assets`: register an asset and its provenance.
- `GET /api/v1/assets/{assetId}`: retrieve asset metadata.
- `POST /api/v1/assets/{assetId}/validate`: validate format, checksum, dimensions, and policy.

### Production runs
- `POST /api/v1/projects/{projectId}/runs`: create a production run from a typed plan.
- `GET /api/v1/runs/{runId}`: retrieve state and progress.
- `POST /api/v1/runs/{runId}/cancel`: request cancellation.
- `GET /api/v1/runs/{runId}/artifacts`: list validated output artifacts.

### Worker protocol
A job request should contain:
- `job_id`, `project_id`, `run_id`, `task_type`, `contract_version`.
- Input artifact IDs and SHA-256 hashes.
- Engine ID, engine version, model revision, and license/provenance metadata.
- Required capabilities and resource envelope.
- Output schema and validation requirements.
- Data classification, transfer authorization, and expiry.

A worker receipt should contain:
- Job and worker IDs.
- Started/completed timestamps and terminal state.
- Actual engine/model revisions and resource measurements.
- Output artifact references, sizes, and SHA-256 hashes.
- Warnings/errors and a reproducibility manifest.

## API design rules

- Version contracts explicitly.
- Reject unknown required fields and incompatible contract versions.
- Never put secrets in job payloads or mobile app configuration.
- Do not treat a client-supplied approval flag as trusted authorization.
- Separate job authorization from data-transfer authorization.
- Require idempotency keys for retryable create operations.
- Keep provider-specific payloads inside adapters, not domain modules.
