# MVP30 Build Roadmap

This is the proposed 30-day sequence for the first end-to-end RENAISSANCE workflow. A day is a work package, not a promise that GPU quota or external services will be available. Each phase ends with a checkpoint and acceptance evidence.

| Day | Work package | Acceptance evidence |
|---|---|---|
| 1 | Repository baseline, source boundary, license and secret review | Clean independent project structure and source manifest |
| 2 | Android build baseline and dependency verification | Debug build and unit tests on a reproducible environment |
| 3 | Project/workspace data model | Create, reopen, and export a local project |
| 4 | Asset registry and import validation | Image/audio metadata, checksum, format, and size validation |
| 5 | Character asset contract and canonical asset selection | Versioned asset manifest; no guessed or synthetic production art |
| 6 | Timeline model and preview integration | Deterministic timeline fixture and preview |
| 7 | Script input and scene/shot breakdown | Script-to-scene project data |
| 8 | Audio ingestion and duration/waveform metadata | Validated audio asset and timing metadata |
| 9 | TTS adapter interface and provider policy | Mock adapter contract; no paid provider activated |
| 10 | Audio-to-timeline alignment foundation | Alignment report on approved sample |
| 11 | Animation engine adapter contract | Replaceable engine interface and fixture tests |
| 12 | Evaluate real single-image animation/lip-sync engine | Reproducible POC with model/license/resource record |
| 13 | Connect selected engine to a worker job | Job manifest, progress, and receipt |
| 14 | Worker capability discovery and routing | Local/mock worker selected by explicit capability match |
| 15 | First real character animation sample | Reviewable short clip from approved input |
| 16 | GPU worker retry, cancellation, and timeout | Failure/recovery tests |
| 17 | Scene composition and audio muxing | One composed scene with synchronized audio |
| 18 | MP4 export profile and metadata validation | Verified codec, dimensions, duration, and playback |
| 19 | 720p delivery profile | Sample output at 1280×720 where device/worker permits |
| 20 | Multi-scene timeline and transitions | Two-scene output with deterministic ordering |
| 21 | Image engineering adapter evaluation | Segmentation/cleanup POC with provenance and license review |
| 22 | Asset QC and layer/alpha validation | Machine-readable QC report; no fabricated missing layers |
| 23 | Video QC | Resolution, frame rate, duration, audio, and decode checks |
| 24 | Android workflow integration | User can import, configure, run, preview, and export |
| 25 | Offline/recovery behavior | Project survives app restart and worker interruption |
| 26 | Security and privacy review | No secrets; transfer and permission boundaries tested |
| 27 | Cost/quota and worker routing review | Free-first policy and BLOCKED behavior demonstrated |
| 28 | End-to-end production rehearsal | Full sample run with input/output hashes and logs |
| 29 | Defect fixes and acceptance review | Critical defects closed or explicitly documented |
| 30 | MVP30 checkpoint and release candidate | CEO-reviewed evidence package and release decision |

## MVP30 completion criteria

- An approved image/character and script/audio can be imported.
- The app can create and track a production run.
- A selected animation engine can produce a reviewable output through a worker adapter.
- The output can be composed and exported as MP4 with verified metadata.
- QC reports pass or identify explicit human-review items.
- The run can recover safely from a worker failure.
- No unapproved paid provider or private-asset transfer is used.
- AINUN CORE is not required for the workflow to function.

## Beyond MVP30

**Phase 2, production hardening:** multi-character/scene support, stronger asset tooling, real image decomposition and reconstruction, robust lip-sync, render queue, GPU worker adapters, reproducible model registry, and richer QC.

**Phase 3, platform expansion:** image-to-image workflows, advanced video generation, reusable creative templates, batch production, collaboration, versioned publishing adapters, and analytics.

**Phase 4, LYCEUM orchestration:** optional AINUN CORE integration for approved project planning, task dispatch, worker coordination, build/test execution, QC summaries, and checkpoint reporting.
