# Reconstruction

Reconstructs separated audio stems from model mask outputs.

## Overview

- Takes model output masks and applies them to the original stereo magnitude
- Recombines masked magnitude with original phase to create complex STFT
- Converts back to time-domain audio via inverse STFT
- Denormalizes waveform and exports 4 stem WAV files
- Main entrypoint: `src/postprocessing/pipeline.py`

## Architecture

```
Model Output [1, 4, F, T]                    PreprocessingMetadata
(4 sigmoid masks)                            (from Preprocessor)
         │                                           │
         │                                           │
         ▼                                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Postprocessor.process(model_output, metadata, output_dir, ...)     │
│                                                                     │
│  masks = model_output.squeeze(0).numpy()     → [4, F, T]           │
│                                                                     │
│  FOR EACH stem in ["drums", "bass", "vocals", "other"]:            │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 1. MASK EXTRACTION & BROADCAST                               │   │
│  │    mask = masks[i]                        → [F, T]           │   │
│  │    stereo_mask = np.stack([mask, mask])   → [2, F, T]        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 2. MASK APPLICATION                                          │   │
│  │    apply_mask(                                               │   │
│  │        metadata.stereo_magnitude,         [2, F, T]          │   │
│  │        stereo_mask                        [2, F, T]          │   │
│  │    )                                      → [2, F, T]        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 3. PHASE RECOMBINATION                                       │   │
│  │    combine_magnitude_phase(                                  │   │
│  │        masked_magnitude,                  [2, F, T]          │   │
│  │        metadata.phase                     [2, F, T]          │   │
│  │    )                                      → [2, F, T] complex│   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 4. INVERSE STFT                                              │   │
│  │    compute_istft(                                            │   │
│  │        stft_complex,                                         │   │
│  │        hop_length, win_length,                               │   │
│  │        length=metadata.processed_length,                     │   │
│  │        center=False                                          │   │
│  │    )                                      → [2, N]           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 5. WAVEFORM DENORMALIZATION                                  │   │
│  │    denormalize_waveform(                                     │   │
│  │        waveform,                                             │   │
│  │        metadata.waveform_norm_params                         │   │
│  │    )                                      → [2, N]           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 6. EXPORT (optional)                                         │   │
│  │    export_audio(waveform, path, sr=44100)                    │   │
│  │                                           → WAV file         │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  SeparationResult                                                   │
│                                                                     │
│  waveforms: {                      paths: {                         │
│    "drums": [2, N],                  "drums": Path("song_drums.wav"),│
│    "bass":  [2, N],                  "bass":  Path("song_bass.wav"), │
│    "vocals":[2, N],                  "vocals":Path("song_vocals.wav"),│
│    "other": [2, N],                  "other": Path("song_other.wav"),│
│  }                                 }                                │
│                                                                     │
│  sample_rate: 44100                                                 │
└─────────────────────────────────────────────────────────────────────┘
```

## Key Files

| File | Purpose |
|------|---------|
| `src/postprocessing/pipeline.py` | `Postprocessor` class, `SeparationResult` dataclass |
| `src/postprocessing/spectral.py` | `apply_mask`, `combine_magnitude_phase`, `compute_istft` |
| `src/postprocessing/audio.py` | `denormalize_waveform`, `export_audio` |
| `src/postprocessing/utility/output_validator.py` | Output validation |

## Inputs / Outputs

### Inputs
| Input | Shape | Description |
|-------|-------|-------------|
| Model output | `[1, 4, F, T]` | Sigmoid masks for 4 stems |
| `stereo_magnitude` | `[2, F, T]` | From `PreprocessingMetadata` |
| `phase` | `[2, F, T]` | From `PreprocessingMetadata` |
| `waveform_norm_params` | dict | From `PreprocessingMetadata` |

### Outputs
| Output | Type | Description |
|--------|------|-------------|
| `waveforms` | `dict[str, np.ndarray]` | 4 stereo waveforms, each `[2, N]` |
| `paths` | `dict[str, Path]` | Paths to exported WAV files |
| WAV files | audio | 4 stem files: `*_drums.wav`, `*_bass.wav`, `*_vocals.wav`, `*_other.wav` |

## Notes

- **Mask broadcasting**: Model outputs mono masks `[F, T]`; these are stacked to stereo `[2, F, T]`
- **No spectrogram denormalization**: Masks apply directly to raw stereo magnitude (not normalized magnitude)
- **Waveform denormalization**: Required to restore original amplitude scale
- **ISTFT settings**: Must match preprocessing (`center=False`, same `hop_length`, `win_length`)
- **4 stems**: drums, bass, vocals, other (order matches model output channels)
- **Phase preservation**: Original phase from preprocessing is used for reconstruction
