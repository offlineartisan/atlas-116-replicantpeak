# atlas-116-replicantpeak

**Folded summit** · Shape folded oscillators with an OTA filter and diode saturation.

![Atlas 116 Folded summit CLAP editor with Shape, Density, Detune and Fold controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [DanimanX/ReplicantPeak](https://github.com/DanimanX/ReplicantPeak) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Novation Peak-inspired wavetable synth embedding an ARM Cortex-M4 Unicorn emulator to run real firmware `.syx`

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-116-replicantpeak/releases) page:

- **Linux (`x86_64`)**: `atlas-116-replicantpeak-linux-x86_64.clap.tar.gz` — extract `atlas-116-replicantpeak.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-116-replicantpeak-macos-arm64.clap.tar.gz` — extract `atlas-116-replicantpeak.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=116 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_116_replicantpeak.so` to `atlas-116-replicantpeak.clap`.
On macOS, package `target/release/libatlas_116_replicantpeak.dylib` into `atlas-116-replicantpeak.clap/Contents/MacOS/atlas-116-replicantpeak`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
