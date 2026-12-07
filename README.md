# larp-intel

larp is a compatibility layer that runs Xbox Series titles natively on Windows, from files you supply. **larp-intel** is a fork of it optimised for **Intel Arc** cards (Arc A-series, Arc B-series), and it also works on AMD and NVIDIA.

**This repository contains no game files, code or assets.** You supply your own. larp-intel is not affiliated with or endorsed by any game developer or publisher.

**[⬇ Download the latest release](https://github.com/AbbadonTRD/larp-intel/releases/latest)** — one zip, ready to run.

---

## Quick start

1. **Unpack** the zip into a new, empty folder. Updating? Use a new folder too and copy your old `data\` folder into it (your saves and settings).
2. **Open `launcher.cmd`.**
3. On the **Start** tab: **Browse...** to the folder with your files, then press **"Use the recommended settings for this PC"**.
4. Press **Start game**.

The first start builds the shaders for your card once. That takes 10–30 minutes, and the panel at the top counts it; nothing is frozen. Later starts take seconds.

While running: **F10** opens the graphics settings (the same as the launcher's Graphics tab), **F9** shows the frame rate and memory use.

| Your card | Console the launcher picks |
|---|---|
| 12 GB or more (Arc B580 12 GB, A770 16 GB, B770 16 GB) | Xbox Series X: the full picture |
| 8 GB (Arc A770 8 GB, A750, A580) | Xbox Series S: lower detail, textures one level down |
| 6 GB (Arc A380) | Xbox Series S: lower detail, textures one level down |

Laptops and PCs with both an Arc dGPU and Intel Iris Xe iGPU: in **Windows Settings → System → Display → Graphics**, set `bin\larp.exe` to **High performance** (uses your Arc card, not the iGPU).

**Resizable BAR:** enable Resizable BAR (ReBAR / Above 4G Decoding) in your BIOS for best performance on Arc.

---

## The launcher

| Tab | What is there |
|---|---|
| **Start** | Folder with your files, recommended settings for your PC, console, language |
| **Graphics** | Resolution (ultrawide included), display, frame-rate cap, upscaler, frame generation, low latency, detail |
| **Controls** | Mouse and keyboard, button prompts (key caps, PlayStation, Xbox), your keys |
| **Problems** | One fix per symptom, expert settings apart, one button back to the defaults |

Every setting says what it does under it. Options that do nothing on your card are hidden.

**Frame generation:** Intel XeSS 2x by default, on every card. FSR 2x is one pick away.

---

## Something goes wrong?

| Symptom | What to do |
|---|---|
| Crash while the shaders are built | Update to the latest Intel Arc driver. If the crash persists, set **Problems → Shader wave width → 32**. |
| Crash right after the shaders, or later: `exit -2005270523` (the graphics card lost) | Keep **Problems → GPU crash data** on: larp learns from the crash and the next start avoids it. Still happening? Send the logs. |
| Short stutters while driving | Make sure **Resizable BAR** is enabled in BIOS. Then try **Problems → Pipeline wait → 8 ms**. |
| Black or corrupted visuals, broken lighting | Update to the latest Intel Arc driver (27.20.100.xxx or newer). |
| XeSS frame generation stutters, flickers or shows artefacts | Switch to **FSR frame generation** in the Graphics tab, or turn frame generation off. |
| "memory allocation of ... bytes failed" | Set Windows' page file to "System managed" (larp needs about 11 GB) |
| Intel HD, Iris Xe (non-Arc) or GTX 10 cards | Not supported: mesh shaders are needed (Arc A-series / RTX 2000 or newer) |

**Reporting a bug:** in the launcher press **"Zip logs for a report"** (your Windows user name is taken out) and attach the zip to an [issue](https://github.com/AbbadonTRD/larp-intel/issues), with your card, driver version, CPU, RAM and the console you play as.

> ⚠️ **Never run commands or scripts posted in issue comments**, especially lines with `iex`, `irm` or `powershell`. Bot accounts post malware here disguised as fixes. Real fixes come in a release.

---

## Building from source

Windows 10/11 x64, Rust (`rust-toolchain.toml` picks the version), Visual Studio 2022 C++ build tools and the Windows SDK (`dxc.exe`).

```powershell
cargo build --release -p larp
```

Copy `target\release\larp.exe` into the `bin\` folder of a release package. Every `LARP_*` switch is listed in [docs/environment-variables.md](docs/environment-variables.md).

---

## Credits and license

- **[larp](https://github.com/larpcity/larp)**, **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)** and **[larp-amd](https://github.com/iceboerg00/larp-amd)** — the forks this one builds on, with their contributors.
- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors, the base of larp.
- **[Darner](https://github.com/tyr0nsur/Darner)** (DualSense, button prompts, mouse camera) and **MrEikka/jaxe** (RX 6000 fixes).
- Everyone whose pull requests are in larp-amd: see the [contributors](https://github.com/iceboerg00/larp-amd/graphs/contributors) and each release's notes.

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
