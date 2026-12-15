# Securitas-RDNA

A personal Windows x64 fork of [VODKA-RDNA](https://github.com/VGLALALA/vodka-rdna) for the Radeon RX 7700 XT. The goal is a steady **30 FPS** while driving across the map, with textures arriving on time and the existing image quality intact.

**[Project plan](PLAN.md)** · [Benchmark route](PLAN.md#benchmark-route) · [Upstream guide](https://github.com/VGLALALA/vodka-rdna/blob/20b03d55a2f4e34706585714f9836d8be279c4a4/README.md)

## Current status

The unmodified runtime builds and starts on the target PC. The locked workspace check and GitHub lint checks passed. **Gameplay performance is still unmeasured.** The first investigation will look at CPU saturation near Jason’s house, late textures at highway speeds and hitches near the military base.

| Target PC | Configuration |
| --- | --- |
| Processor | Intel Core i5-12400F · 6 cores, 12 threads |
| Graphics | Radeon RX 7700 XT · RDNA 3 · 12 GB VRAM |
| Memory and storage | 16 GB DDR4-3200 (2 × 8 GB) · NVMe SSD |
| Display | 1920 × 1080 · FSR Ultra Quality |
| Frame pacing | RTSS cap at 30 FPS · 33.33 ms per frame · frame generation off |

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

The version command checks that the CLI starts. It prints the Cargo package version. Use the Git commit to identify the source. The original build is tagged `personal-baseline-0` at `20b03d55a2f4` (VODKA-RDNA `v1.4.1-pre.2`).

**Before running the game**, isolate the test configuration, saves and caches. A separate checkout can still share the launcher's AppData directory or use an existing `data` folder beside the game. Keep the working installation intact and use your own copy of the game. Game files, saves, caches and profiling captures stay outside Git.

## Where to work

[Runtime](apps/larp/) · [Rust crates](crates/) · [Launcher](launcher/) · [Build scripts](scripts/)

Start changes on `develop`. Promote verified changes to `main`. Keep `baseline/rdna` and `personal-baseline-0` fixed for comparisons.

<a id="using-it-from-vodkas-guide"></a>

## Upstream documentation and credits

The [original English guide](https://github.com/VGLALALA/vodka-rdna/blob/20b03d55a2f4e34706585714f9836d8be279c4a4/README.md#using-it-from-vodkas-guide), [简体中文](README.zh-CN.md) and [changelog](CHANGELOG.md) describe the inherited project. The [project plan](PLAN.md) tracks Securitas-RDNA work.

Securitas-RDNA builds on [VGLALALA’s VODKA-RDNA](https://github.com/VGLALALA/vodka-rdna), [skuza’s VODKA](https://github.com/skuza-oss/vodka) and the Xbox Series compatibility layer developed by the larp and VIctory communities. The project retains the [GPL-3.0-or-later license](LICENSE) and third-party notices.

<details>
<summary>Original license notes and contributor credits from VODKA-RDNA</summary>

vodka-rdna is licensed under **GPL-3.0-or-later**, as VODKA is. Third-party source retains its upstream notices. Publish each binary release alongside equivalent access to the complete corresponding source for that exact build at no additional charge, including its build scripts, shader sources, and launcher sources when applicable. See [LICENSE](LICENSE) and [GPLv3 section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6).

- **VODKA**, by skuza and contributors, is what this fork is: everything here but the AMD changes above is theirs. [skuza-oss/vodka](https://github.com/skuza-oss/vodka).
- **larpcity/larp**'s AMD builds, **iceboerg00/larp-amd** and **ReVictory-RDNA3** provided the AMD workarounds ported here. [larpcity/larp](https://github.com/larpcity/larp), [ReVictory-RDNA3](https://github.com/VGLALALA/ReVictory-RDNA3).
- **VIctory**, by Marvisak and contributors, provides the original Xbox Series compatibility layer. [VIctory](https://github.com/Marvisak/VIctory).
- **XCL**, by ivall and contributors, served as a reference for title behavior. The resulting fixes were written in VIctory's code. [XCL](https://github.com/ivall/xcl).
- **Darner**, by TrustNo1 and contributors, provided mouse and keyboard bindings, 1:1 mouse look, map and menu hooks, and post-processing shader/hook strips (`depth_of_field`, `vignette`, `aim_vignette`, `dark_edges`, originally by way of VIda and ZiZc3's VI-Patch) ported from `v2026.12.04.01`. Darner also provided the benchmark baseline. [Darner](https://git.gtahub.st/TrustNo1/Darner).
- **larp (CNF build)** and its contributors provided the direct source base for this fork. [CNF-larp-GTA-6](https://github.com/roystonfernz21/CNF-larp-GTA-6).
- **Community Enhanced larp** (`gamingwithhomie/larp`) and its contributors provided several ported correctness, stability, performance, and screen-effect toggles (save recovery, indirect-record validation, BC7 dictionary decoding, GPU buffer sync/readback, `Wait32BitValueX` mask, Chapter 1 hang fix, upload deduplication, VRAM/RT/query optimizations, and PR #591 screen-effect wiring). [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp).
- **VI-Ultrawide**, by outcome, provides ultrawide and any-resolution support with a scaled HUD (v0.1.9, built in as `crates/larp-ultrawide`). [outcome/VI-Ultrawide](https://github.com/outcome/VI-Ultrawide).
- **Universal MFG-Unlocker** (`dashdogy/MFG-Unlocker`), downloaded on demand with pinned SHA-256 verification by the launcher and `scripts/get-runtimes.ps1`, unlocks native Streamline DLSS Frame Generation on RTX 20/30/40 GPUs. [dashdogy/MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker).
- **OceanDrive**, by SpaYco and contributors (GPL-3.0), provided async depth-tested geometry / depth-only / shadow / quad-mask PSO compilation, slow PSO stall diagnostics, Series S native TAAU upscaler fallback, and automatic NVIDIA shader-heap profile setup. [OceanDrive](https://oceanport.site/SpaYco/OceanDrive).
- **Upstream `larpcity/larp`** contributors (GPL-3.0-or-later) provided dozens of ported CPU/GPU/DXR/shader/correctness improvements integrated across `v0.3.0`–`v0.4.0` (including `#930`, `#1017`, `#1092`, `#1127`, `#1140`, `#1400`, `#1403`, `#1418`, `#1432`, `#1436`, `#1437`, `#1444`, `#1447`, `#1459`, `#1465`, `#1477`, `#1526`, `#1549`, `#1585`, `#1640`, `#1679`, `#1684`, `#1700`, `#1712`, `#1713`, `#1716`, `#1717`, `#1719`, `#1735`, `#1755`, `#1769`, `#1774`, `#1818`, `#1820`, `#1837`, `#1860`, `#1864`, `#1874`, `#1965`, `#2458`, `#3096`, `#3121`, `#3145`, `#3251`, `#3531`). [larpcity/larp](https://github.com/larpcity/larp).
- **GIMZZY** (`GimzzyLarpSrcV3.0.0`, GPL-3.0-or-later) provided the audio crackling fix suite (MMCSS `"Pro Audio"` + `THREAD_PRIORITY_TIME_CRITICAL`, x86_64 MXCSR FTZ+DAZ denormal flushing, 60 ms XMA decoded-ahead lead buffer, pooled XMA/Opus buffers, non-blocking refill, 50 ms dry-hold), RAM/VRAM leak & settle-hitch cures (`drivercache` NVIDIA DXCache working-set trimmer, `sweepfree`, `cardwait`, placed-view shape ring & descriptor normalization), GPU overlap/RT improvements (`sendprep`, `placeline`, `cullfirst`, `LARP_RT_FAST_TRACE`), and `larp-shader` passes (`meshexact`, `interphigh`, `f16native`).
- **DropItLikeItsHot** (`RicerBoy/DropItLikeItsHot`, GPL-3.0-or-later), **MiniXS** (`Androtim/MiniXS`, GPL-3.0-or-later), and **Boxon** (`CaullenOmdahl/Boxon`, GPL-3.0-or-later) provided `LARP_FILLED_LEVELS` (`#764`), the `descriptor::remake` / `with_host_or_pending` fixes (`#469`/`#471`), 64-way address-striped `watch.rs` + 4 KiB dirty tracking + 2 MiB `cold_skip` + hybrid `frame.rs` spin-sleep + dynamic MMCSS `"Games"` worker boost (`MiniXS #482`).

Scheduling, pipeline retention and long-frame diagnostics incorporate work from [recompdev/Tequila v0.1.0](https://github.com/recompdev/tequila/tree/b1bafc74a939a183e36f98b175cb277c15a50b1f) under the GNU GPL.

</details>
