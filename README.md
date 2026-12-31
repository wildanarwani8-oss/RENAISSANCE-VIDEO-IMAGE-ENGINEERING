# RENAISSANCE VIDEO AND IMAGE ENGINEERING

Independent engineering home for the RENAISSANCE vision: an Android-first platform for AI-assisted image engineering, character animation, video production, rendering, quality control, and publishing.

**Milestone 1: MVP30.** The first milestone reuses the verified Android prototype foundation and grows it into a complete single-image-to-video workflow. The long-term platform is broader than a talking-avatar app.

## Current state

- Independent repository created as a public project.
- Blueprint and MVP30 roadmap are being established from the inspected source branch.
- The selected source snapshot contains an Android workspace with 2D character rig/timeline/MP4 export foundations and a GPU-worker job protocol.
- The existing Kaggle smoke-test notebook uses synthetic fixtures only. It does not run a real image-segmentation model or prove production character asset generation.
- No production 24-layer Pak Guru Aidan asset pack, accepted hidden-anatomy reconstruction, or end-to-end AI video pipeline is claimed yet.

## Start here

- [Project vision](docs/PROJECT-VISION.md)
- [System architecture](docs/ARCHITECTURE.md)
- [Module and API contracts](docs/MODULES-AND-API.md)
- [MVP30 roadmap](docs/ROADMAP-MVP30.md)
- [AINUN CORE integration boundary](docs/AINUN-INTEGRATION.md)
- [Source migration record](docs/SOURCE-MIGRATION.md)
- [Current checkpoint](docs/STATUS.md)

## Repository structure

- `apps/android/`: native Android application and production foundation.
- `docs/`: product vision, architecture, contracts, roadmap, governance, and evidence.
- `workers/`: future isolated GPU worker implementations (not yet production-ready).

## Governance and safety

RENAISSANCE remains independently runnable and independently governed. AINUN CORE may later coordinate approved project tasks, builds, GPU jobs, and quality checks through explicit APIs and scoped permissions. It does not own RENAISSANCE and cannot approve its own privileged actions.

Free-first is the default. No paid GPU, paid provider, external asset transfer, production deployment, or public release of private assets without explicit CEO approval. Never commit credentials, tokens, signing keys, or private artwork without an approved handling plan.

## Source provenance

The Android foundation is being extracted from `wildanarwani8-oss/RENAISSANCE`, snapshot commit `595f0ca2642220bb12cbaa2f37ce6b0af76e5558`. See [Source migration](docs/SOURCE-MIGRATION.md) for the exact boundary and known gaps.
