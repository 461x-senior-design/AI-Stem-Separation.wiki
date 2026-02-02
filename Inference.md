# Inference

Brief summary of how inference/separation runs in the repo.

## Overview

- Loads a trained checkpoint and produces 4-stem separations from a waveform.
- Main entrypoint: `src/inference.py`.

## Key Files

- `src/inference.py`: model loading, STFT setup, mask prediction, and overlap-add iSTFT.
- `src/models/unet_2d.py`: model architecture used at inference.

## Inputs / Outputs

- Input: waveform tensor shaped `(channels, samples)` and a checkpoint (`.pth` or TorchScript `.pt`).
- Output: dictionary of stem waveforms (`drums`, `bass`, `vocals`, `other`) shaped `(channels, samples)`.

## Notes

- Inference uses the checkpoint’s saved STFT config when available (`extra.config`).
- A manual overlap-add iSTFT is used to reconstruct audio per channel.
