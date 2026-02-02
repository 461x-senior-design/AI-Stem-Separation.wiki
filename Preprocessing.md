# Preprocessing

Brief summary of audio preprocessing before model inference.

## Overview

- Validates audio, resamples, normalizes, and computes STFT magnitudes.
- Produces a normalized tensor plus metadata needed for reconstruction.
- Main entrypoint: `src/preprocessing/pipeline.py`.

## Key Files

- `src/preprocessing/pipeline.py`: orchestrates validation, loading, normalization, STFT, and metadata.
- `src/preprocessing/audio.py`: audio loading and waveform normalization.
- `src/preprocessing/spectral.py`: STFT, magnitude/phase split, and spectrogram normalization.
- `src/preprocessing/utility/audio_file_validator.py`: input file validation.

## Inputs / Outputs

- Input: audio file path (wav/flac/mp3, validated).
- Output tensor: normalized magnitude, shape `[1, 1, F, T]`.
- Metadata: phase, lengths, normalization params, and STFT settings needed for reconstruction.

## Notes

- Default STFT settings: `n_fft=4096`, `hop_length=1024`, sample rate `44100`.
- Validation enforces format, size, duration, sample rate, and channel constraints.
