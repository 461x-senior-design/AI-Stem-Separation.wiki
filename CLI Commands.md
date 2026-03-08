# CLI Commands

> [!IMPORTANT]
> First install the package in **editable** development mode with `pip install -e .`.

The CLI entry point is `stemmy`, registered via `pyproject.toml`:

```toml
[project.scripts]
stemmy = "stemmy.tool.cli:cli"
```

---

## `stemmy separate`

Separates a given audio file into 4 stem files:
- `drums.wav`
- `bass.wav`
- `vocals.wav`
- `other.wav`

You must provide exactly one model artifact: `--checkpoint` (.pth) or `--torchscript` (.pt).

**Usage:** `stemmy separate [OPTIONS]`

**Options:**
```text
  -i, --input-file TEXT    Name of input audio file.  [required]
  -o, --output-dir TEXT    Name of output directory.  [default: current dir]
  -c, --checkpoint TEXT    Path to model checkpoint (.pth). Preferred for
                           config-from-checkpoint alignment.
  -t, --torchscript TEXT   Path to TorchScript model (.pt). Preferred for
                           frozen inference artifacts.
  -d, --device TEXT        Device for inference: cpu | cuda | cuda:N  [default: cpu]
  --preview                Print expected output names and exit without running
                           inference.
  --chunk-frames INT       If > 0, run inference in time chunks of this many
                           STFT frames to reduce VRAM. 0 disables.  [default: 0]
  --overlap-frames INT     Overlap (in STFT frames) between chunks when
                           --chunk-frames > 0.  [default: 0]
  --amp / --no-amp         Enable CUDA autocast (AMP) during inference to
                           reduce memory usage.  [default: no-amp]
  --potato                 Disable progress bars and force INFO logs.
  --help                   Show this message and exit.
```

### Model Loading

| Flag | File Type | When to Use |
|------|-----------|-------------|
| `-c, --checkpoint` | `.pth` | Preferred — derives STFT config from checkpoint metadata to prevent training/inference drift |
| `-t, --torchscript` | `.pt` | Use for frozen inference artifacts (uses default `InferenceConfig`) |

### Memory Optimization

| Option | Purpose |
|--------|---------|
| `--chunk-frames N` | Split the spectrogram into time chunks of N frames before feeding to the model. Reduces peak VRAM at the cost of slightly more compute. |
| `--overlap-frames N` | Overlap between adjacent chunks (must be < `--chunk-frames`). Uses linear crossfade blending to avoid seam artifacts. |
| `--amp` | Enables CUDA mixed-precision autocast. Only effective on CUDA devices. |

### Example Usage

```bash
# Basic separation with a checkpoint
stemmy separate -i song.wav -o output/ -c checkpoints/model.pth

# GPU inference with memory optimization
stemmy separate -i song.wav -o output/ -c model.pth -d cuda --amp --chunk-frames 256 --overlap-frames 32

# Preview output filenames without running inference
stemmy separate -i song.wav -o output/ --preview

# Minimal terminal output (CI-friendly)
stemmy separate -i song.wav -o output/ -c model.pth --potato
```

### Example Output

```text
Song Name: song.wav

Expected Output:
  output/
  ├── song_drums.wav
  ├── song_bass.wav
  ├── song_vocals.wav
  └── song_other.wav
```

---

## `stemmy dev train`

Runs the training entry point (`stemmy.train`) with sensible defaults and forwards any extra arguments.

**Usage:** `stemmy dev train [OPTIONS] [TRAIN_ARGS]...`

**Defaults applied automatically:**
- `--epochs 1`
- `--batch-size 4`
- `--time-frames 256`
- `--checkpoint-dir checkpoints`
- `--export-ts`
- `--data-root` from `TRAIN_DATA_ROOT` env var or `.env` file

```bash
# Quick training run with defaults
stemmy dev train

# Override epochs and batch size
stemmy dev train --epochs 10 --batch-size 8

# CI-friendly (no progress bars)
stemmy dev train --potato
```
