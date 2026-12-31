# Open Items and Next Gates

## POC-03B — proposed READ-ONLY audit

Do not run the generator yet. Inspect:
1. The exact `init_path()` implementation and active YAML configuration for the selected 256 model and renderer.
2. The Safetensors key inventory and whether it contains the required audio2exp/audio2pose and rendering weights.
3. The loader paths actually used by `test_audio2coeff.py`, `animate.py`, and `inference.py`.
4. Whether the `mapping_00229-model.pth.tar` checkpoint matches the active config and model implementation.
5. Whether the system FFmpeg executable is available (`ffmpeg -version`); absence of the Python `ffmpeg` module is not conclusive.
6. Model licenses and redistribution terms before any weight is copied or linked from a public repository.

## Do not infer

- A checkpoint filename reported NOT FOUND is not proof that its functionality is absent; the active config may use a combined Safetensors file or a different path/name.
- The presence of Python source files is not proof that the end-to-end pipeline runs.
- GPU availability is not proof of sufficient memory/runtime for the full render.
- A synthetic fixture test is not a production character acceptance test.

## Explicitly out of scope for this package

- Running inference/generator or producing video.
- Downloading model weights or installing dependencies.
- Editing SadTalker source.
- Copying private Pak Guru Aidan portrait/audio assets.
- Uploading model weights or private assets to public GitHub.