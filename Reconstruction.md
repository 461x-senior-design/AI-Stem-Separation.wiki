# Reconstruction

Brief summary of how separated audio is reconstructed and written to disk.

## Overview

- Takes model mask outputs and re-synthesizes time-domain audio.
- The reconstruction logic lives in postprocessing.
- Main entrypoint: `src/postprocessing/pipeline.py`.

## Key Files

- `src/postprocessing/pipeline.py`: applies masks, recombines magnitude+phase, runs iSTFT, and exports WAVs.
- `src/postprocessing/spectral.py`: mask application, spectrogram denormalization, and iSTFT.
- `src/postprocessing/audio.py`: waveform denormalization and file export.

## Inputs / Outputs

- Input: model output masks `[1, 2, F, T]`, preprocessing metadata, and original input tensor.
- Output: reconstructed waveforms (vocals + instrumentals) and optional WAV files.

## Notes

- Uses preprocessing metadata to restore magnitude scale and phase for accurate iSTFT.
- Current reconstruction pipeline is 2-stem (vocals/instrumentals).
