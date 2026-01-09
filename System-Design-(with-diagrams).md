The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.
Key Feature Designs (optional) - As new features are added, record the specific design changes that were necessary to add the feature. Useful for testing, release notes, etc.

**System Design**

What is the tech stack for your project? What is the front end made with? Backend? Database layer? External integrations?

The system/architecture diagram should include how these connect to each other and how the system works together.

How does the data flow?

What are some steps on how the user flows through the project at each step?

What are some key assumptions that help the project become feasible?

What are the core components? How does the database work? How do the APIs work?

What are the different features and what are the technical components of each feature?

Provide some links

---

# Overview

AI Stem Separation is an end-to-end system for separating mixed music audio into distinct stems (vocals, drums, bass, and accompaniment). The project centers on a **U-Net style neural network** that operates on spectrograms derived from user audio files.

The system includes:
- Audio preprocessing pipeline
- Dataset handling (MUSDB18-HQ)
- U-Net model architecture
- Training and evaluation framework
- Command-line interface for separation



## Project Goals
| Goal | Description |
|------|-------------|
| **MVP** | 2-stem separation (vocals + accompaniment) via CLI |
| **Primary Target** | Mean SDR > 6.0 dB |
| **Stretch Goals** | 4-stem separation, Desktop GUI, Web deployment |

---

# Tech Stack

## Core Technologies

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Language** | Python 3.9+ | Primary implementation language |
| **Deep Learning** | PyTorch | U-Net model definition, training, and inference |
| **Audio Processing** | Librosa | Audio loading, resampling, STFT/ISTFT computation |
| **Numerical Computing** | NumPy, SciPy | Array operations, signal processing |
| **Visualization** | Matplotlib | Waveform and spectrogram plots |
| **CLI Framework** | Click + Rich | Command parsing, progress bars, formatted output |

---

# Architecture

[TODO: Add 5-layer architecture diagram]

## Component Interactions

| From | To | Data Format |
|------|-----|-------------|
| UI → Preprocessing | Audio file path | String (file path) |
| Preprocessing → Model | Spectrogram tensor | `[B, 1, F, T]` where F=2049, T=256/512 |
| Model → Post-processing | Stem masks | `[B, S, F, T]` where S=2 or 4 |
| Post-processing → UI | Separated audio files | WAV files |

---

# Core Components

*Adapted from Design Document*.

## 1. Audio Preprocessing Module

**Location**: `src/preprocessing/audio_utils.py`

| Function | Purpose |
|----------|---------|
| `load_audio()` | Load WAV/FLAC, convert to mono, resample to 44.1kHz |
| `normalize()` | Min/Max scaling to [0,1] along frequency axis |
| `compute_stft()` | STFT with n_fft=4096, hop=1024, Hann window |
| `to_tensor()` | Convert to PyTorch tensor `[B, 1, F, T]` |
| `istft()` | Reconstruct waveform from complex spectrogram |

**Key Parameters**:
```python
SAMPLE_RATE = 44100
N_FFT = 4096
HOP_LENGTH = 1024
FREQUENCY_BINS = 2049  # N_FFT / 2 + 1
```

## 2. U-Net Model Architecture

**4-level encoder-decoder with skip connections**

```
Input: [B, 1, 2049, T]
    ↓
Enc1: Conv2D → BatchNorm → LeakyReLU → MaxPool (32 ch)
    ↓
Enc2: Conv2D → BatchNorm → LeakyReLU → MaxPool (64 ch)
    ↓
Enc3: Conv2D → BatchNorm → LeakyReLU → MaxPool (128 ch)
    ↓
Enc4: Conv2D → BatchNorm → LeakyReLU → MaxPool (256 ch)
    ↓
Bottleneck: Conv2D × 2 + Dropout(0.5) (256 ch)
    ↓
Dec1: Bilinear Upsample + Conv2D + Skip[Enc4] (128 ch)
    ↓
Dec2: Bilinear Upsample + Conv2D + Skip[Enc3] (64 ch)
    ↓
Dec3: Bilinear Upsample + Conv2D + Skip[Enc2] (32 ch)
    ↓
Dec4: Bilinear Upsample + Conv2D + Skip[Enc1] (16 ch)
    ↓
Output: 1×1 Conv → Sigmoid → [B, S, 2049, T]
```

**Design Decisions**:
| Choice | Reason |
|--------|--------|
| Leaky ReLU (0.01) | Prevents dying neurons in sparse audio data |
| Bilinear interpolation | Avoids checkerboard artifacts from transposed convolution |
| Dropout (0.5) at bottleneck | Prevents overfitting on 100-song training set |
| Skip connections | Preserves high-resolution phase/temporal details |

## 3. Training Pipeline

**Loss Function**:
```
L_total = L_MAE + λ * L_STFT

L_MAE = (1/N) Σ |ŝᵢ - sᵢ|  (summed over all stems)

L_STFT = Multi-resolution STFT loss (windows: 1024, 2048, 4096)
```

**Optimizer Configuration**:
```python
optimizer = Adam(lr=1e-4, betas=(0.9, 0.999))
scheduler = ReduceLROnPlateau(patience=10)
gradient_clipping = max_norm=1.0
```

**Data Augmentation**:
| Technique | Impact | Settings |
|-----------|--------|----------|
| Random Remixing | +0.7-2.1 dB | Cross-track stem sampling |
| Pitch Shift | ~0.5 dB | ±2 semitones (inconsistent per stem) |
| Tempo Shift | Minor | 0.9-1.1× |
| Random Gain | Minor | ±3 dB |

## 4. Evaluation Metrics

**BSS Eval Suite**:
| Metric | Measures | Target |
|--------|----------|--------|
| **SDR** (Signal-to-Distortion) | Overall quality | >6.0 dB mean |
| **SIR** (Signal-to-Interference) | Source bleed suppression | >11.0 dB mean |
| **SAR** (Signal-to-Artifacts) | Processing artifacts | >10.0 dB mean |
| **SI-SDR** | Scale-invariant SDR | Primary validation metric |

**Per-Stem Targets (Primary)**:
| Stem | SDR | SIR | SAR |
|------|-----|-----|-----|
| Vocals | >7.5 dB | >14.0 dB | >11.0 dB |
| Drums | >6.5 dB | >12.0 dB | >11.0 dB |
| Bass | >6.0 dB | >10.0 dB | >10.0 dB |
| Other | >4.5 dB | >8.0 dB | >8.0 dB |

---

# Links

[TODO: Link to Design Document]