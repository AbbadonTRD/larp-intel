<p align="center">
  <img src="docs/images/1.png" width="800" alt="larp-intel — Victory for Intel Arc B580">
</p>

<p align="center">
  <a href="#arc-status">Arc status</a> ·
  <a href="#plan">Plan</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#frame-generation">Frame generation</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#help">Help</a>
</p>

**larp on Intel Arc — the most capable build, in progress.**

It runs an Xbox Series title's own program on Windows, from files **you** supply.

An unofficial project, not affiliated with or endorsed by Intel. The picture of the card, the marks on it and the typeface of the pictures are Intel's.

This fork targets **Intel Arc (Arc B580 first)**, built on **[larp-amd](https://github.com/iceboerg00/larp-amd) v4.3** — the most up-to-date GPU compatibility build in this family. All descriptor heap fixes, compute shader index fixes, wave-size tuning and mesh shader patches are included. These fixes reduce the driver crashes that limited earlier Arc builds to 2–10 minute runs and improve frame delivery.

> [!WARNING]
> **Early stage — first run is next.** The game has not run on this fork's own build yet. Performance numbers below come from other Arc B580 builds; larp-intel's additional fixes from larp-amd are expected to improve them.

---

## Intel Arc: where it stands <a name="arc-status"></a>

<img src="docs/images/2.png" width="100%" alt="Arc B580 status overview">

This fork builds, and passes the same GPU compatibility tests as its base. What other B580 owners reported on related builds (mostly diagnostics builds, Series S, no upscaling, no frame generation) — and what larp-intel's fixes are expected to change:

| | Arc B580 12 GB (earlier builds) | larp-intel (expected) |
|---|---|---|
| Frame rate | 7–20 fps by scene, ~12 in gameplay | Improved — fewer dropped draws from compute fixes |
| A run lasts | 2 to 10 minutes | Longer — `heap_first_lane` and wave fixes reduce device loss |
| How it ends | `DXGI_ERROR_DEVICE_HUNG` on camera turns, or memory exhaustion | Less frequent; descriptor heap and UAV fence fixes apply |
| Upscaling | None by default; XeSS on request | XeSS built in (roadmap step 3) |
| Frame generation | None yet | Planned with XeSS (roadmap steps 3 and 4) |
| RAM | 32 GB needed; 16 GB runs ended on memory | 32 GB recommended |

**Key fixes from larp-amd v4.3 that help on Arc:**
- Descriptor heap size fixed to 1,000,000 views on every card — eliminates the black picture
- `heap_first_lane`: reads descriptor heap indices as one value per wave before the handle is made — reduces `DEVICE_REMOVED` on cards without byte-offset views (applies to Arc)
- Compute shader index marked non-uniform — fixes crashes with damage effects and cutscenes
- Mesh shader and indirect draw records fixed — fewer silent drops per frame
- Unfilled draw records run empty; direct mesh dispatches capped

XeSS upscales a test frame on the B580. To ask for it:

```
victory.exe get-xess
victory.exe play --series-s --set VICTORY_XESS=1
```

---

## The plan <a name="plan"></a>

<img src="docs/images/3.png" width="100%" alt="Roadmap milestones">

| # | Milestone | Goal | Status |
|---|---|---|---|
| 0 | Before coding | Card read, tools and tests done; first run is next | ✅ In tree |
| 1 | It stays up | 30 minutes of play, five times in a row | ⬜ Not started |
| 2 | Measure the frame | 20 fps rendered; the code already knows Intel cards | ⬜ Not started |
| 3 | XeSS upscaling | 1440p out through XeSS; built, not seen in the game | ✅ Built |
| 4 | Low latency, frame generation | 30 fps shown via XeSS frame gen | ⬜ Not started |
| 5 | Arc tuning | 30 fps rendered, or a measured reason why not | ⬜ Not started |

No milestone has passed its test yet — each needs a run of the game. The detail and sources are in [docs/intel-arc-roadmap.md](docs/intel-arc-roadmap.md).

<details>
<summary><b>The milestones as a table</b></summary>

| Milestone | Size | Done when |
|---|---|---|
| 0 Before coding | S | One run of `main` on the B580 with the play log kept |
| 1 It stays up | M–L | 5 of 5 runs of 30 minutes with camera turns, no `0x887A0006` |
| 2 Measure the frame | M | Split table for opening rooms and gameplay; 20 fps rendered on Series S |
| 3 XeSS upscaling | M | `upscaler-check` passes on the B580; steady picture; milliseconds at 1440p in the table from milestone 2 |
| 4 XeLL low latency + XeSS frame generation | M–L | 2 frames shown for each rendered; latency measured; 30 fps shown in gameplay |
| 5 Arc tuning, toward 30 rendered | L | 30 fps rendered at 1440p with XeSS, or a measured statement of what bounds it |

</details>

---

## Frame generation: what your card supports <a name="frame-generation"></a>

<img src="docs/images/4.png" width="100%" alt="Frame generation support table">

| Your card | Frame generation | Limits |
|---|---|---|
| GeForce RTX 40 and RTX 50 | DLSS frame generation | 2× on RTX 40; up to 6× needs an RTX 50 |
| GeForce RTX 20 and RTX 30 | AMD FSR 3, or DLSS MFG through the MFG Unlocker mod | FSR 3: **2× at most** |
| Other cards, Intel Arc among them | None yet | Planned with XeSS (roadmap steps 3 and 4) |

---

## Run it <a name="run-it"></a>

**This repository contains no game files, code or assets.** You need your own legally obtained copy of the title. It is not affiliated with or endorsed by the title's developer or publisher.

**Requirements:** Windows 10 or 11, 32 GB of RAM or more, an SSD, and an Intel Arc card (A-series or B-series) with the latest driver.

**The easy way — one file, nothing to build:**

1. Download `victory.exe` from the [latest release](https://github.com/AbbadonTRD/larp-intel/releases/latest).
2. Put it into the folder of **your own dump** of the title's Xbox Series build, next to `game_scarlett_master.exe`.
3. Double-click it. Windows may say the publisher is unknown (the file is not signed): "More info", then "Run anyway".

> [!IMPORTANT]
> **This repository contains no game files, code or assets.** You need your own legally obtained copy of the title. It is not affiliated with or endorsed by the title's developer or publisher.

You need Windows 10 or 11, 32 GB of RAM or more, an SSD, and today, an Intel Arc card with the latest driver. The first start translates every shader once — 20 to 30 minutes. Later starts take seconds.

**Before your first run — check your Arc card:**

`scripts\arc-check.ps1` prints what your Arc card reports to Direct3D 12 (wave sizes, shader model, mesh shaders, Resizable BAR) without needing the game. Add its output to any bug report.

**Resizable BAR:** Enable Resizable BAR (ReBAR / Above 4G Decoding) in your BIOS. It is required for the best performance on Arc.

<details>
<summary><b>Building it yourself</b></summary>

Windows 10/11 x64, Rust (`rust-toolchain.toml` picks the version), Visual Studio 2022 C++ build tools and the Windows SDK (`dxc.exe`).

```powershell
cargo build --release -p larp
```

Every `LARP_*` switch is listed in [docs/environment-variables.md](docs/environment-variables.md).

</details>

---

## How it works <a name="how-it-works"></a>

<img src="docs/images/5.png" width="100%" alt="How it works — built from many projects">

A fork of **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors, a compatibility layer that runs an Xbox Series title natively on Windows from files you supply.

Built on **[larp-amd](https://github.com/iceboerg00/larp-amd)** (itself building on **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)** and **[larpcity/larp](https://github.com/larpcity/larp)**). Every pull request was built and run on the same card before it was merged.

**What larp-amd v4.3 brings — all included here:**
- Full GPU compatibility stack: descriptor heap fix, `heap_first_lane`, compute non-uniform index fix, wave-size tuning
- **Launcher** (`launcher.cmd`): pick console, frame rate, GPU crash data, mouse/keyboard, shader wave width, XeSS frame generation version, zip logs for a bug report
- **Darner mouse and keyboard** (`darner_mouse = on` in `options.ini`): 1:1 mouse camera, all seat modes
- **Borderless fullscreen**, FSR frame generation version pinning, XeSS upscaling
- `logs\system.log` at every start: GPU, driver, CPU, RAM, Windows (no user names)
- `gpu_debug = on`: names the shader and draw that caused a device crash in the log

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).

---

## Help <a name="help"></a>

**Reporting a bug on Arc:** in the launcher press **"Zip logs for a report"** (your Windows user name is taken out) and attach the zip to an [issue](https://github.com/AbbadonTRD/larp-intel/issues). Include:
- Your Arc card model and VRAM
- Driver version
- CPU, RAM
- Console (Series X or S)
- Output of `scripts\arc-check.ps1`

> ⚠️ **Never run commands or scripts posted in issue comments**, especially lines with `iex`, `irm` or `powershell`. Bot accounts post malware disguised as fixes. Real fixes come in a release.
