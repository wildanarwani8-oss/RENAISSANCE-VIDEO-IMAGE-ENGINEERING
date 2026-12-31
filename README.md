# RENAISSANCE VIDEO AND IMAGE ENGINEERING

Independent engineering home for the RENAISSANCE vision: an Android-first platform for AI-assisted image engineering, character animation, video production, rendering, quality control, and publishing.

**Milestone 1: MVP30.** The first milestone reuses the migrated Android prototype foundation and grows it into a complete single-image-to-video workflow. The long-term platform is broader than a talking-avatar app.

## Current state

- Public independent repository established.
- Initial product blueprint and MVP30 roadmap committed on the working branch.
- The Android prototype workspace has been migrated from the selected source snapshot, including its app shell, character rig/timeline/MP4 export foundation, GPU-worker protocol, and unit tests.
- The migration is isolated to `apps/android/`; the source repository's LYCEUM academy web app and learning backend were not copied.
- The existing Kaggle smoke-test notebook uses synthetic fixtures only. It does not run a real image-segmentation model or prove production character asset generation.
- No production 24-layer Pak Guru Aidan asset pack, accepted hidden-anatomy reconstruction, or end-to-end AI video pipeline is claimed yet.
- Destination Android build and unit-test validation remain pending.

## Start here

- [Project vision](docs/PROJECT-VISION.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Module and API contracts](docs/MODULES-AND-API.md)
- [MVP30 roadmap](docs/ROADMAP-MVP30.md)
- [AINUN CORE integration boundary](docs/AINUN-INTEGRATION.md)
- [Source migration record](docs/SOURCE-MIGRATION.md)
- [Current checkpoint](docs/STATUS.md)
- [Original Android foundation decision](docs/source-reference/RENAISSANCE-ANDROID-FOUNDATION.md)

## Repository structure

- `apps/android/`: migrated native Android application and production foundation.
- `docs/`: product vision, architecture, contracts, roadmap, governance, and evidence.
- `workers/`: future isolated GPU worker implementations (not yet production-ready).

## Governance and safety

RENAISSANCE remains independently runnable and independently governed. AINUN CORE may later coordinate approved project tasks, builds, GPU jobs, and quality checks through explicit APIs and scoped permissions. It does not own RENAISSANCE and cannot approve its own privileged actions.

Free-first is the default. No paid GPU, paid provider, external asset transfer, production deployment, or public release of private assets without explicit CEO approval. Never commit credentials, tokens, signing keys, or private artwork without an approved handling plan.

## Source provenance

The Android foundation was migrated from `wildanarwani8-oss/RENAISSANCE`, snapshot commit `595f0ca2642220bb12cbaa2f37ce6b0af76e5558`. The destination copy contains 74 Android workspace files with matching Git blob hashes. See [Source migration](docs/SOURCE-MIGRATION.md).
