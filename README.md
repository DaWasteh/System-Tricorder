# 📊 System Tricorder

> Real-time hardware monitoring dashboard for Windows, macOS, and Linux — 30 FPS, Light/Dark mode, system tray, cross-platform autostart, and a freely customisable tile layout.

![Version](https://img.shields.io/badge/version-2.8.1-00ff88?style=flat-square)
![Python](https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

![System Tricorder](image.png)

## ✨ Overview

System Tricorder monitors CPU load and per-thread topology, RAM, discrete and integrated GPUs, CPU/GPU power draw, and per-drive disk I/O at 30 FPS.

Tiles can be rearranged into arbitrary rows, recoloured individually, hidden, or restored, and sections can be collapsed. Layout, colours, theme, window geometry, tray, and autostart preferences are stored in `~/.tricorder_layout.json`.

## 🚀 Installation

Prebuilt packages for Windows, macOS, Ubuntu, Fedora, Arch Linux, Linux Mint, CachyOS, Kali Linux, and Debian are available on [GitHub Releases](https://github.com/DaWasteh/System-Tricorder/releases). Extract `.tar.gz` archives before running `SystemTricorder`. Unsigned macOS builds may require **right-click → Open** on first launch.

### Run from source

```bash
git clone https://github.com/DaWasteh/System-Tricorder.git
cd System-Tricorder
python3 -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS / Linux:     source .venv/bin/activate
python -m pip install -r requirements.txt
python system_tricorder.py
```

On Linux you can also launch via `./start_linux.sh`.

> **Platform telemetry:** Windows uses PDH (WDDM/VRAM/Energy Meter), AMD ADLX, NVML, and one-shot WMI/Registry inventory. Linux uses `psutil`, DRM sysfs/`fdinfo`, `powercap`/`hwmon`, `lspci`, and optional NVML. macOS currently monitors CPU, RAM, and disk I/O via `psutil`.

### Build a native package locally

```bash
python -m pip install -r requirements.txt pyinstaller
python .github/scripts/build_release.py --slug local
```

The built package is written to `release/`.

## ⚙️ System Tray, Autostart & CLI Flags

Click **⚙ Optionen** in the toolbar (or right-click the tray icon → **Optionen…**) to configure:

- **System Tray (`minimize_to_tray` / `close_to_tray`)** — optionally hide System Tricorder to the system tray when minimizing and/or when clicking the window close button (**×**). Left-clicking or double-clicking the tray icon restores the window; right-clicking opens show/hide, **Optionen…**, and **Beenden**.
- **Autostart on Login** — registers a per-user login entry without administrator rights:
  - **Windows:** `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (`SystemTricorder`, uses `pythonw.exe` when running from source)
  - **Linux:** `${XDG_CONFIG_HOME:-~/.config}/autostart/system-tricorder.desktop`
  - **macOS:** `~/Library/LaunchAgents/com.dawasteh.system-tricorder.plist`
- **Autostart Start Mode:**
  - **Normal** — restores the last saved window position and size
  - **Maximiert** (`--start-maximized`) — starts maximized
  - **Minimiert** (`--start-minimized`) — starts directly in the system tray if tray minimization is enabled, otherwise starts minimized in the taskbar

Supported startup flags: `--start-normal`, `--start-maximized` (`--maximized`), `--start-minimized` (`--minimized`), `--start-tray`, `--delay <secs>` (`0..=600`), `--install-autostart`, and `--uninstall-autostart`.

## 🎛️ Customising the Layout

Click **✏ Edit Layout** to rearrange tiles:

| Action | Control |
|--------|---------|
| Reorder tile | Drag onto the left or right half of another tile |
| Create new row | Drag onto a `── new row ──` bar between rows, or click **↵** on a tile |
| Append to row | Drag onto the `+` zone at the end of a row |
| Hide / restore tile | Click **×** on a tile / use **＋ Add Tile** |
| Tile colour | Right-click any tile in edit mode (spectrum, RGB, HEX, or reset) |
| Row height / reset | **‹ / ›** adjusts minimum row height; **↺ Reset** restores defaults |

The **Classic (3s) / Log (Session)** dropdown in the header (also available under **⚙ Optionen → Graph-Ansicht**) switches all tiles and CPU core graphs instantaneously between the classic 3-second 30 FPS rolling view and the full-session **logarithmic peak-preserving** view (plus `30s`, `120s`, and `5m` peak-preserving windows). Because the multi-tier log history records continuously in the background from startup, switching to **Log (Session)** immediately reveals the entire session history, peak veil, 0–6 s live-detail knee marker, and exact average/peak hover tooltips.

The **Darkmode / Lightmode** dropdown in the header switches themes immediately. Clicking a section header collapses or expands that section.

### In-app updates (**⬇ Update**)

| Installation | Behaviour |
|--------------|-----------|
| Git checkout | Checks GitHub and updates via `git pull --ff-only --autostash` (rebuilds checkout EXE on Windows when needed) |
| Standalone Windows EXE | Downloads `SystemTricorder-windows-x86_64.exe`, verifies size, SHA-256, file version and `--self-test`, then replaces and restarts with rollback backup |
| Standalone Python | Downloads verified `system_tricorder.py`, `requirements.txt`, and runtime icon from the latest release tag atomically |

Your `~/.tricorder_layout.json` is never overwritten by updates.

## 📐 Monitored Metrics

### Global Grid

| Tile | Metric | Source |
|------|--------|--------|
| CPU Gesamt | Total CPU utilisation | psutil |
| CPU · Leistungsaufnahme | CPU package/socket power (W) | Windows Energy Meter/RAPL; Linux powercap |
| DDR4 / DDR5 RAM | Used / total memory | psutil (+ WMI type detection on Windows) |
| iGPU | Integrated GPU utilisation | Windows PDH; Linux DRM/sysfs |
| GPU N · GPU | Overall driver-native GPU load | AMD ADLX / NVML / DRM |
| GPU N · 3D / Compute | Separate 3D and Compute sparklines | Windows PDH; Linux DRM fdinfo |
| GPU N · Copy | Copy Engine 0 + Copy Engine 1 | Windows PDH; Linux DRM fdinfo |
| GPU N · Video Codec | Video decode/encode utilisation | Windows PDH; Linux DRM fdinfo / NVML |
| GPU N · VRAM | Used / total VRAM | ADLX / NVML / PDH / sysfs |
| GPU N · Leistungsaufnahme | Board / chip power (W) | AMD ADLX; NVIDIA NVML; Linux hwmon |
| Drive X | Per-drive Read + Write MB/s (auto-scales to GB/s) | psutil |

### CPU Thread Topology

- **Intel Hybrid (P+E cores):** separate responsive grids for P-Cores and E-Cores
- **HT / SMT:** physical core and logical sibling paired in aligned columns
- **Single-thread cores:** uniform responsive grid

## 🗂️ Configuration (`~/.tricorder_layout.json`)

```json
{
  "version": "1.0",
  "theme": "dark",
  "minimize_to_tray": true,
  "close_to_tray": true,
  "autostart": true,
  "autostart_mode": "minimized",
  "min_row_h": 75,
  "tile_order": [
    "cpu_total", "ram", "cpu_power",
    "__row__",
    "gpu_0_total", "gpu_0_3d", "gpu_0_copy", "gpu_0_codec", "gpu_0_vram", "gpu_0_power",
    "__row__",
    "igpu",
    "__row__",
    "drive_PhysicalDrive0", "drive_PhysicalDrive1"
  ],
  "hidden_tiles": [],
  "tile_colors": {
    "cpu_total": "#8a5cff"
  }
}
```

Deleting `~/.tricorder_layout.json` resets all settings and saved window geometry.

## 🔬 Formal Verification (Lean 4)

Core algorithmic and transactional logic — tile layout & migration, standalone EXE & multi-file updater crash-safety, CPU power domain aggregation / RAPL wrap-around, and configuration sanitization — is formally specified and machine-checked in Lean 4 under [`formal/`](formal/README.md) (26 theorems, 0 `sorry`, standard axioms only) and coupled to `system_tricorder.py` via an executable Lean JSON oracle and Hypothesis differential tests in [`tests/test_formal_differential.py`](tests/test_formal_differential.py).

End-user packages and `requirements.txt` do not depend on Lean 4. See [`formal/README.md`](formal/README.md) for local build instructions and Trusted Computing Base (TCB) boundaries.

## 📋 Changelog

### v2.8.1

- **Classic ↔ Log View Switcher (`time_window`)** — added a header view selector (`Classic (3s)`, `Log (Session)`, plus `30s (Peak)`, `120s (Peak)`, `5m (Peak)`) and matching **Optionen → Graph-Ansicht** setting persisted to `~/.tricorder_layout.json` (schema-compatible with RustyTrace's integrated Tricorder)
- **Peak-Preserving Cascading Logarithmic History (`_LogTimeSeries`)** — records continuous multi-tier `(min, weighted avg, max)` history in the background across every global tile and CPU thread from launch, so switching to **Log (Session)** instantaneously displays the full session with anti-aliased projection, translucent peak veil, 0–6 s live-detail knee divider, overlap-free time-axis footer, top-left `Pk` badge, live `LOG · <span_lbl>` header pill, and exact `Ø / Peak` hover crosshair tooltips across Dark and Light modes

### v2.8.0

- **Fixed Wrong GPU VRAM on Multi-GPU + Intel iGPU Systems (e.g. RX 9070 XT showing 27 GB instead of 16 GB)** — `_windows_detect_dgpus()` now resolves dedicated VRAM from authoritative DXGI `IDXGIAdapter1::GetDesc1()` (`DedicatedVideoMemory`) matched by PCI DeviceId/name first, filters virtual adapters and integrated GPUs out of the Registry `qwMemorySize` fallback (recent Intel iGPU drivers write 27+ GB of shared RAM there), handles signed 32-bit COM `AdapterRAM` overflow, sorts discrete GPUs deterministically by actual VRAM descending, falls back directly to DXGI when WMI is unavailable, and avoids spawning a phantom `"GPU"` tile on iGPU-only Windows laptops
- **Parity Sync with RustyTrace Integrated Tricorder** — fixed Windows PDH GPU engine `'3d'` hex-LUID substring bug (now splits strictly on `engtype_`), aligned multi-PID/multi-engine aggregation with Windows Task Manager (sum PIDs per engine capped at 100%, max across distinct engines), skipped iGPU LUID when merging VRAM cache and refreshed it on TDR, excluded TCC GPUs from WDDM NVML binding, fixed 3-tier hybrid CPU topology (`eff < max_eff` keeps E + LP-E cores) plus `GetSystemCpuSetInformation` cross-check, Linux Intel hybrid PMU masks, multi-socket keying & true non-adjacent HT/SMT sibling pairing, switched Linux `fdinfo` to `time.monotonic()` with `TB`/`TiB` parsing, added numeric Windows drive sorting and DDR3/LPDDR4/LPDDR5 detection
- **UX, Power Saving & Hover Tooltips** — paused background telemetry & sensor pollers while hidden in the system tray, added interactive sparkline hover crosshair tooltips showing exact raw values (`%`, `W`, `GB`, `MB/s`), improved Lightmode contrast for factory sparklines (preserving exact user-entered HEX colors), added `--delay <secs>` (`0..=600`) & `--install-autostart`/`--uninstall-autostart` CLI support + Options spinbox, persisted collapsed section states (`global_collapsed` / `cpu_collapsed`), added off-screen monitor restore guard, added row-break/hide actions to edit-mode tile context menu, added Select All/None + scroll + count badge to Add Tiles, added "Reset all custom tile colors" in Options, and fixed `RowDropZone` hover `+` color & redundant `GPUCodecTile` label update

### v2.7.9

- **Lean 4 Formal Verification & Differential Testing** — formally proved 26 theorems (0 `sorry`, standard axioms only) across layout/migration (`Layout.lean`), standalone EXE & multi-file updater crash-safety (`Updater.lean`), CPU power domain aggregation / RAPL wrap-around (`Power.lean`), and configuration sanitization (`Config.lean`), coupled to `system_tricorder.py` via an executable Lean JSON oracle and Hypothesis differential tests in CI (`formal-verify`)
- **Core Reliability Hardening** — clamped Linux aggregate disk I/O counters and switched the Linux monitor loop to `time.monotonic()`, added stale-data expiry to the Windows disk poller, introduced a total configuration sanitizer (preventing crashes on corrupt `min_row_h` values), guarded `TileGrid` sentinel/unknown-tile operations, deduplicated duplicate PDH power instances, and hardened EXE backup preservation and multi-file source rollback

### v2.7.8

- **Minimize & Close to System Tray** — new options in **⚙ Optionen** hide System Tricorder to the system tray when minimizing and/or clicking **×**, with a tray icon menu to restore, open options, or quit cleanly without losing saved window placement
- **Cross-Platform Autostart** — native per-user autostart support for Windows (`HKCU\...\Run`), Linux (`~/.config/autostart/system-tricorder.desktop`), and macOS (`~/Library/LaunchAgents/com.dawasteh.system-tricorder.plist`)
- **Configurable Start Mode** — autostart (and CLI flags `--start-minimized`, `--start-maximized`, `--start-normal`, `--start-tray`) can launch normal, maximized, or minimized directly into the system tray

### v2.7.7

- **No more UI freezes under heavy load** — moved ADLX, NVML, Energy Meter, GPU memory, and disk I/O polling onto dedicated sensor threads so a stalling GPU driver no longer blocks the rest of the dashboard
- **Smooth 30 FPS under load** — switched to a precise UI timer and elevated process/sensor thread priority on Windows; fixed ADLX DLL unload for safe reconnects after driver resets

### v2.7.6

- **Per-tile custom colours** — right-click any tile in edit mode to pick a colour via spectrum/RGB/HEX or restore its default colour
- **Light & Dark mode** — live theme switcher in the header (including native Windows titlebar theming) and a responsive clock/date display

### v2.7.5

- **Standalone in-app updater** — **⬇ Update** now works for standalone Windows EXEs (SHA-256, file-version, and self-test verified with rollback) and non-Git Python installs in addition to Git checkouts

### v2.7.1 – v2.7.4

- **Scale-to-fit responsive window** — compact 640×360 minimum size without scrollbars, flicker-free resizing, High-DPI fix, and full vertical space usage when maximized/fullscreen
- **Separate GPU total & engine tiles** — fixed row-move edge cases, factory layout reset, and AMD Ryzen CPU power detection (including per-core RAPL fallback)

### v2.7

- **AMD ADLX & power telemetry** — driver-native Radeon load/VRAM, per-GPU board/chip watts (ADLX/NVML/hwmon), CPU package watts (RAPL/powercap), and removal of live WMI from the 30 FPS loop

<details>
<summary>Older releases (v0.1 – v2.1)</summary>

- **v2.1** — GPU TDR/LUID recovery, multi-GPU identical-card handling, NVIDIA TCC support, lazy WMI connect, Intel Arc detection
- **v2.0** — Custom app icon and prebuilt Windows executable
- **v1.9** — In-app **⬇ Update** button (idea by [nextscript](https://github.com/nextscript))
- **v1.8** — Linux multi-GPU (DRM sysfs/`fdinfo`/NVML) and physical-disk drive tiles
- **v1.0 – v1.1** — Video Codec Engine tile and accurate hardware-only iGPU detection
- **v0.8** — PyQt5 → PyQt6 migration
- **v0.5 – v0.7** — Free-form row layout, 30 FPS batched sparkline rendering, atomic config writes, logging
- **v0.1 – v0.4** — Initial release, multi-GPU, hybrid/HT CPU topology, collapsible sections, edit mode, per-drive tiles

</details>

## 🙏 Thanks & License

Thanks to [nextscript](https://github.com/nextscript) for the update-button idea.

MIT — do whatever you want with it.
