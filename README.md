# atlas-044-toneshifteq

**Pencil curve** · Sketch an equalization curve and fit bands to it.

![Atlas 044 Pencil curve CLAP editor with Depth, Tilt, Shift and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [brummer10/ToneShiftEQ](https://github.com/brummer10/ToneShiftEQ) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 12-band corrective & mastering equalizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-044-toneshifteq/releases) page:

- **Linux (`x86_64`)**: `atlas-044-toneshifteq-linux-x86_64.clap.tar.gz` — extract `atlas-044-toneshifteq.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-044-toneshifteq-macos-arm64.clap.tar.gz` — extract `atlas-044-toneshifteq.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=44 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_044_toneshifteq.so` to `atlas-044-toneshifteq.clap`.
On macOS, package `target/release/libatlas_044_toneshifteq.dylib` into `atlas-044-toneshifteq.clap/Contents/MacOS/atlas-044-toneshifteq`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
