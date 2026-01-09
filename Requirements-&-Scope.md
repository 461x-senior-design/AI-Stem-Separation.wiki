# Project Scope

## In Scope

- Core Deliverable: CLI tool separating audio into 2 stems (vocals + instrumentals)
- Custom Model: U-Net architecture implemented in PyTorch, trained on OSU HPC clusters
- Supported Formats: MP3, WAV, FLAC input/output
- Cross-Platform: Windows 11, macOS 13+, Ubuntu 22.04 LTS+

## Out of Scope (Current Phase)

- Commercial-grade polish or cloud deployment
- Pretrained weights or proprietary datasets

## Stretch Goals

- Multi-stem separation (vocals, drums, bass, other)
- Desktop GUI (PyQt6) or web interface
- Batch processing for directories
- NLP-based stem modification ("make vocals warmer")


# Functional Requirements

- **Input Processing**: Accept audio files (MP3, WAV, FLAC) at 44.1/48 kHz, validate format and integrity

 **Signal Transformation**: Convert waveform to spectrogram via STFT (2048-point FFT, 1024-sample hop)
 **Separation Inference**: U-Net model generates probabilistic masks for vocal/instrumental content
 **Signal Reconstruction**: Inverse STFT with phase preservation from original spectrogram 
 **Output Generation**: Export separated stems as WAV files (44.1 kHz, 16-bit) |
 **Progress Reporting**: Display real-time progress bar with ETA for operations >10 seconds 
 **Error Handling**: Provide actionable error messages for invalid files, memory issues, missing dependencies 


# Non-Functional Requirements

**GPU Processing (8-12 GB VRAM)**: < 30 seconds for 3-minute song 
**CPU Processing (dual-core minimum)**: < 6 minutes for 3-minute song 
**Memory Usage**: < 4 GB for files up to 20 minutes 
**Scaling**: Linear with file duration 


# User Stories

**US-001: Upload and Separate Audio**
> As a music producer, I want to upload an audio file and separate it into stems so I can isolate vocals and instruments for remixing.

**US-002: Monitor Progress**
> As a user, I want to see processing progress and ETA so I know the program hasn't frozen.

**US-003: Custom Output Location**
> As a DJ, I want to specify an output directory so I can organize my stems library efficiently.

**US-004: Review Results**
> As an audio engineer, I want to preview separated stems and check quality metrics so I can verify the separation meets my standards.
As a [DJ, Producer, Audio Engineer], I want to upload an audio file and separate stems, so that I can isolate vocals and instruments for remixing or analysis.

As a researcher, I want to save and replay model runs so I can ensure reproducible results.


# Survey Insights (n=21)

Key findings from DJ & Producer survey that informed requirements:

- **81%** prefer quality over speed
- **76%** already use AI stem separation tools
- **75%** prefer desktop applications
- **Vocals** ranked as most important stem type
- **52%** cited separation quality as main challenge with existing tools

# TODO
- Link to requirements doc
