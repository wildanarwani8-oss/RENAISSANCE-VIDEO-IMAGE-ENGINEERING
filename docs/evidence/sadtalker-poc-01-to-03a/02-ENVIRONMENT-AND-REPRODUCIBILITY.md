# Environment and Reproducibility Record

## Recorded Kaggle environment

- Project directory: `/kaggle/working/SadTalker`
- Virtual environment interpreter: `/kaggle/working/sadtalker-official-py311/bin/python`
- Notebook interpreter: `/usr/bin/python3`
- PyTorch: `2.8.0+cu128`
- CUDA: available (`True`)
- GPU: Tesla T4
- GPU memory reported in POC-03A: 15.64 GB

## Interpreter rule

Use the project virtual environment interpreter for SadTalker/facexlib imports. The notebook's system Python did not have `facexlib` available in the recorded test.

## Safe test-harness workaround

The successful POC-02 extraction wrapped inference calls in `torch.no_grad()` to avoid the observed tensor-to-NumPy error. This was a test-harness change only; SadTalker source code was not edited.

## Session status

After POC-03A, the user reported Kaggle displayed `Draft Session off (run a cell to start)`. This indicates the interactive session was stopped at that time. It does not prove that temporary `/kaggle/working` files persist after the session ends. Recheck the notebook and filesystem before relying on those files.

## Reproduction caveat

This archive contains reported environment details, not a lockfile or a complete environment export. Exact package versions are included only where they were recorded.