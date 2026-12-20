<p align="center">
  <img src="assets/artwork/final.jpg" alt="Securitas project artwork" width="300">
</p>

<h1 align="center">Securitas</h1>

<p align="center">Xbox Series compatibility layer for Windows x64, focused on AMD Radeon GPUs.</p>

Securitas targets stable **30 FPS**, consistent frame pacing and near-console visual quality. The project focuses on smooth gameplay while driving through dense areas, with responsive texture streaming and reliable rendering.

## Current status

Securitas is in development. The runtime source baseline has been built and verified on Windows. The project's performance target still requires gameplay validation in a stable release.

## Implemented capabilities

- [x] AMD RDNA rendering support with lighting, shadow and ray-tracing compatibility fixes.
- [x] FSR upscaling, version selection, frame generation and XeSS upscaling.
- [x] Configurable pipeline preloading and compilation worker counts.
- [x] Texture memory budgeting, resource paging and runtime memory telemetry.
- [x] Hardware-aware graphics presets and AMD driver detection.
- [x] Configurable display settings, keyboard bindings and script hook support.
- [x] Diagnostic logging, performance overlays and crash minidumps.
- [x] CodeRabbit review integration and GitHub Actions lint checks.

## Build the runtime

Use Windows x64 with [rustup](https://rustup.rs/), Visual Studio Build Tools with MSVC x64, and the Windows SDK with the x64 DirectX Shader Compiler (DXC). The [toolchain file](rust-toolchain.toml) pins Rust 1.98.1. Run these commands from the repository root in a fresh PowerShell session.

```powershell
$env:RUSTFLAGS = '-C target-cpu=x86-64-v3'
$env:CARGO_PROFILE_RELEASE_LTO = 'fat'
$env:CARGO_PROFILE_RELEASE_CODEGEN_UNITS = '1'
cargo build --release --locked -p larp --target x86_64-pc-windows-msvc
if ($LASTEXITCODE -ne 0) { throw 'Runtime build failed' }
.\target\x86_64-pc-windows-msvc\release\vodka.exe --version
```

The current source still builds the inherited executable, `vodka.exe`. The version command checks CLI startup. Use the Git commit to identify the source.

**Before running the game**, back up existing saves and keep test configuration and caches separate from the working installation. Game files, saves, caches and profiling captures stay outside Git.

## Contributing

[Runtime](apps/larp/) · [Rust crates](crates/) · [Launcher](launcher/) · [Build scripts](scripts/)

Create a short-lived feature branch from `main` and submit a pull request. Address CodeRabbit review findings and pass applicable GitHub CI checks before merging. Stable releases come from `main` after combined gameplay and milestone testing.

## Credits

Securitas began as a fork of VODKA-RDNA and builds on the work of these open-source projects and their contributors.

- [VGLALALA and VODKA-RDNA contributors](https://github.com/VGLALALA/vodka-rdna) — the source foundation and AMD Radeon compatibility work.
- [skuza and VODKA contributors](https://github.com/skuza-oss/vodka) — runtime architecture, rendering, shader translation and performance improvements.
- [larp-amd](https://git.gtahub.st/github/iceboerg00--larp-amd), [larp](https://github.com/larpcity/larp) and [VIctory](https://github.com/Marvisak/VIctory) — underlying compatibility layer and inherited AMD fixes.

Additional inherited contributors and their work are documented in the [original upstream credits](https://github.com/VGLALALA/vodka-rdna/blob/20b03d55a2f4e34706585714f9836d8be279c4a4/README.md) and [upstream changelog](CHANGELOG.md).

Securitas retains the [GPL-3.0-or-later license](LICENSE) and third-party copyright and license notices. Each binary release will provide access to the complete corresponding source and build scripts.
