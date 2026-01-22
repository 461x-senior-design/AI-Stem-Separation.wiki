# CI/CD Pipeline

## Current Status

- ✅ **Phase 1 (Sprint 1)**: Linting + basic tests - **COMPLETE**
- 🔜 **Phase 2 (Sprint 2)**: Unit tests (when modules are implemented)
- 📋 **Phase 3 (Sprint 3)**: Integration tests (future)

**Active Workflow**: `.github/workflows/ci.yml` ✅

---

## What's Running Now

Our CI pipeline runs automatically on every push and pull request to `main`, `dev`, and `feature/*` branches:

```
GitHub Actions - CI Pipeline (~2 minutes)
├─ Lint with Ruff (check for syntax errors)
├─ Lint with Ruff (check all rules, warnings only)
├─ Check formatting with Ruff  
└─ Run pytest tests
```

**View pipeline runs**: `https://github.com/YOUR_USERNAME/AI-Stem-Separation/actions`

---

## Current Workflow Configuration

**File**: `.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main, dev, feature/* ]
  pull_request:
    branches: [ main, dev ]

jobs:
  quality-check:
    name: Code Quality & Tests
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.9'
        cache: 'pip'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install ruff pytest
    
    - name: Lint with Ruff
      run: |
        ruff check . --select=E9,F63,F7,F82  # Fail on errors
        ruff check . --exit-zero              # Show warnings only
    
    - name: Check formatting with Ruff
      run: ruff format --check .
    
    - name: Run tests
      run: pytest tests/ -v
```

---

## Local Development Commands

### Before Committing

```bash
# Check for linting errors
ruff check .

# Auto-fix linting issues
ruff check . --fix

# Check if code is formatted correctly
ruff format --check .

# Auto-format code
ruff format .

# Run tests
pytest tests/ -v

# Install current project in editable dev mode
pip install -e .
```

### Run Complete Local CI Check

```bash
# Run everything CI runs (in order)
ruff check . --select=E9,F63,F7,F82
ruff check . --exit-zero
ruff format --check .
pytest tests/ -v
```

---

## Configuration Files

### `ruff.toml`

```toml
line-length = 100

[lint]
select = ["E", "F", "I"]  # pycodestyle, pyflakes, isort
ignore = []

[format]
quote-style = "double"
indent-style = "space"
```

### `requirements.txt` (CI dependencies)

```txt
# Development tools
pytest>=7.4.0
pytest-cov>=4.1.0
ruff>=0.1.0
```

### `pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "stemmy"
version = "0.1.0"
description = "4-stem audio source separation using U-Net."
readme = "README.md"
requires-python = ">=3.9"
dependencies = [
  "torch>=2.0.0",
  "torchaudio>=2.0.0",
  "librosa>=0.10.0",
  "soundfile>=0.12.0",
  "numpy>=1.24.0",
  "scipy>=1.10.0",
  "click>=8.1.0",
  "rich>=13.0.0",
]

[project.scripts]
separate = "tool.cli:separate"
```

---

## Phase 2: Unit Tests (Sprint 2)

**Status**: 🔜 Waiting for implementation of `src/models/`, `src/preprocessing/`, `cli/`

### When modules are ready, add:

**Tests**:
- `tests/test_preprocessing.py` - STFT/ISTFT validation
- `tests/test_model.py` - U-Net shape and gradient tests  
- `tests/test_cli.py` - CLI command tests

**Update workflow** to add coverage:
```yaml
- name: Run tests with coverage
  run: pytest tests/ -v --cov=src --cov-report=term
```

---

## Phase 3: Integration Tests (Sprint 3)

**Status**: 📋 Future

End-to-end tests: audio input → model inference → stem output files

---

## Timeline

| Sprint | What | Status | Files |
|--------|------|--------|-------|
| **Sprint 1** | Linting + basic tests | ✅ **COMPLETE** | `ci.yml`, `ruff.toml`, `test_imports.py` |
| **Sprint 2** | Unit tests | 🔜 Waiting for modules | `test_preprocessing.py`, `test_model.py`, `test_cli.py` |
| **Sprint 3** | Integration tests | 📋 Future | `test_integration.py` |

---

## Troubleshooting

### CI Fails on Linting

```bash
# Fix locally
ruff check . --fix
ruff format .
git add -u
git commit -m "Fix linting issues"
git push
```

### CI Fails on Tests

```bash
# Run tests locally to debug
pytest tests/ -v

# Run specific test
pytest tests/test_imports.py -v

# Run with verbose output
pytest tests/ -vv
```

### Need to Skip CI for a Commit

```bash
git commit -m "Update docs [skip ci]"
```

### View CI Logs

1. Go to `https://github.com/YOUR_USERNAME/AI-Stem-Separation/actions`
2. Click on the failed workflow run
3. Click on the job name to see logs
4. Expand failed steps to see error details

---

## Additional Resources

- **Ruff Documentation**: https://docs.astral.sh/ruff/
- **GitHub Actions Docs**: https://docs.github.com/en/actions
- **pytest Documentation**: https://docs.pytest.org/

