# Training Module

Brief summary of how training is organized in the repo.

## Overview

- Trains a U-Net model on MUSDB18-HQ using ratio masks derived from STFT magnitudes.
- Main entrypoint: `src/train.py`.
- Core helpers live in `src/training/`.

## Key Files

- `src/train.py`: argument parsing, dataloaders, training loop, validation, and checkpointing.
- `src/training/musdb18hq_dataset.py`: dataset reader, STFT, fixed-length crops, ratio mask targets.
- `src/training/stft.py`: STFT/ISTFT helpers and per-frequency min-max normalization.
- `src/training/checkpointing.py`: save/load checkpoints and export TorchScript.

## Inputs / Outputs

- Input data layout: MUSDB18-HQ `train/` and `test/` folders with `mixture.wav` + stems.
- Model input shape: `[B, 1, F, T]` (normalized mixture magnitude).
- Target shape: `[B, S, F, T]` where `S=4` (drums, bass, vocals, other).
- Output: `.pth` checkpoints (optionally `.pt` TorchScript).
