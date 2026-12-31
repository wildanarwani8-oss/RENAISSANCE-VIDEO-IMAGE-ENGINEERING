# SadTalker POC Checkpoints

## Project direction

The experiment supports the RENAISSANCE MVP30 direction: **Single Image to Living Character**. The intended workflow is one approved character portrait plus script/audio input, producing a reviewable animated video. The current SadTalker work validates the AI engine in Kaggle; it is not the final Android implementation.

Real Pak Guru Aidan imagery must not be used until the synthetic proof-of-concept is complete and the CEO explicitly authorizes it.

## POC-01 — Model checkpoint and initialization

**Result: PASS**

Recorded evidence:
- `gfpgan/weights/alignment_WFLW_4HG.pth`
  - Size: 184.7 MB
  - SHA-256: `bbfd137307a4c7debd5c283b9b0ce539466cee417ac0a155e184d857f9f2899c`
  - Checkpoint contains `state_dict`.
- `gfpgan/weights/detection_Resnet50_Final.pth`
  - Size: 104.43 MB
  - SHA-256: `6d1de9c2944f2ccddca5f5e010ea5ae64a39845a86311af6fdf30841b0a5a16d`
  - Checkpoint reported as containing 456 tensors.
- Alignment model initialization succeeded using the project's virtual environment.
- RetinaFace ResNet50 detection model initialization succeeded using the project's virtual environment.
- CUDA was available; GPU reported as Tesla T4.
- Exit code: 0.

## POC-02 — Face detection and landmark extraction

**Result: PASS**

Initial notebook-system-Python import failed because `facexlib` was installed in the project virtual environment, not the notebook interpreter. The test was correctly rerouted through the venv Python.

A first extraction attempt hit a PyTorch tensor-to-NumPy error when gradients were enabled. The test harness was rerun under `torch.no_grad()`; no SadTalker source file was modified.

Recorded successful results:
- `KeypointExtractor` initialized.
- Synthetic/bundled fixture: `examples/source_image/happy.png`.
- RetinaFace detected one face.
- Raw FAN output: 98x2 finite coordinates.
- Converted landmarks: 68x2.
- Full SadTalker extraction: 68x2 finite coordinates.
- Exit code: 0.

Important distinction: raw FAN landmark output is 98 points; the full SadTalker extraction path returned 68 points.

## POC-03A — READ-ONLY pipeline audit

**Result: PASS for audit execution; pipeline readiness: PARTIAL**

Recorded results:
- 34 pipeline-related source files found.
- Main pipeline references found in `inference.py`, `predict.py`, `src/generate_batch.py`, `src/generate_facerender_batch.py`, audio2exp/audio2pose modules, and facerender modules.
- Four checkpoint files were found in the inventory:
  - `checkpoints/SadTalker_V0.0.2_256.safetensors` — 691.48 MB
  - `checkpoints/mapping_00229-model.pth.tar` — 148.32 MB
  - `gfpgan/weights/alignment_WFLW_4HG.pth` — 184.7 MB
  - `gfpgan/weights/detection_Resnet50_Final.pth` — 104.43 MB
- Audio/runtime packages available: librosa 0.10.2.post1, soundfile 0.14.0, scipy 1.13.1, cv2 4.11.0, imageio 2.39.0, safetensors 0.8.0.
- Python module `ffmpeg` was unavailable; this does not establish whether the system FFmpeg executable exists.
- `transformers` Python package was unavailable.
- Runtime: torch 2.8.0+cu128, CUDA true, Tesla T4, reported GPU memory 15.64 GB.
- Audit exit code: 0.

The expected-name check reported several files as NOT FOUND, including audio2exp/audio2pose, 512 model, older mapping/facevid2vid, wav2lip, GFPGAN, and parsing checkpoints. These are **filename observations only**. They must not be classified as definitively missing until the active configuration, checkpoint loader, and safetensors keys are inspected.

No generator was executed and no video was rendered during POC-03A.