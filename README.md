# atlas-100-deshimmer

**Glass remover** · Reduce narrow spectral shimmer with inpainting.

![Atlas 100 Glass remover CLAP editor with Start, Depth, Width and Smooth controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [TheApeMachine/deshimmer](https://github.com/TheApeMachine/deshimmer) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Real-time FFT restoration to strip AI/Suno metallic shimmer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-100-deshimmer/releases) page:

- **Linux (`x86_64`)**: `atlas-100-deshimmer-linux-x86_64.clap.tar.gz` — extract `atlas-100-deshimmer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-100-deshimmer-macos-arm64.clap.tar.gz` — extract `atlas-100-deshimmer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=100 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_100_deshimmer.so` to `atlas-100-deshimmer.clap`.
On macOS, package `target/release/libatlas_100_deshimmer.dylib` into `atlas-100-deshimmer.clap/Contents/MacOS/atlas-100-deshimmer`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
