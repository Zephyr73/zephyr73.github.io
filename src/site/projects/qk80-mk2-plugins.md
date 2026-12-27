---
layout: base.njk
permalink: /projects/qk80-mk2-plugins/
title: QK80 MK2 Live Display App & Plugins
description: Portable native Rust desktop app (iced 0.14 tiny-skia GUI + system tray), full-parity CLI, Python plugin SDK (qk80_sdk), GitHub-powered Marketplace, and 8 official live widgets for the QK80 MK2 "Live" custom firmware. Features pure-Rust LZO1X compression, self-healing dirty-rect diffing, authenticated localhost IPC, schema-driven hot-reloadable plugin configs, and automated CI/CD registry publishing.
repo: https://github.com/Zephyr73/qk80mk2-plugins
category: Rust & Python • Desktop App & Plugin Platform
date: 2026-12-27
skills:
  - Rust
  - Python
  - Serial
  - CLI
  - JSON
  - Windows
tags: project
---

# QK80 MK2 Live Display App & Plugins

An MIT-licensed portable native desktop app (`qk80-app.exe` + `qk80.exe` CLI), Python plugin SDK (`qk80_sdk`), and GitHub-powered plugin Marketplace for streaming real-time widgets to the **[QK80 MK2 `"Live"` custom firmware](/projects/qk80-mk2-custom-firmware/)** with zero QSPI flash wear.

Open source: [github.com/Zephyr73/qk80mk2-plugins](https://github.com/Zephyr73/qk80mk2-plugins) (MIT License)

> **QK80 MK2 Ecosystem:** All plugins target the `"Live"` SRAM theme (zero flash wear, zero bricking risk).
>
> - **[QK80 MK2 Live Display Custom Firmware](/projects/qk80-mk2-custom-firmware/)** — Flash once onto the AT32F435 display MCU and switch to **Themes → Live**.
> - **[QK80 MK2 Keyboard SDK](/projects/qk80-mk2/)** — Stock USB CDC/HID uploader, `PROTOCOL.md`, and complete dual-MCU `FIRMWARE.md` reference.

---

## Official Plugin Gallery (320×172 Live Previews)

|                                                      Music (`music`)                                                       |                                               Steam (`steam`)                                               |                                                     Weather (`weather`)                                                      |                                           Volume (`volume`)                                           |
| :------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------: |
| ![Music now-playing plugin with album art and glowing dotted progress bar](/assets/img/projects/qk80mk2-plugins/music.png) | ![Steam active game cover art, AppID, and session playtime](/assets/img/projects/qk80mk2-plugins/steam.png) | ![Weather current conditions, vector icon, and 9-hour Open-Meteo forecast](/assets/img/projects/qk80mk2-plugins/weather.png) | ![Windows master volume and per-app audio VU meters](/assets/img/projects/qk80mk2-plugins/volume.png) |

|                                              Ticker (`ticker`)                                               |                                                Pet (`pet`)                                                |                                             Telemetry (`telemetry`)                                             |                                            Hello (`hello`)                                             |
| :----------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------: |
| ![Rotating stock and crypto ticker with intraday sparkline](/assets/img/projects/qk80mk2-plugins/ticker.png) | ![Pixel-art Tamagotchi pet with animations and status bars](/assets/img/projects/qk80mk2-plugins/pet.png) | ![Live CPU sparkline, NVIDIA GPU temp/VRAM, and RAM meters](/assets/img/projects/qk80mk2-plugins/telemetry.png) | ![Minimal starter clock with animated SRAM status bar](/assets/img/projects/qk80mk2-plugins/hello.png) |

---

## Executive Summary & Key Capabilities

Driving a 320×172 keyboard display shouldn't require a 250 MB Electron wrapper or manual Python scripts in background terminals. This platform splits cleanly into a **tiny, pure-Rust native host** and **isolated Python plugins**:

- **Zero-Bloat Portable Native App (`iced` 0.14 `tiny-skia`):** Pure Rust with no Electron, Chromium, or WebView2. Closing the window leaves only a minimal system tray daemon managing the USB CDC stream, with optional Windows login startup (`HKCU\...\Run --tray`).
- **100% CLI & GUI Parity (`qk80.exe` + `qk80-app.exe`):** Dual Windows subsystems (`SUBSYSTEM:CONSOLE` and `SUBSYSTEM:WINDOWS`) share 100% of logic through `qk80-core` — run standalone CLI commands directly from PowerShell or remote-control the running tray daemon over authenticated localhost IPC.
- **GitHub-Powered Plugin Marketplace:** Fetches `registry.json` with `ETag` caching, caches `320×172` previews, verifies `SHA-256` digests with Zip Slip-safe extraction, and installs/updates community plugins with **no app update required**.
- **Schema-Driven Live Configs:** Plugins declare `config_schema` in `plugin.json`; both the GUI and CLI auto-generate controls with live hot-reload (e.g., switching `music` across 6 anodized QK80 MK2 keyboard colorways: `obsidian`, `blue`, `white`, `silver`, `pink`, `tea`).
- **Isolated Python Subprocess Runtime (`qk80_sdk`):** Plugin crashes never take down the USB host, stray `print()` statements never corrupt binary frames, and built-in `FontChain` (multilingual TTF/TTC fallback) + `MarqueeRenderer` utilities handle crisp 320×172 typography out of the box.

---

## Included Plugins

| Plugin          | Default FPS | Configurable Options                  | Highlights                                                                                                                                                    |
| :-------------- | :---------: | :------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`music`**     |    `4.0`    | `theme`                               | Windows SMTC now-playing card, 108×108 album art, glowing dotted progress bar, multilingual `FontChain`, carousel marquee, and 10 s track-switch grace buffer |
| **`steam`**     |    `1.0`    | `theme`                               | Active Steam game detection, cover art fetch, AppID badge, and live session playtime                                                                          |
| **`weather`**   |    `0.5`    | `city`, `units`, `theme`              | Current temperature, vector weather icons, and 9-hour forecast via keyless Open-Meteo                                                                         |
| **`volume`**    |    `8.0`    | `theme`, `auto_hide`                  | Windows master volume, per-app audio sessions, and live segmented VU meters                                                                                   |
| **`ticker`**    |    `1.0`    | `symbols`, `cycle_seconds`            | Rotating stock & crypto price cards with intraday sparklines                                                                                                  |
| **`pet`**       |    `6.0`    | `pet_name`, `theme`, `sleep_at_night` | Pixel-art Tamagotchi pet with bounce/blink animations, night sleep cycle, and persistent age                                                                  |
| **`telemetry`** |    `1.0`    | `theme`, `temp_unit`                  | Live CPU load sparkline, NVIDIA GPU temp/VRAM (or Disk fallback), and RAM usage                                                                               |
| **`hello`**     |    `4.0`    | —                                     | Minimal starter clock template demonstrating `LivePlugin`                                                                                                     |

---

## System Architecture (`app/` Rust Workspace + `sdk/`)

```text
app/crates/
├── qk80-core   Shared pure-Rust engine:
│               • protocol.rs     IAMT framing, CRC-16/CCITT-FALSE, RGB24→RGB565 LE
│               • lzo1x.rs        Strict LZO1X compressor (exact 0x11 0x00 0x00 EOF)
│               • canvas.rs       Dirty-rect bounding box, dedup, staging-budget guard
│               • transport.rs    USB CDC (0x514B:0x4D02), Master v1.1.1 header-only 0xE1
│               • marketplace.rs  ETag registry fetch, SHA-256 verify, Zip Slip-safe unpack
│               • plugin_host.rs  Embedded qk80_sdk (include_str!), CREATE_NO_WINDOW runner
│               • ipc.rs / daemon.rs  Authenticated 127.0.0.1 JSON-lines IPC + USB worker
├── qk80-cli    qk80.exe          Console CLI (standalone USB or daemon remote control)
└── qk80-gui    qk80-app.exe      Native iced 0.14 tiny-skia GUI + system tray daemon
```

### Key Architectural Decisions

- **Pure-Rust Wire Engine:** Both `lzo1x.rs` and `canvas.rs` mirror the PLC firmware's exact constraints — strict `0x11 0x00 0x00` EOF framing, `align4(12 + comp_len) + w*h*2 <= 114,688` staging-buffer budgeting, and `full_rect_threshold = 0.35` (promoting large dirty rects to full frames). Periodic 5-second keyframes are disabled by default (`keyframe_interval: None`), relying on firmware `v1.1.1-live.1.1.0`'s SRAM canvas preservation across Menu open/close.
- **Portable-First Data Layout:** `AppPaths::resolve()` checks `QK80_DATA_DIR`, then `<exe_dir>/data` (when `portable.txt` is present or the folder is writable outside `Program Files`), falling back to OS config directories. Atomic JSON writes persist `app.json` and per-plugin configs, while `qk80_sdk` is embedded directly inside the Rust binary via `include_str!` and extracted on demand.
- **Authenticated Localhost IPC:** The tray daemon binds `127.0.0.1:0` and writes `{pid, port, token}` (random 128-bit token) into `data/daemon.lock`, giving single-instance enforcement and secure CLI ↔ GUI control.
- **Custom Industrial Monochrome UI:** Uses a custom `iced` palette (`#0A0B0D` background, `#FF4B3E` red accent, explicit `0px` square-corner overrides on cards, buttons, toggles, sliders, and pick-lists) with centered window launch and an embedded icon via `winresource`.

---

## Plugin Authoring & Zero-Friction Marketplace CI/CD

Contributing a new plugin requires **no manual registry editing**:

1. Copy `templates/python-starter/` → `plugins/<your-id>/` and implement `LivePlugin` (`render()` returns a `320×172` Pillow `Image`).
2. Render a preview and validate locally:
   ```powershell
   .venv\Scripts\python.exe runner.py <your-id> --preview plugins/<your-id>/preview.png
   .venv\Scripts\python.exe scripts/build_registry.py --check
   .venv\Scripts\python.exe -m pytest -v
   ```
3. Open a PR and merge to `main`.

### Decoupled Two-Track Release Automation

| Track                             | Source of Truth                                  | GitHub Actions Automation                                                                                                                                                                                                                                                                                            |
| :-------------------------------- | :----------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Portable App & SDK (`v0.2.0`)** | `app/Cargo.toml` (`[workspace.package] version`) | `release-app.yml` runs only on `app/**`, `sdk/python/**`, or packaging changes — builds optimized LTO/stripped Windows binaries (`opt-level = 3` for `tiny-skia`, `cosmic-text`, `image`, `flate2`, `qk80-core`), bundles `qk80-live-v<version>-windows-x64.zip` + `SHA256SUMS.txt`, and publishes a GitHub Release. |
| **Marketplace Plugins**           | `plugins/<id>/plugin.json`                       | `publish-registry.yml` runs on `plugins/**` changes — packages deterministic `<id>-<version>.zip` archives to `registry-latest`, computes `SHA-256` digests, and commits updated `registry.json` so existing GUI users see updates immediately.                                                                      |

---

## CLI & Developer Workflow

```powershell
# Standalone CLI (no GUI or background service required)
qk80.exe list
qk80.exe ports
qk80.exe market list
qk80.exe config music set theme=blue
qk80.exe preview music --set theme=white --out scratch/music_white.png
qk80.exe run music --verbose

# Build & test the Rust workspace
cargo test --manifest-path app/Cargo.toml --workspace
powershell -ExecutionPolicy Bypass -File scripts/package_portable.ps1
```

---

## Technical Competencies Demonstrated

- **Cross-Language Systems Architecture (Rust + Python):** Designing a pure-Rust USB/compression/IPC core (`qk80-core`) driving isolated Python subprocess plugins over a structured `stdin`/`stdout` bridge.
- **Native Desktop & Tray Engineering:** Dual-subsystem Windows binaries (`qk80-app.exe` + `qk80.exe`), `iced` 0.14 (`tiny-skia`) custom monochrome theming, portable storage resolution, and authenticated localhost IPC.
- **High-Throughput Display Streaming:** Pure-Rust LZO1X encoding, tight dirty-rect bounding-box diffing, staging-buffer budget enforcement, and zero-artifact frame pacing over 64-byte USB CDC packets.
- **Plugin Platform & Marketplace Security:** Schema-driven dynamic UI/CLI configuration, `ETag`-cached GitHub registry fetching, `SHA-256` artifact verification, Zip Slip-safe extraction, and decoupled two-track CI/CD releases.
