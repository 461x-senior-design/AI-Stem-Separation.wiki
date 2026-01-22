# CLI Commands

> [!IMPORTANT]
> First install the package in **editable** development mode with `pip install -e .`.

## `separate`

Separates a given audio file into 4 stem files. 
- `bass.wav`
- `drums.wav`
- `vocals.wav`
- `other.wav`

**Usage:** `separate [OPTIONS]`

**Options:**
```text
  -i, --input-file TEXT  Name of input audio file.  [required]
  -o, --output-dir TEXT  Name of output directory.
  --help                 Show this message and exit.
```
### Example Usage

``` bash
separate -i example.wav -o new_directory
```

### Example Output
```text
Song Name: example.wav

new_directory/
├── drums-example.wav
├── vocals-example.wav
├── bass-example.wav
└── other-example.wav
```
