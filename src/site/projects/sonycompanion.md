---
layout: base.njk
permalink: /projects/sonycompanion/
title: SonyCompanion
description: SonyCompanion is an open-source Android companion app for Sony Alpha,
  ZV, Cinema Line, and Cyber-shot cameras. Written in Kotlin with Jetpack Compose
  and Material 3, it handles Bluetooth LE GPS geotagging, BLE-to-Wi-Fi hotspot wake,
  SD card media transfers over PTP/IP (with SSH Access Authentication) or USB-C OTG,
  Creative Look preset management, and in-app GitHub Release updates without
  requiring a Sony cloud account.
repo: https://github.com/Zephyr73/SonyCompanion
category: Kotlin • Android & Hardware
date: 2026-12-01
skills:
  - Kotlin
  - Android
  - Jetpack Compose
  - BLE
  - PTP/IP
  - Room
  - JSON
tags: project
---

# SonyCompanion

An open-source, native Android companion app for Sony cameras (**ILCE-**,
**ILME-**, **ZV-**, **DSC-**, **NEX-**, **SLT-**, and **SONY** bodies,
originally built and tested around the **ILCE-6700 / α6700**), written in Kotlin
with Jetpack Compose and Material 3 — no Sony cloud account required. Built with
**Gemini 4 Hydrogen**.

Open source: [github.com/Zephyr73/SonyCompanion](https://github.com/Zephyr73/SonyCompanion)

---

## Screenshots

|                            Camera                            |                             Transfer                             |
| :----------------------------------------------------------: | :--------------------------------------------------------------: |
| ![Camera tab](/assets/img/projects/sonycompanion/camera.jpg) | ![Transfer tab](/assets/img/projects/sonycompanion/transfer.png) |

|                           Looks                            |                             Settings                             |
| :--------------------------------------------------------: | :--------------------------------------------------------------: |
| ![Looks tab](/assets/img/projects/sonycompanion/looks.png) | ![Settings tab](/assets/img/projects/sonycompanion/settings.png) |

---

## Executive Summary & Problem Statement

Sony's official mobile workflow ties basic camera utilities—GPS geotagging,
Wi-Fi media transfer, and look presets—to a cloud-backed app. SonyCompanion
replaces that with a local-first Android client (Android 10 / API 29+) that
speaks directly to the camera over Bluetooth LE, PTP/IP over Wi-Fi, and USB-C
OTG.

---

## Core Features

1. **Camera-Agnostic Bluetooth Link & Live GPS Sync** — Broadened Bluetooth
   bonded-device matching (`ILCE-`, `ILME-`, `ZV-`, `DSC-`, `NEX-`, `SLT-`,
   `SONY`) with `CompanionDeviceManager` pairing, BLE-to-Wi-Fi hotspot wake
   (`0xCC06` SSID, `0xCC07` password, `0xCC0C` BSSID, `0xCC09` status), and
   continuous phone GPS coordinate streaming via `LocationSyncService`.
2. **Centralized Wi-Fi & USB-C OTG Media Transfer** — All Wi-Fi connection
   methods (BLE wake, QR code via `SonyQrParser`, and Shared LAN/Hotspot) live
   in one place on the Camera tab. Browse the camera SD card over PTP/IP
   (`192.168.122.1:15740`, with SSH Access Authentication on port `22` via
   `JSch`) or USB-C OTG (`UsbMtpClient` / `UsbPtpSession`), filter by JPEG, RAW
   (`.ARW`), or Video, and save directly into Android `MediaStore`
   (`Pictures/SonyCompanion` or `Movies/SonyCompanion`).
3. **Creative Looks Studio & Community Recipes** — Store, edit, favorite,
   duplicate, and import/export JSON presets for Sony Creative Look bases
   (`FL`, `IN`, `SH`, `VV`, `VV2`, `PT`, `NT`, `ST`, `BW`, `SE`, and custom
   slots `1`–`6`), pre-loaded with community Fujifilm-style starter recipes, and
   apply them to the camera over Wi-Fi or USB.
4. **In-App GitHub Release Updater** — Checks GitHub Releases directly from
   Settings and downloads/installs APK updates in-app.
5. **Filtered & Session-Persistent Diagnostics** — Advanced Diagnostics
   organized into channel tabs (`BLE`, `USB`, `Wi-Fi / PTP`, `All`) with a
   collapsible `Discovered GATT Services` inspector, append-only timestamped
   session logs that persist across disconnects until app restart, and export
   options for either the active channel or the full session log.

---

## Technical Challenges & How We Countered Them

### 1. Proprietary Sony CrSDK vs. Native Android

Sony's Camera Remote SDK (`CrSDK`) ships pre-compiled C++ binaries (`libCr_Core.so`)
for Windows, macOS, and Linux (`glibc` + desktop `libusb`). Android uses
`Bionic` libc and sandboxed `UsbManager` file descriptors, so `libCr_Core.so`
cannot run natively without a heavy `proot` Linux container—which would add
startup overhead and break OTG permissions without root.

**Counter:** We used CrSDK strictly as an API and property reference (without
committing proprietary headers or binaries to the repo) and implemented Sony's
Camera Remote Command protocol—PTP/IP over TCP `15740`, USB PTP/MTP over
`UsbManager` bulk transfers, and BLE GATT—directly in native Kotlin.

### 2. BLE Post-Pairing Stall & Reconnect Hunting

During development, BLE connections could stall immediately after pairing, and
when the camera was powered off, the background service would keep hunting
indefinitely, draining battery.

**Counter:** We resolved the post-pairing stall, clarified the camera pairing
prompt, and capped background reconnect attempts so BLE stops hunting after
3 failed reconnect attempts when the camera is off. We also preserved BLE
session and Wi-Fi wake logs across disconnects and reconnects instead of
resetting them.

### 3. Access Authentication (SSH Port 22), Socket Binding & Security Hardening

On A6700 v2.00+, `Access Authen.` is enabled by default, requiring SSH
authentication on TCP port `22` before PTP/IP (`15740`) sessions are accepted.
Connecting to a camera's local Wi-Fi AP can also cause Android to drop traffic
if sockets aren't bound to the right `Network`, and storing credentials locally
introduces security risks.

**Counter:** We integrated `JSch` (`0.2.24`) for SSH Access Authentication on
port `22` (recommending keeping `Access Authen.` enabled), bound PTP/IP sockets
to the active `WifiNetworkSpecifier` `Network` so mobile data remains intact,
encrypted saved passwords, disabled Android cloud/ADB backups, pinned SSH host
keys, and sanitized downloaded filenames.

### 4. Safe Creative Look Diff-Apply & Readback

Blindly writing all Creative Look properties can clobber unrelated camera state
or fail silently if a value is out of range.

**Counter:** `SonyCreativeLookApplier` connects in `PC Remote` mode (Wi-Fi or
USB), reads the camera's current Creative Look values, writes only differing
properties (Contrast `-9..+9`, Highlights `-9..+9`, Shadows `-9..+9`, Fade
`0..9`, Saturation `-9..+9`, Sharpness `0..9`, Sharpness Range `1..5`, Clarity
`0..9`, plus optional White Balance & A-B/G-M shift) to the active look or
Custom Look slots `1`–`6` (`0x0101`–`0x0106`), and reads them back to confirm
every value was accepted.

### 5. Modal Dialogs, Navigation & Accidental-Touch Safeguards

Complex editors and multi-step connection flows initially suffered from
half-blank modal dialogs, scrolling issues, duplicate Wi-Fi bars across tabs,
and accidental dismissals.

**Counter:** We fixed modal dialog sizing and full-height scrolling,
centralized all Wi-Fi connection controls onto the Camera tab, consolidated
duplicate guide buttons into a single Help icon on the Home screen, added
missing-step warning popups when applying Looks or scanning SD cards without an
active connection, disabled outside-tap dismissal on editor/settings modals,
added `BackHandler` support for multi-select and Diagnostics, and added haptic
feedback on slider steps and media long-press selection.

### 6. Toolchain, Versioning & CI Alignment (SDK 36 / Java 21)

Gradle `8.11.1` and AGP `8.10.1` do not support Java 25+, and the GitHub Actions
APK workflow needed to target `compileSdk = 36` while deriving patch versions
cleanly for the in-app updater.

**Counter:** We pinned the build to Java 21, derived `VERSION_PATCH` from
`git rev-list --count HEAD` (`MAJOR.MINOR.<commit-count>`), configured
`.github/workflows/android-apk.yml` for SDK 36, and added path filters to skip
APK builds on docs-only commits.

---

## Architecture Overview

The project is structured as a multi-module Gradle build (`AGP 8.10.1`,
`Kotlin 2.1.21`, `compileSdk = 36`, `minSdk = 29`, Java 21):

| Module           | Role                                                                                                                                                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `:app`           | Jetpack Compose UI (`CameraScreen`, `TransferScreen`, `LooksScreen`, `SettingsScreen`), `MainViewModel` (`StateFlow`s), `LocationSyncService`, `SonyQrParser`, `SonyCompanionTheme`                                  |
| `:core:model`    | Shared domain models (`CameraModels`, `CreativeLookPreset`)                                                                                                                                                          |
| `:core:database` | Room (`2.7.1`) persistence (`SonyCompanionDatabase`, `Daos`, `Entities`), community Fujifilm-style starter presets, and `kotlinx.serialization` JSON backup codec                                                    |
| `:core:ble`      | BLE scanner (`SonyBleScanner`), GATT connector (`SonyBleConnector`), UUID constants (`SonyBleConstants`), and GPS payload encoder (`SonyGpsPayloadEncoder`)                                                          |
| `:core:ptp`      | PTP/IP (`PtpIpSession`), USB PTP/MTP (`UsbMtpClient`, `UsbPtpSession`, `UsbPtpProbe`), Sony extended property parser (`SonyExtPropParser`), Creative Look applier (`SonyCreativeLookApplier`), and `MediaStoreSaver` |

The UI follows an OLED-first Sony Alpha aesthetic (`SonyAlphaPalette`): pure
black (`#000000`), graphite panels (`#0E0E0E`, `#191919`, `#262626`), hairline
borders (`#2B2B2B`), Alpha Orange (`#EB5A1E`), and sharp `0.dp` corners
(`SonyFlatShapes`).

---

## Current State

SonyCompanion is actively maintained and feature-complete for daily field use:
camera-agnostic Sony BLE/Wi-Fi/USB-C connectivity, encrypted credential storage
with SSH host-key pinning, community Creative Look recipes, session-persistent
diagnostics, and an in-app GitHub Release updater backed by automated CI APK
releases on every commit to `main`.

```bash
./gradlew :app:assembleDebug
./gradlew testDebugUnitTest
```
