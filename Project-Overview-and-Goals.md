# **Project Overview**

DJs and music producers all over the world are constantly looking for clean stems--isolated  vocals, melodies, drums--to use in their projects. Non-LLM solutions such as phase inversion or frequency isolation often produce unwanted artifacts or less-than-ideal isolations. Whether you're looking for a soul vocal to chop and use in a boom-bap loop or a bassline to recycle as a motif in your jungle set, clean stem separation is crucial.

Recent advancements in deep learning research have allowed us to leverage a U-Net convolutional neural network architecture to separate high-quality stems from stereo mixes. This will be a powerful tool for musicians, producers, DJs, and hobbyists alike.

Our overall project goal is to deliver a working command-line stem separation tool that takes a user-provided audio file and outputs four separated tracks (vocals, drums, bass, and other) to an output folder (current working directory by default, or optional override via --output). The deliverable includes the complete pipeline from input audio through preprocessing, model inference, and audio reconstruction, with reliable handling of common failure cases (missing input, unsupported format, unwritable output path).

## MVP (Minimum Viable Product) features:

- CLI workflow: ai-stem separate <input_audio> [--output <output_dir>] with Linux-style flags.
Flags include both long and short forms for each supported option (i.e. --output and -o, --help and -h).

- Supported inputs: accept standard audio formats (WAV/MP3/FLAC).

- Outputs: generate vocals.wav, drums.wav, bass.wav, and other.wav in the output folder.

- Processing: run the full separation pipeline (preprocessing → inference → reconstruction → saving outputs).

- User feedback: show progress during processing so the user can see that the program is running.

## What will not be included?

- No expansion beyond four stems (vocals, drums, bass, other).
- No GUI / web deployment / cloud deployment. CLI tool only.
- No text-to-audio.
- Any additional advanced features beyond the core separation workflow are deferred as possible stretch goals until after the MVP is stable.

## Which major Requirements/Stories/Use-cases/Tasks will be satisfied this term?
- This term completes the four-stem CLI workflow end-to-end: take one audio input, run separation, and export vocals, drums, bass, and other. The team will implement the full pipeline needed to produce outputs reliably and demonstrate the tool in a working state suitable for future testing and refinement.

