---
layout: base.njk
permalink: /projects/sonycompanion/
title: SonyCompanion
description: An open-source, zero-cloud, pure-FOSS Android companion app for Sony Alpha, ZV, Cinema Line, and Cyber-shot cameras. Written in Kotlin with Jetpack Compose, it delivers BLE GPS geotagging and Wi-Fi wake, 30fps PC Remote Live View with Touch AF, non-blocking dual-slot SD media transfers over Wi-Fi (PTP/IP + SSH port 22) or USB-C OTG, Creative Looks and 25-parameter Picture Profiles with a linear-light + OKLCH color preview engine, developer protocol diagnostics, and SHA-256 + certificate-verified in-app GitHub Release updates.
repo: https://github.com/Zephyr73/SonyCompanion
category: Kotlin • Android & Hardware
date: 2026-12-22
skills:
  - Kotlin
  - Android
  - Jetpack Compose
  - BLE
  - PTP/IP
  - Reverse Engineering
  - Room
  - JSON
tags: project
---

# SonyCompanion

An open-source, zero-cloud, pure-FOSS (GNU GPL v3.0) native Android companion app for Sony Alpha, ZV, Cinema Line, and Cyber-shot cameras (`ILCE-`, `ILME-`, `ZV-`, `DSC-`, `NEX-`, `SLT-`, and `SONY` bodies), built and hardware-verified extensively on the **ILCE-6700 / α6700**. Targeting Android 10 (API 29) through Android 16 (`compileSdk = 36`), it communicates directly with camera hardware over Bluetooth LE, Wi-Fi PTP/IP (with SSH Access Authentication on port `22`), and USB-C OTG — no Sony cloud account, Google Play Services, or telemetry SDKs required.

Open source: [github.com/Zephyr73/SonyCompanion](https://github.com/Zephyr73/SonyCompanion) (GNU GPL v3.0)

---

## What It Does

- **Bluetooth Link, GPS Geotagging & Wi-Fi Wake:** Pair over BLE, stream phone GPS coordinates in the background, wake the camera's Wi-Fi AP on demand, and monitor BLE, Wi-Fi, and USB-C Remote links from one **Connect** hub.
- **30fps PC Remote Live View:** Real-time viewfinder over Wi-Fi or USB-C with Touch AF, live exposure/AF/WB HUD controls, remote shutter/video triggers, and an adaptive landscape rail.
- **Non-Blocking Dual-Slot Media Transfer:** Browse both SD card slots newest-first without locking the camera from shooting, inspect EXIF metadata and pinch-to-zoom previews, and stream full-resolution JPEG/RAW/video directly into Android `MediaStore`.
- **Creative Looks & 25-Parameter Picture Profiles Studio:** Create, preview with a linear-light + OKLCH color simulator and live tone curve, back up to JSON, and apply looks/profiles + White Balance with 1-tap blocker recovery and Undo.
- **Built-In Protocol Diagnostics & Verified Updates:** Channel-scoped BLE/USB/Wi-Fi telemetry, live `0x9209` camera property probes with privacy-redacted exports, and SHA-256 + certificate-verified GitHub Release updates.

---

## Screenshots

|                                                      Connect                                                      |                                                           Live                                                           |                                                    Transfer                                                     |
| :---------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------: |
| ![Connect tab showing BLE link, GPS sync, and Wi-Fi Remote status](/assets/img/projects/sonycompanion/camera.png) | ![Live tab showing PC Remote EVF viewfinder with grid and shutter controls](/assets/img/projects/sonycompanion/live.png) | ![Transfer tab showing format filter and SD card scan trigger](/assets/img/projects/sonycompanion/transfer.png) |

|                                                                      Looks                                                                       |                                                               Settings                                                                |
| :----------------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------: |
| ![Looks tab showing Creative Looks, Profile toggle, filter dropdown, and 10-swatch preview strips](/assets/img/projects/sonycompanion/looks.png) | ![Settings tab showing camera, JSON backup, updater, diagnostics, and guide options](/assets/img/projects/sonycompanion/settings.png) |

---

## Executive Summary & Problem Statement

Sony's official mobile workflow ties basic camera utilities — GPS geotagging, Wi-Fi media transfer, remote live view, and look presets — to a cloud-backed app. SonyCompanion replaces that with a local-first, zero-telemetry Android client that speaks directly to the camera's wireless and wired protocols.

### Why Not Wrap Sony's CrSDK?

Sony's Camera Remote SDK (`CrSDK`) ships pre-compiled C++ binaries (`libCr_Core.so`) built for desktop Windows, macOS, and Linux (`glibc` + desktop `libusb`). Android uses `Bionic` libc and sandboxed `UsbManager` file descriptors, so `libCr_Core.so` cannot run natively without heavy userspace emulation (which breaks OTG permissions without root and introduces startup overhead).

Instead, SonyCompanion uses CrSDK strictly as an API and property reference — never committing proprietary headers or binaries to the repository — and implements Sony's BLE GATT, PTP/IP, SSH-tunneled Access Authentication, USB Host bulk PTP, `RemoteTransfer`, Live View, Creative Look, and Picture Profile protocols directly in native Kotlin.

```text
+--------------------------------------------------------------------------------------------------+
|                                        SYSTEM OVERVIEW                                           |
+-----------------------+------------------------------------+-------------------------------------+
| Layer                 | Technology Stack                   | Role / Highlight                    |
+-----------------------+------------------------------------+-------------------------------------+
| Platform              | Kotlin 2.1.21, Jetpack Compose     | BOM 2025.05.00, AGP 8.10.1, Java 21 |
|                       | compileSdk 36, minSdk 29           | R8 minification + Baseline Profiles |
| Transports            | BLE GATT, PTP/IP (:15740)          | SSH port 22 via JSch (0.2.24) TOFU  |
|                       | USB Host Bulk PTP                  | Zero temp-file MediaStore streaming |
| Concurrency           | MediaSessionActor                  | 3-tier priority scheduler           |
|                       | SonyRemoteSession                  | Mutual-exclusion PTP slot handoff   |
|                       | CameraSessionHost                  | (exclusive single-session control)  |
| Persistence           | Room 2.7.1 (schema v5)             | v4 SAF JSON backups ("wt" truncate) |
|                       | AndroidKeyStore AES-256-GCM        | Encrypted Wi-Fi/SSH credentials     |
| Color Preview Engine  | Linear-light + OKLab / OKLCH       | Official Sony PP OETFs + 10-swatch  |
|                       |                                    | strip + live mini tone-curve graph  |
| FOSS & Quality Gates  | Zero GMS / Firebase / Billing      | Pure CameraX + ZXing QR scanner     |
|                       | Detekt + Compose rules + Lint      | 33 test suites, .apk.sha256 releases|
+-----------------------+------------------------------------+-------------------------------------+
```

---

## System Architecture & Concurrency

The project is organized as a 5-module Gradle build wired with a `build-logic/` composite build (`sonycompanion.android.application`, `sonycompanion.android.library`, `sonycompanion.android.compose`, `sonycompanion.jvm.library`, `sonycompanion.android.room`), configuration cache enabled, and a pure-JVM domain module with zero Android framework dependencies.

```text
          ┌──────────────────────────────┐
          │            :app              │  Compose UI, MainViewModel, LocationSyncService,
          │  (com.sonycompanion.app)     │  AppUpdater, SecretPrefsCipher, SonyQrParser
          └──────┬───────┬───────┬───────┘
                 │       │       │
        ┌────────┘       │       └────────┐
        ▼                ▼                ▼
  ┌───────────┐   ┌─────────────┐   ┌───────────┐
  │ :core:ble │   │ :core:ptp   │   │:core:db   │  Room v5, Daos, StarterPresets,
  │           │   │             │   │           │  PresetBackupCodec (v4)
  └─────┬─────┘   └──────┬──────┘   └─────┬─────┘
        │                │                │
        └────────────────┼────────────────┘
                         ▼
                 ┌───────────────┐
                 │  :core:model  │  Pure Kotlin @Serializable models,
                 └───────────────┘  SonyJson & AppDispatchers
```

| Module           | Dependencies                                   | Responsibility                                                                                                                                                                                                                                                                                                                                                         |
| :--------------- | :--------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `:core:model`    | Pure Kotlin JVM (`kotlinx.serialization.json`) | Shared `@Serializable` domain & diagnostics models (`CreativeLookPreset`, `PictureProfilePreset`, `DiagnosticsModels`), `SonyJson`, `AppDispatchers`, and `runCatchingCancellable`.                                                                                                                                                                                    |
| `:core:database` | `:core:model`, Room `2.7.1` (KSP)              | `SonyCompanionDatabase` (schema v5 with exported JSON schemas and migrations v1–v5), DAOs, `StarterPresets`, and v4 `PresetBackupCodec` (with v1–v3 compatibility).                                                                                                                                                                                                    |
| `:core:ble`      | `:core:model`                                  | Sony `0x012D` BLE scanner, `BleGattQueue`, `SonyBleLocationChannel` (`8000DD00`), `SonyBleWifiWakeController` (`8000CC00`), `BleCredentialParser`, and `SonyGpsPayloadEncoder`.                                                                                                                                                                                        |
| `:core:ptp`      | `:core:model`                                  | `PtpIpSession` (TCP `15740` + JSch SSH `22`), `PtpIpDiscovery`, `UsbPtpSession` (bulk transfers), `SonySdioProtocol`, `MediaSessionActor`, `SonyRemoteSession`, `SonyLiveViewParser`, `SonyExtPropParser`, `SonyCameraColorGuard`, `SonyCreativeLookApplier`, `SonyPictureProfileApplier`, `SonyWhiteBalanceApplier`, `MediaMetadataExtractor`, and `MediaStoreSaver`. |
| `:app`           | All `:core:*` modules                          | `AppContainer` DI, `MainViewModel` + 6 domain controllers, `LocationSyncService`, `AppUpdater` + `UpdateInstallReceiver`, `SecretPrefsCipher`, `QrScannerDialog` (CameraX + ZXing), `SonyColorMath` / `SonyLookColorSimulator`, and modular 5-tab Compose UI.                                                                                                          |

### State Management & Per-Tab Scoping

`MainViewModel` (`AndroidViewModel`) delegates domain logic to six focused internal controllers sharing a `CameraSessionHost` interface:

- `CameraConnectionController` — BLE pairing, Wi-Fi Direct/Shared LAN/QR orchestration, SSH Port 22 TOFU, USB OTG attach/permission lifecycle, and connection preferences.
- `LiveViewController` — PC Remote EVF frame stream, exposure/AF HUD state, mode/dial gating, Touch AF reticle, and throttled (`500 ms`) FPS/latency telemetry.
- `TransferController` — Active transport (`USB`/`WIFI`), off-thread `TransferCatalogPipeline` (`Dispatchers.Default`), selection state, and bounded `MediaBitmapStore` previews.
- `LooksController` — Room-backed Creative Looks and Picture Profiles, camera readiness checks, blocker modal resolution, and pre-apply Undo baselines.
- `DiagnosticsController` — In-place BLE scans, cancellable USB/Wi-Fi readiness & `0x9209` property probes, SSH `known_hosts` management, and lazy `diagnosticEntries` ring buffer (`WhileSubscribed(5_000L)`).
- `UpdateController` — GitHub Release checks, SHA-256 verification, download progress, and `PackageInstaller` install outcomes.

Each tab (`CameraTabRoute`, `LiveTabRoute`, `TransferTabRoute`, `LooksTabRoute`, `SettingsTabRoute`) collects only its own `StateFlow` via `collectAsStateWithLifecycle()`, preventing emissions on one tab from recomposing the root navigation shell or unrelated tabs.

### Single-Session Concurrency (`MediaSessionActor`)

Sony Alpha cameras enforce strict single-session transport constraints: Wi-Fi PTP/IP permits **only one** active `InitCommand` session at a time (a second socket fails with `PTP/IP InitCommand failed (type=5)`), and USB Host binds one exclusive `UsbDeviceConnection.claimInterface(..., true)` handle per session.

To eliminate session collisions and UI stalls, `MediaSessionActor` runs a single-threaded event loop (`SonyMediaActor`) owning one persistent `PtpEndpoint` with a **3-tier priority scheduler**:

1. **Priority 1 (`immediateQueue` — Immediate):** Session start/reattach tasks, viewer previews (`0x923E` type `2` screennail followed by full JPEG or `512 KB` RAW EXIF slice, checking cancellation between steps so rapid `HorizontalPager` swipes drop stale work), and batch downloads streaming directly into `MediaStore`.
2. **Priority 2 (`visibleItemsRef` — Viewport):** Fetches thumbnails (`0x923E` type `1` or `0x100A`) strictly for handles currently visible in `TransferScreen`'s `LazyVerticalGrid`, backed by `MediaThumbnailCache` (`24 MB` in-memory `LruCache` + `64 MB` disk LRU in `cacheDir/media_thumbs` with in-memory size tracking).
3. **Priority 3 (Background Catalog):** Chunked metadata pagination (`0x923B`/`0x923C` in newest-first 8-date windows of 100 items, or 24-handle MTP chunks), yielding back to Priority 1 and 2 after every chunk.

Whenever the user switches to **Live View**, applies a **Creative Look / Picture Profile**, runs a **Diagnostics** probe, or disconnects Wi-Fi, controllers call `host.prepareExclusivePtpSession()` to cleanly release the camera's single PTP slot. Returning to **Transfer** and tapping a photo or **Import** transparently calls `reattachEndpoint` without wiping or re-scanning the already-loaded catalog.

---

## Protocol Engineering & Hardware Findings

### 1. Bluetooth LE, Wi-Fi Handover & Live GPS (`:core:ble`, `LocationSyncService`)

- **Sony `0x012D` Discovery:** `SonyBleScanner` filters Bluetooth SIG Company ID `0x012D` and parses both observed manufacturer TLV encodings (`[tag, 0x00, value]` and `[tag, len, bytes...]`), reading tag `0x21` (power/Wi-Fi handover flags) and tag `0x22` (pairing screen active). Bonded-device matching is camera-agnostic across `ILCE-`, `ILME-`, `ZV-`, `DSC-`, `NEX-`, `SLT-`, and `SONY`.
- **GPS Location Linkage (`8000DD00`):** Reads `0xDD21` to determine whether the camera requires timezone/DST fields (`95`-byte vs `89`-byte big-endian payload), writes `0xDD30` (lock) and `0xDD31` (enable), and streams UTC coordinates via `0xDD11` (`SonyGpsPayloadEncoder`). An `AtomicBoolean` (`isGpsWriteInFlight`) prevents slow BLE links from queuing stale packets.
- **Battery & Foreground Service Hygiene:** `LocationSyncService` uses `START_NOT_STICKY`, API 31+ `FUSED_PROVIDER` (`5 m` displacement filter, `15 s` keepalive), `400 ms` throttled notification updates, and Android 14+ safe `foregroundServiceType` (passing only `FOREGROUND_SERVICE_TYPE_CONNECTED_DEVICE` when location permission is absent).
- **Wi-Fi Wake (`8000CC00`):** Subscribes to `0xCC03`/`0xCC09` notifications, writes `0xCC08 = [0x01]` to wake the camera AP, and strips Sony's 3-byte binary prefix from `0xCC06` (SSID), `0xCC07` (password), `0xCC0A`/`0xCC0B` (firmware/model), and `0xCC0C` (BSSID). If the camera returns `ATT 0x9D` (body never pre-approved for remote connection), the app surfaces a targeted prompt guiding the user to _Cnct./PC Remote_.
- **Reliability Fixes:** Dual bond detection (`ACTION_BOND_STATE_CHANGED` + polling `startBondWatch`) with a `1,500 ms` MTU fallback resolved a post-pairing stall. Bounded reconnect (`maxAttempts = 3`, `5 s` timeout, `autoConnect = false`) stops battery-draining background hunting when the camera is off, immediately calls `gatt.close()` to avoid Android's 32-slot GATT exhaustion (`status=133`), and skips retries on peer power-off (`status=19`).

### 2. Wi-Fi Modes, Pure-FOSS QR Scanning & SSH Access Authentication

All three Wi-Fi connection modes live together on the **Connect** tab alongside BLE pairing/GPS sync and an automatic **USB-C Remote** status card when a camera is attached over OTG (other tabs show a clean modal pointing back to **Connect** instead of duplicating credential UI):

1. **Wake via Bluetooth:** Uses `WifiNetworkSpecifier` (with `NET_CAPABILITY_INTERNET` removed) and explicitly passes `network.socketFactory` to both `Socket` and `JSch` so Android doesn't silently route `192.168.122.1` over cellular mobile data.
2. **Pure-FOSS QR Scanner (`QrScannerDialog`):** Replaced the proprietary Google Play Services code scanner with an in-app **CameraX (`1.5.3`) + ZXing (`3.5.4`)** scanner featuring 16:9 luma analysis, dark/inverted matrix fallback, torch toggle, and unified permission prompts. `SonyQrParser` parses both Sony's custom `W01:S:...;P:...;C:...;M:...;` format and standard `WIFI:` codes.
3. **Shared Wi-Fi / Hotspot Auto-Discovery (`"auto"`):** Probes `192.168.122.1`, SSDP M-SEARCH (`ScalarWebAPI`), and a parallel `/24` sweep across active local IPv4 interfaces while skipping VPN/cellular adapters (`tun*`, `tap*`, `wg*`, `tailscale*`, `rmnet*`, `ccmni*`). Passive BLE credential emissions never overwrite `"auto"` when Shared Wi-Fi is selected.

**Live-verified α6700 Access Authentication behavior:** On BLE-woken **Wi-Fi Direct (`192.168.122.1`)**, the α6700 leaves direct PTP/IP port `15740` open and port `22` closed even when _Access Authen._ is enabled (isolated behind its WPA2 passphrase). On **Shared Wi-Fi / LAN / Hotspot**, _Access Authen. = On_ closes port `15740` and requires an SSH tunnel on port **`22`**. `PtpIpSession` probes both ports, connects via JSch with TOFU host-key pinning (`filesDir/ssh_known_hosts`) whenever port `22` is open, forwards `127.0.0.1:15740`, and reports the **actual** transport used (`SSH_TUNNEL` vs `DIRECT_PTPIP`) via `PtpIpSession.lastTransportMode`. Release builds preserve reflection-loaded JSch cipher/KEX classes via `-keep class com.jcraft.jsch.** { *; }`.

### 3. PC Remote Live View (`SonyRemoteSession`, `SonyLiveViewParser`)

- **30fps Viewfinder Streaming (`0xFFFFC002`):** Runs on a dedicated `SonyRemoteActor` thread negotiating Sony's SDIO v2/v3 handshake (`0x9201`/`0x9202`). `SonyLiveViewParser.extractJpegSlice` extracts a zero-copy `JpegSlice` without duplicating ~100 KB buffers per frame.
- **Zero-Recomposition Frame Pipeline:** `LiveViewController` decodes frames into a triple-buffered `inBitmap` pool and publishes them on an isolated `liveViewFrame: StateFlow<LiveViewFrameBitmap>`, collected exclusively by `ViewfinderBitmapLayer` so exposure HUD widgets never recompose on frame ticks.
- **Event-Driven Property Sync:** Asynchronous PTP/IP `PKT_EVENT` notifications (`0xC203` / `0x4006`) and USB Interrupt IN events wake `SonyRemoteActor` for immediate `0x9209` refreshes, allowing idle polling to drop from `1.5 s` to `3.5 s`.
- **Full Remote Controls:** Dynamic `0x9209`-driven HUD for Aperture (`0x5007`/`0xD20C`), Shutter (`0xD20D`), EV Comp (`0xD20E`), ISO (`0xD21E`), Drive Mode (`0xD21D`), Battery (`0xD218`), Recording State (`0xD21F`), Focus Mode/Area (`0xD21B`/`0xD226`), and White Balance; Touch AF (`0xD2DC`); S1/S2 shutter (`0xD2C1`/`0xD2C2`); Movie Record toggle (`0xD2C8`); rule-of-thirds grid overlay; and an adaptive landscape EVF layout with a dedicated side control rail.

### 4. Non-Blocking Dual-Slot Media Transfer (`RemoteTransfer` & USB Bulk)

Earlier approaches failed on real hardware for clear reasons: sending `0x9212` (`SDIO_SetContentsTransferMode`) locked the camera body from shooting and stalled thumbnails, while `android.mtp.MtpDevice` failed in `PC Remote` USB mode and forced full-file temp copies into `cacheDir`.

SonyCompanion replaces both with Sony's **`RemoteTransfer` (`0x923B`–`0x923E`)** over Wi-Fi and raw **USB Host bulk transfers (`UsbPtpSession`)**:

- **Camera stays ready to shoot:** Performs `SDIO_Connect(1/2/3)` and `SDIO_GetExtDeviceInfo(0x012C)` _without_ sending `0x9212`.
- **Dual-slot, newest-first browsing:** `0x923B` scans `slots = listOf(1, 2)` (gracefully handling single-slot bodies); `0x923C` fetches metadata in newest-first 8-date windows (skipping `0xBA82` XML sidecars).
- **Instant screennails & zero-temp downloads:** `0x923E` returns grid thumbnails (`type=1`) and `1616×1080` viewer screennails (`type=2`). `0x923D` streams full assets in **4 MB chunks** (setting bit `1 << 31` on the final chunk) straight into `MediaStore` (`Pictures/Imports` for JPEG/HEIF/ARW, `Movies/Imports` for MP4/MOV) via `IS_PENDING = 1 → 0`.
- **USB & Legacy Resilience:** Falls back to legacy PTP/MTP (`0x1004`/`0x1007`/`0x1008`/`0x100A`/`0x1009`/`0x101B`), retries once on 0-byte USB ZLP packets, guards against 32-bit overflows for `>2 GiB` transfers, and enforces a brief USB reopen cooldown with an `OpenSession` retry to recover from transient `USB bulk OUT failed (-1/16)` errors during rapid `Transfer → Looks → Live` switches.
- **Immersive Viewer & EXIF Fallback:** `MediaViewerOverlay` offers `1x–5x` pinch-to-zoom, pan, double-tap zoom (`1x ↔ 2.5x`), EXIF auto-rotation, and an on-demand slide-up EXIF sheet. `MediaMetadataExtractor` falls back to a custom TIFF/IFD0/ExifIFD parser when truncated 512 KB `.ARW` headers point `StripOffsets` past the slice boundary.

---

## Creative Looks, 25-Parameter Picture Profiles & Color Science

### Hardware Research via Live `0x9209` Differential Probing

Encrypted camera firmware packages obscure property tables and dynamic enable/disable rules. Instead of relying solely on static analysis, every Picture Profile and blocker code in SonyCompanion was mapped by capturing baseline `0x9209` (`SDIO_GetAllExtDevicePropInfo`) dumps over USB `PC Remote`, toggling **one** camera setting at a time, and diffing property codes, data types, `getSet`, `isEnabled` (`0`/`1`/`2`), `currentValue`, and `enumValues`.

### Creative Looks (`0xD0FA`–`0xD102`)

- Supports Sony bases (`FL`, `IN`, `SH`, `VV`, `VV2`, `PT`, `NT`, `ST`, `BW`, `SE`) and custom slots `1`–`6` (`0x0101`–`0x0106`), plus all 8 sliders (Contrast, Highlights, Shadows, Fade, Saturation, Sharpness, Sharpness Range, Clarity).
- **Sony Mode 3 Secondary Enum List Quirk:** Newer bodies append a _second_ enum list of currently enabled values right after the primary `formFlag == 2` enum list. `SonyExtPropParser` peeks the trailing `uint16` and prefers the secondary list whenever `< 0x0200`.
- **Collision Guard & Safe Diff-Apply:** Explicitly prefers `0xD0C8` for `CustomLook` and excludes `0xD0E0..0xD0F9` so Picture Profile Color Mode (`0xD0E9`) is never misidentified when Creative Look is disabled (`en=0`). Applies only changed properties, reads them back to verify, and snapshots the prior camera state for one-tap **Undo**.

### Full Picture Profiles (`0xD23F`, `0xD0CC`, `0xD0E0`–`0xD0F9`)

- **Slots & User LUTs:** Supports `Off` (`0x00`), `PP1`–`PP11` (`0x01`–`0x0B`; noting `PP7`–`PP9` are omitted on α6700 because S-Log3 moved to _Log Shooting Setting_), and **`PPLUT1`–`PPLUT4`** (`0x41`–`0x44`, Movie/S&Q mode only) paired with User LUT selector `0xD0CC` (`User 1`–`16`).
- **25 Editable Sub-Parameters (`0xD0E0`–`0xD0F8`):** Black Level (`-15..15`), Gamma (Movie, Still, S-Cinetone, Cine1–4, ITU709, S-Log3, HLG/HLG1–3), Black Gamma Range/Level (auto-locked `en=2` in HLG), Knee Mode/Auto Max/Sensitivity/Manual Point/Slope, Color Mode (standard `0x01..0x09` and HLG-only `BT.2020`/`709`), Saturation (`-32..32`), Color Phase (`-7..7`), 6-axis Color Depth (R/G/B/C/M/Y), and 7 Detail parameters (Level, Adjust Mode, V/H Balance, B/W Balance, Limit, Crispening, Hi-Light Detail) — alongside mapped protocol constants for Copy PP (`0xD0F9`) and active status flags (`0xD107`/`0xD108`) in `PtpConstants`.
- **Dependency-Ordered Write Sequence:** Writes `0xD23F` → settle-polls up to `6 × 100 ms` via `0x9209` (fixing a live-discovered transition race when leaving Creative Look) → writes `0xD0E1` Gamma (`80 ms` + re-fetch) → mode selectors (`0xD0E9`/`0xD0E4`/`0xD0F3`/`0xD0E2`, `60 ms` + re-fetch) → remaining enabled parameters (`20 ms` pacing) → White Balance. Camera-locked fields are skipped gracefully with an info note.

### Shared White Balance & Mutual-Exclusion Blockers

`SonyWhiteBalanceApplier` enforces Sony's exact sequencing (`0x5005` → `80 ms` → re-fetch `0x9209` → `0xD20F` Kelvin → `0xD21C`/`0xD210` shifts) for both Creative Looks and Picture Profiles:

- **Fine-grained shifts:** `0.5`-step A–B (`B7..A7`) and `0.25`-step G–M (`G7..M7`) with nudge buttons.
- **Live-verified `0xD210` sign inversion:** Sony cameras encode negative values as Magenta (`M`) and positive as Green (`G`), inverted from the app's `+ = M` / `- = G` model; `SonyWhiteBalanceApplier` negates `wbShiftGreenMagenta` on both encode and decode.

`SonyCameraColorGuard` keeps `SonyCreativeLookApplier` and `SonyPictureProfileApplier` acyclic while detecting real hardware blockers and offering **1-tap resolution modals** instead of dead-end errors:

| Blocker                                          | Live Detection Code                              | Recovery Action                                                 |
| :----------------------------------------------- | :----------------------------------------------- | :-------------------------------------------------------------- |
| **Picture Profile ↔ Creative Look**              | `0xD23F != 0x00` locks `0xD0FA–0xD102`           | 1-tap **`Turn Off PP & Apply`** (`0xD23F = 0x00` + settle-poll) |
| **HLG Still Image On**                           | `0xD15D == 2` (`gs=1`, writable)                 | 1-tap **`Turn Off HLG & Apply`** (`0xD15D = 1` + settle-poll)   |
| **Log Shooting Setting On**                      | `0xD03C` / `0xD196` `en=1` while `0xD23F` `en=0` | Plain-language menu path to disable Log Shooting                |
| **Auto / Scene Selection (`SCN`)**               | `0x500E` preferred over `0xD201` (DRO on α6700)  | Prompts dial switch to `P/A/S/M`, `Movie`, or `S&Q`             |
| **Movie Recording Active**                       | `0xD21F` (`1` idle / `2` rec on α6700)           | Prompts stopping recording before switching profiles            |
| **Unsupported Slot (`PP7–9`, `PPLUT` in Still)** | Absent from `0xD23F.enumValues` or wrong mode    | 1-tap **`Switch Slot & Apply`** or switch to Movie/S&Q          |

> **α6700 `0x500E` vs `0xD201` quirk:** Unlike older Sony bodies, the ILCE-6700 uses `0xD201` for D-Range Optimizer (DRO) rather than the exposure mode dial. SonyCompanion prefers `0x500E` (`ExposureProgram`) and falls back to `0xD201` only when absent.

### Linear-Light + OKLCH Color Preview Engine (`SonyColorMath`, `SonyLookColorPreview`)

Rather than rough HSV slider tweaks, both Creative Looks and Picture Profiles preview through a physically grounded **linear-light + OKLCH** simulator:

- Exact `sRGB ↔ Linear` transfers and Björn Ottosson `OKLab / OKLCH` matrices.
- Multiplicative Planckian Kelvin and A–B / G–M white balance gains in linear RGB so pure blacks remain neutral.
- Official Sony Picture Profile OETFs (`S-Log3`, `S-Log2`, `HLG/HLG1–3`, `Cine1–4`, `S-Cinetone`, `ITU709`, `Movie`, `Still`), `Knee`, `Black Gamma` (HLG-locked), `Black Level`, all 11 `Color Modes`, `Color Phase`, and cosine-weighted 6-axis `Color Depth` (R/G/B/C/M/Y).
- Shared **10-swatch ColorChecker-inspired comparison strip** (`Blk`, `Shdw`, `Skin`, `Red`, `Gold`, `Leaf`, `Teal`, `Sky`, `Mag`, `HL`) paired with a live square **tone-curve mini graph** in the studio editors, cached in bounded 128-entry LRUs for `0 ms` cost when scrolling back over cards.

### Persistence, SAF Truncation Safety & Empty-Presets Policy

- **Room Schema v5:** `creative_look_presets` and `picture_profile_presets` evolve cleanly via `MIGRATION_1_2` (`wbMode`), `MIGRATION_2_3` (`REAL` fractional WB shifts), `MIGRATION_3_4` (Picture Profiles table), and `MIGRATION_4_5` (25-parameter JSON customization + `userLutIndex`), with exported Room schemas checked into `core/database/schemas/`.
- **Android 10+ SAF Overwrite Fix:** On API 29+, `ContentResolver.openOutputStream(uri)` defaults to `"w"` _without_ truncating shorter overwrites, leaving stale trailing JSON bytes. `SafTextIo.writeUtf8` explicitly opens `"wt"` (with fallback), and `PresetBackupCodec` (v4 schema, backward-compatible with v1–v3) trims UTF-8 BOMs and recovers the first balanced top-level JSON object from previously corrupted files.
- **No Bundled Third-Party Recipes:** Public builds intentionally ship with an empty preset list (`StarterPresets.defaults() == emptyList()`, enforced by CI). Users looking for ready-made Sony film simulation recipes are linked directly to **Vereș Deni-Alex** ([veresdenialex.com](https://www.veresdenialex.com/)).

---

## Sony Alpha Industrial UI & Runtime Performance

SonyCompanion mirrors physical Sony Alpha camera menus with an OLED-first industrial aesthetic:

- **Visual System (`SonyCompanionTheme`):** True OLED black (`#000000`), graphite panels (`#0E0E0E`, `#191919`, `#262626`), hairline borders (`#2B2B2B`), Alpha Orange (`#EB5A1E`) reserved strictly for active states and primary CTAs, sharp `0.dp` corners (`SonyFlatShapes`), bundled **Inter** for UI copy, **JetBrains Mono** (`tnum` tabular numerals, ligatures disabled in raw log viewers) for telemetry/hex codes, the calligraphic Sony `α` mark (`ic_sony_alpha`), and custom 24dp camera-native vectors (`SonyIcons`).
- **System Integration:** Edge-to-edge dark system bars (even when the phone uses Light mode), Android 15+ Adaptive Refresh Rate (ARR) with soft peak-Hz hint, `PredictiveBackHandler` for exiting sub-views and multi-select mode (`Advanced Diagnostics` and `Transfer` selection), haptic feedback on slider steps and long-press selection, and an all-tab `?` **App & Camera Guide**.
- **Accidental-Touch & UX Polish:** Plain-language blocker messages (with raw hex details tucked under an expandable _Technical details_ toggle), confirmation modals for destructive actions, `dismissOnClickOutside = false` on complex editors, a two-row Looks toolbar pairing the Looks/Profiles and transport switches with an aligned **Filter Dropdown** and action bar, a compact 2-row Transfer header, and auto-dismissing status notices.
- **Measured Performance Hygiene:** Compose Strong Skipping Mode (`compose_compiler_config.conf` reporting `unknownStableArguments: 0`), `kotlinx.collections.immutable` across UI state with `List<T>` on large gallery collections for `O(1)` referential equality, off-main-thread `TransferCatalogPipeline` and `MediaBitmapStore`, reusable Canvas `Path` drawing in `ToneCurveMiniGraph`, zero cold-startup `StrictMode` violations, LeakCanary verification in debug builds, and `app/src/main/baseline-prof.txt` (`profileinstaller`).

---

## Security, Pure-FOSS Compliance, Diagnostics & Verified Updates

### Security & Privacy Architecture

- **Encrypted Credentials at Rest:** `SecretPrefsCipher` encrypts saved Wi-Fi and SSH passwords using an `AndroidKeyStore` AES-256-GCM key (`v1:` prefix), upgrading legacy plaintext entries on read and recovering cleanly on `KeyPermanentlyInvalidatedException`.
- **Zero Cloud Backup Leakage:** `android:allowBackup="false"` with explicit `data_extraction_rules.xml` and `backup_rules.xml`.
- **SSH Host-Key Pinning (TOFU):** JSch pins camera keys in app-private `filesDir/ssh_known_hosts`, alerting on changed keys and allowing selective **Clear SSH Keys** without forgetting BLE pairing.
- **Hardened Android Components:** `MediaStoreSaver.sanitizeFilename` strips path separators, leading dots, and control chars; `ACTION_USB_PERMISSION` is package-targeted and registered `RECEIVER_NOT_EXPORTED`; `UpdateInstallReceiver` clears `selector`/grant flags and pins `resolveActivity` using `IntentCompat.getParcelableExtra`.

### Pure-FOSS Compliance

- **Zero proprietary SDKs:** `releaseRuntimeClasspath` contains zero `com.google.android.gms`, `com.google.firebase`, or `com.android.billingclient` artifacts — enforced automatically in CI.
- **Clean APKs & Store Metadata:** `dependenciesInfo { includeInApk = false; includeInBundle = false }` strips encrypted Play Store metadata blocks; F-Droid/Fastlane metadata lives under `fastlane/metadata/android/en-US/`.

### Developer Advanced Diagnostics

Inside **Settings → Advanced Diagnostics**, four channel tabs (`All`, `BLE`, `USB`, `Wi-Fi / PTP`) expose a unified Build/Device/Runtime overview, live session states, SSH pinned-host count, thumbnail disk cache usage (`MB / 64.0 MB`), a `500`-entry `DiagnosticsRecorder` ring buffer with severity filters (`All` / `Warn+` / `Errors` / `Proto`) and live search, in-place BLE scanning & bonded-device inspection, Wi-Fi host discovery tests, cancellable USB/Wi-Fi readiness & `0x9209` property dumps, and SAF report exports that **redact MAC addresses, GPS coordinates, `DIRECT-*` SSIDs, and LAN host octets by default**.

### Verified In-App GitHub Release Updates

Previously, ephemeral CI debug certificates caused Android's legacy installer to reject in-place updates with a generic _"App not installed"_ error (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`).

- **Persistent Release Signing & Side-by-Side Debug:** CI signs release APKs (`com.sonycompanion.app`) with persistent keystore secrets (falling back to debug on unconfigured forks), while local debug builds use `com.sonycompanion.app.debug` so both install side-by-side. `BuildConfig.GITHUB_OWNER_REPO` is injected at build time so forks auto-update from their own releases.
- **Pre-Flight Verification (`AppUpdater` + `UpdateInstallReceiver`):** Restricts downloads to HTTPS `github.com` / `*.githubusercontent.com` across relative redirects, verifies streaming `.apk.sha256` checksums, checks byte size + ZIP magic (`PK\x03\x04`), compares APK certificates via `GET_SIGNING_CERTIFICATES` (offering **Save APK to Downloads** / **Export Looks** / **Uninstall Current** on mismatch), auto-resumes after granting install permission, installs via `PackageInstaller.Session`, and displays highlights in a concise **Show Changelog** popup.

---

## Engineering Discipline, Testing & CI Pipeline

Every push to `main` and pull request runs automated verification via `.github/workflows/android-apk.yml` using `MAJOR.MINOR.<commit-count>` versioning:

- **33 Test Suites Across 4 Test Modules:** Robolectric SQLite schema migration tests (`v2 → v5` via `MigrationTestHelper` plus synthetic `v1 → v2`) and JSON recovery tests in `:core:database`; `0x012D`/TLV and `89B`/`95B` GPS encoding tests in `:core:ble`; loopback `PtpIpSession`/`PtpIpDiscovery`, `MediaSessionActor` 3-tier scheduler & lifecycle, `MediaCatalogScanner`, `SonyCameraColorGuard`, `SonyCreativeLookApplier`, `SonyPictureProfileApplier`, `SonyLiveViewParser`, `SonyRemoteSession`, and EXIF parser tests in `:core:ptp`; plus `ComposeUiSmokeTest`, `SonyLookColorSimulatorTest`, `TransferCatalogPipelineTest`, `CameraConnectionControllerTest`, `LiveViewControllerTest`, `LooksControllerTest`, `DiagnosticsRecorderTest`, `QrScannerDecoderTest`, `ReleaseNotesFormatterTest`, and `AppUpdaterTest` in `:app` (with pure-JVM `:core:model` providing domain models and injectable `AppDispatchers` for deterministic tests). Opt-in JaCoCo coverage runs with `-Pcoverage=true`.
- **Static Analysis & Lint:** Type-resolved **Detekt `1.23.8` + Compose rules (`0.6.10`)** (`LargeClass ≤ 700`, `InjectDispatcher`, `EmptyCatchBlock`, `SwallowedException`, `SleepInsteadOfDelay`, `ModifierMissing`) and **Android Lint** across every module — zero findings required.
- **FOSS & Integrity Gates:** CI checks `releaseRuntimeClasspath` for banned proprietary SDKs, verifies `includeInApk = false`, verifies `StarterPresets.defaults()` is empty, and publishes `.apk.sha256` checksums alongside every release APK.

```bash
# Build side-by-side Debug APK (com.sonycompanion.app.debug)
./gradlew :app:assembleDebug

# Run all JVM & Robolectric unit/UI tests across all modules
./gradlew :core:model:test testDebugUnitTest --no-daemon

# Static analysis (Detekt + Compose rules) and Android Lint
./gradlew detekt --no-daemon
./gradlew :app:lintDebug :core:ble:lintDebug :core:ptp:lintDebug :core:database:lintDebug --no-daemon
```

---

## Technical Competencies Demonstrated

- **Android & Compose Systems Architecture:** Multi-module Gradle builds with convention plugins, pure-JVM domain layers, Strong Skipping Mode, lifecycle-scoped per-tab `StateFlow`s, Baseline Profiles, ARR, edge-to-edge UI, and R8 release optimization.
- **Binary Protocol & Hardware Reverse Engineering:** Live `0x9209` differential probing, BLE `0x012D` TLV parsing, Sony `RemoteTransfer` (`0x923B`–`0x923E`), USB Host bulk transfers with ZLP/cooldown handling, PTP/IP + SSH tunneling, and undocumented hardware quirk remediation (`0xD210` sign inversion, `0x500E` vs `0xD201`, Mode 3 enum lists).
- **Concurrent Actor & Streaming Design:** Single-session priority actor (`MediaSessionActor`) preventing camera `type=5` collisions, zero-copy Live View JPEG slicing with triple-buffered `inBitmap` pooling, event-driven `PKT_EVENT` sync, and zero-temp `MediaStore` streaming.
- **Color Science & Graphics Math:** Exact linear-light ↔ sRGB transfers, Björn Ottosson OKLab/OKLCH perceptual color space, Planckian white balance, official Sony Picture Profile OETFs, and 6-axis cosine-weighted color depth simulation.
- **Mobile Security & Pure-FOSS Release Engineering:** `AndroidKeyStore` AES-256-GCM encryption, SSH TOFU host-key pinning, hardened broadcast receivers, CameraX + ZXing QR replacement, persistent keystore signing, `.apk.sha256` + certificate-verified `PackageInstaller` updates, and automated CI FOSS compliance gates.
- **Automated Testing & Quality Discipline:** Real-SQLite Room migration testing, loopback socket fakes, Compose UI smoke tests, LeakCanary/StrictMode auditing, type-resolved Detekt rules, and privacy-redacted field diagnostics.
