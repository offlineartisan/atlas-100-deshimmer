# atlas-100-deshimmer

**Glass remover** · Reduce narrow spectral shimmer with inpainting.

![Atlas 100 Glass remover Bench Instrument CLAP editor with Start, Depth, Width and Smooth controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [TheApeMachine/deshimmer](https://github.com/TheApeMachine/deshimmer) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Bench Instrument UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Real-time FFT restoration to strip AI/Suno metallic shimmer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-100-deshimmer/releases) page:

- **Linux (`x86_64`)**: `atlas-100-deshimmer-linux-x86_64.clap.tar.gz` — extract `atlas-100-deshimmer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-100-deshimmer-macos-arm64.clap.tar.gz` — extract `atlas-100-deshimmer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Bench Instrument** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
