# Development and verification

## Supported development targets

The source tree has a capture backend for Windows. Release and routine CI targets are:

| Target | Support and packaging |
| --- | --- |
| Windows x64 | GitHub-hosted Windows 2025 CI, NSIS installer, and portable release executable |
| Linux / Windows arm64 / macOS | Not supported or published by this repository |

The generic non-Windows capture module intentionally returns an unsupported-platform error; icon assets for other Tauri targets do not imply application support.

## Prerequisites

- Git
- Node.js 26.13.1 and npm 11 (matching CI; dependencies are locked by `package-lock.json`)
- Rust 1.100.0 with the target from `rust-toolchain.toml`
- [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/)

Windows additionally needs Visual Studio Build Tools with the Desktop development with C++ workload and WebView2.

## Development run

```powershell
git clone https://github.com/kwexz/GigaAM-Desktop.git
cd GigaAM-Desktop
npm ci
npm run tauri dev
```

`npm run tauri dev` starts Vite HMR and rebuilds the Rust backend. `npm run dev` also exposes the separate experimental browser mode; its limitations are documented in [WEB_CURRENT_SUPPORT.md](WEB_CURRENT_SUPPORT.md).

On first launch, click **Download** in the model banner. See [MODEL.md](MODEL.md) for the exact files, installation path, and offline preparation.

## Checks and tests

Run from the repository root:

```powershell
npm ci
npm run check
npm test
npm run build
cargo test --locked --manifest-path src-tauri/Cargo.toml --lib
cargo test --locked --manifest-path src-tauri/Cargo.toml --features inference-spike --bin inference-spike
cargo check --locked --manifest-path src-tauri/Cargo.toml --bin gigaam-desktop
```

- `npm run check` runs Svelte/TypeScript diagnostics.
- `npm test` runs focused Svelte UI tests with mocked Tauri boundaries: first-run model state, language switching, history/transcript selection, file import, and live-recording command arguments.
- `npm run build` verifies the static frontend production build.
- Rust library tests cover domain behaviour, storage/recovery, export formats, chunking/live scanner logic, and model-manifest validation without downloading model binaries.
- The `inference-spike` test target compiles/tests the optional diagnostic binary; it does not claim a quality or performance benchmark.
- `cargo check` validates the desktop binary.

## Packages

Windows:

```powershell
npm run tauri build -- --bundles nsis -- --locked
```

The NSIS installer is written below `src-tauri/target/release/bundle/nsis/`; the release executable is `src-tauri/target/release/gigaam-desktop.exe`.

## CI and releases

`.github/workflows/build.yml` runs on every push and pull request using GitHub-hosted Windows runners, running frontend diagnostics, UI tests, production frontend builds, Rust tests/checks, and building the NSIS bundle.

`.github/workflows/release.yml` runs only for `v*` tags:

- Windows: repeats key checks and publishes NSIS plus the portable executable.

Current Windows artifacts are unsigned, as stated in the workflow's release body. Do not describe them as signed until an actual signing step is present and an Authenticode check succeeds.

## Troubleshooting

- **Model banner remains visible:** retry the download on a stable connection. A partial staging generation is not treated as installed. Details are in [MODEL.md](MODEL.md).
- **Windows capture is silent:** check the selected/default capture device and whether the render device is active. Diagnostics are in `%APPDATA%\ru.gigaam.desktop\gigaam-debug.log`.
- **A job is marked Interrupted:** this is expected recovery after the process exits during work; use retry from history.
- **A media container opens but audio decoding fails:** support depends on the audio codecs enabled through Symphonia; a listed container does not imply every codec variant inside it is decodable.
