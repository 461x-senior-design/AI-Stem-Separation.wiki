# Preprocessing

Prepares audio for model inference by converting waveforms to normalized spectrograms.

## Overview

- Validates audio files, resamples to 44.1kHz, and ensures stereo format
- Normalizes waveform amplitude for consistent input levels
- Computes STFT and extracts magnitude/phase components
- Produces a mono normalized tensor for model input, plus stereo metadata for reconstruction
- Main entrypoint: `src/preprocessing/pipeline.py`

## Architecture

```
Audio File (.wav/.mp3/.flac)
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Preprocessor.process(audio_path)                                   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. VALIDATION                                                │   │
│  │    AudioFileValidator.validate()                             │   │
│  │    - Check format, size, duration, sample rate               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 2. AUDIO LOADING                                             │   │
│  │    load_audio(path, sr=44100)         → waveform [N] or [2,N]│   │
│  │    ensure_stereo(waveform)            → stereo [2, N]        │   │
│  │    normalize_waveform(stereo)         → normalized [2, N]    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 3. STEREO STFT (for reconstruction)                          │   │
│  │    compute_stft(stereo, center=False) → [2, F, T] complex    │   │
│  │    split_magnitude_phase()            → stereo_mag [2, F, T] │   │
│  │                                       → stereo_phase [2, F, T]│   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 4. MONO STFT (for model input)                               │   │
│  │    mono = stereo.mean(axis=0)         → [N]                  │   │
│  │    compute_stft(mono, center=False)   → [F, T] complex       │   │
│  │    split_magnitude_phase()            → mono_mag [F, T]      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 5. NORMALIZATION                                             │   │
│  │    normalize_spectrogram(mono_mag,    → normalized [F, T]    │   │
│  │        method="freq_minmax")          → params {f_min, f_max}│   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 6. TENSOR CONVERSION                                         │   │
│  │    torch.from_numpy().unsqueeze(0).unsqueeze(0)              │   │
│  │                                       → [1, 1, F, T]         │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
┌─────────────────────┐        ┌────────────────────────────────────┐
│  Model Input        │        │  PreprocessingMetadata             │
│  [1, 1, F, T]       │        │                                    │
│  torch.Tensor       │        │  - stereo_magnitude [2, F, T]      │
│                     │        │  - phase [2, F, T]                 │
│  Normalized mono    │        │  - waveform_norm_params            │
│  magnitude          │        │  - processed_length, processed_sr  │
│                     │        │  - n_fft, hop_length, center       │
└─────────────────────┘        └────────────────────────────────────┘
```

## Key Files

| File | Purpose |
|------|---------|
| `src/preprocessing/pipeline.py` | `Preprocessor` class, `PreprocessingMetadata` dataclass |
| `src/preprocessing/audio.py` | `load_audio`, `ensure_stereo`, `normalize_waveform` |
| `src/preprocessing/spectral.py` | `compute_stft`, `split_magnitude_phase`, `normalize_spectrogram` |
| `src/preprocessing/constants.py` | `N_FFT`, `HOP_LENGTH`, `CENTER`, `TARGET_SAMPLE_RATE` |
| `src/preprocessing/utility/audio_file_validator.py` | Input file validation |

## Inputs / Outputs

### Input
- Audio file path (WAV, FLAC, MP3)
- Validated for format, size, duration, sample rate, and channel constraints

### Output
| Output | Shape | Description |
|--------|-------|-------------|
| Model input tensor | `[1, 1, 2049, T]` | Normalized mono magnitude |
| `stereo_magnitude` | `[2, 2049, T]` | Raw stereo magnitude for reconstruction |
| `phase` | `[2, 2049, T]` | Stereo phase for reconstruction |
| `waveform_norm_params` | dict | Parameters to reverse waveform normalization |

## Notes

- **STFT settings**: `n_fft=4096`, `hop_length=1024`, `win_length=4096`, `center=False`
- **Sample rate**: 44100 Hz
- **Frequency bins**: F = n_fft // 2 + 1 = 2049
- **Frame count**: T = 1 + (N - n_fft) // hop_length (with center=False)
- **Normalization**: Per-frequency min-max (`freq_minmax`) scales each frequency bin to [0, 1]
- **Mono input, stereo stored**: Model sees mono; stereo data preserved in metadata for reconstruction
