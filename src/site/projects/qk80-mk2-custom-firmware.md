---
layout: base.njk
permalink: /projects/qk80-mk2-custom-firmware/
title: QK80 MK2 Live Display Custom Firmware
description: Custom 5th "Live" SRAM display theme firmware for the QwertyKeys QK80 MK2 keyboard's Artery AT32F435 LCD microcontroller (v1.1.1-live.1.1.0). Streams 320x172 RGB565 frames over stock USB CDC with LZO1X compression, dirty-rect updates, zero QSPI NAND flash wear, Menu canvas preservation, 3 hardware rescue parachutes, a 43-byte whitelisted stock patch auditor, and a Unicorn Cortex-M4 emulator with 21 automated Gate 1–3 tests.
repo: https://github.com/Zephyr73/qk80mk2-custom-firmware
category: C • Embedded Systems & Firmware
date: 2026-12-27
skills:
  - C
  - ARM Cortex-M
  - Embedded Systems
  - Reverse Engineering
  - Serial
  - Python
tags: project
---

# QK80 MK2 Live Display Custom Firmware

An MIT-licensed custom firmware extension (`v1.1.1-live.1.1.0`) for the QwertyKeys QK80 MK2 keyboard's **Artery AT32F435** LCD microcontroller, turning the keyboard's 320×172 screen into a generic, **zero-flash-wear RGB565 SRAM live display** — paired with a full Unicorn Cortex-M4 emulator and 21 automated safety/regression tests.

Open source: [github.com/Zephyr73/qk80mk2-custom-firmware](https://github.com/Zephyr73/qk80mk2-custom-firmware) (MIT License)

> **QK80 MK2 Ecosystem:** This repository is strictly **firmware-only** — it turns `"Live"` into a generic display receiver like an AIO cooler screen.
>
> - **[QK80 MK2 Live Display App & Plugins](/projects/qk80-mk2-plugins/)** — Portable native Rust app (`qk80-app` + `qk80` CLI), Python plugin SDK, GitHub Marketplace, and 8 live plugins targeting this firmware.
> - **[QK80 MK2 Keyboard SDK](/projects/qk80-mk2/)** — Stock USB CDC/HID uploader, `PROTOCOL.md`, and complete dual-MCU `FIRMWARE.md` reverse-engineering reference.

---

## Screenshots (Unicorn AT32F435 Emulator)

|                                                    Themes Menu                                                     |                                                          Standby Clock                                                           |
| :----------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------: |
| ![Themes menu showing the 5th Live theme entry](/assets/img/projects/qk80mk2-custom-firmware/themes-menu-live.png) | ![Pure-black big-clock standby screensaver waiting for PC stream](/assets/img/projects/qk80mk2-custom-firmware/live-standby.png) |

|                                                     Custom Status (`op=0x04`)                                                      |                                                              Live SRAM Stream                                                               |
| :--------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------------: |
| ![Standby clock displaying custom PC app paused status text](/assets/img/projects/qk80mk2-custom-firmware/live-custom-standby.png) | ![Music now-playing card streamed into SRAM and rendered on emulated LCD](/assets/img/projects/qk80mk2-custom-firmware/live-stream-emu.png) |

---

## Executive Summary & Problem Statement

Stock QK80 MK2 firmware only updates the 320×172 LCD by erasing and rewriting **128 MB QSPI NAND flash** (`ABKT`/`ANIT` files) while displaying a blocking `"Loading..."` overlay. Continuously polling stock uploads for live widgets (album art, CPU/GPU telemetry, weather, or active game art) causes severe NAND flash wear and visual stutter.

This project solves that at the firmware level without modifying the wireless mainboard MCU:

- **5th Theme (`Themes → Live`, `theme_id = 5`):** Preserves all 4 stock themes (`Default`, `Code`, `Meow`, `Eva`), `Flappy Bird`, `Custom Animation`, 7×7 dot matrix, hardware theme-button cycling (`Default → Code → Meow → Eva → Live → Default`), and official OTA updates.
- **Zero Flash Wear:** Live `IAMT` (`type = 0x80`) packets are intercepted before QSPI storage and decoded directly into **SRAM** (`110 KB` active canvas + `112 KB` staging buffer) — **0 QSPI NAND erases/writes** and **0 `"Loading..."` overlays**.
- **Master Stays 100% Stock:** Runs over the existing USB CDC port (`VID 0x514B / PID 0x4D02`) relayed by the unmodified **Nordic nRF52840** Master MCU. LZO1X compression + dirty-rect diffing deliver full album-art frames in **~220–560 ms** and partial UI updates in **~15–32 ms**.
- **Menu Canvas Preservation (`live.1.1.0`):** Opening the keyboard Menu (`Fn + Enter`) keeps `g_live_canvas` intact in SRAM, restoring the full 320×172 streamed image in **0 ms** on exit while silently accepting background updates and automatically expiring stale frames on timeout.
- **100% Reversible & Defense-in-Depth:** Protected by 3 independent hardware rescue parachutes; flashing stock `v1.1.1` `.uf2` via `cfg.qwertykeys.com` restores factory firmware cleanly at any time.

---

## System Architecture & AT32F435 Memory Maps

```text
Host PC (USB-C · VID 0x514B / PID 0x4D02 · USB CDC-ACM 115200 8N1, 64 B)
   ▼
Master MCU — Nordic nRF52840 (100% STOCK, NEVER MODIFIED)
   │  Internal UART: 921,600 baud, [0x02, cmd, len, payload...]
   ▼
PLC MCU — Artery AT32F435 (ARM Cortex-M4F · 216 MHz · 1 MB Flash · 512 KB SRAM)
   • 0x08000000..0x08007FFF  32 KB   Vendor Bootloader (FAP-locked — NEVER TOUCH)
   • 0x08008000..0x080B67FF  714 KB  Stock PLC v1.1.1 (only 43 whitelisted bytes patched)
   • 0x080B6800..0x080FE7FF  288 KB  Custom C/Thumb-2 extension (live_ext: 4,100 B)
   • 0x080FE800..0x080FFFFF  6 KB    3 × 2 KB wear-leveled eeconfig (HARD LIMIT <= 0xF6800)
```

### Internal SRAM Layout (512 KB: `0x20000000..0x2007FFFF`)

| Range                    | Size / Role                                                                                                                                                 |
| :----------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0x20000000..0x2001EA9F` | Stock globals, LVGL framebuffer `0x20002940` (`110,080 B`), `eeconfig` mirror `0x2000132C`, key matrix `0x20001218`, `current_theme_id` `0x2001E017`        |
| `0x2001EAA0..`           | Dynamic C heap (`_sbrk` @ `0x20000950`). While stock themes `1..4` are active, `Live` uses **0 B** of heap. Peak stays rock-solid flat at **`0x20064ED8`**. |
| `0x2007A000..0x2007A073` | Static custom `.bss` (**`116 B`** total; `linker.ld` enforces `ASSERT(SIZEOF(.data) == 0)`)                                                                 |
| `..0x20080000`           | Main stack (`MSP` grows downward; 30-min soak measured `min_sp = 0x2007F108`)                                                                               |

### Synchronous Heap Release & LIFO Safety

One of the trickiest firmware discoveries was a heap collision when switching directly from `Live` to `Default` (with a 110 KB QSPI `ABKT` background): stock `0x0801BCD8` is `lv_obj_del_async()` (deferred delete), so waiting for `dtor` allowed `Default+ABKT` to allocate first and push the heap to `0x2007FCE0`, smashing `.bss`/`MSP`.

To eliminate this permanently:

- `wxa_live_page_ctor` creates the 2 small LVGL standby labels first, then allocates `g_live_canvas` (`110,080 B`) and `g_live_staging` (`114,688 B`) at the top of the heap.
- `wxa_live_page_on_pause` is registered synchronously at `[obj + 0x2C]` (`wxa_page_on_pause` @ `0x0802AB58`), freeing `g_live_staging` then `g_live_canvas` in **LIFO order** before the next theme constructs.
- Dedicated synchronous hooks `hook_menu_set_theme` (`0x08030922`) and `hook_app_create` (`0x08030A94`) also release Live buffers before launching stock themes or apps (`Flappy Bird` / `Custom Animation`) from the Menu, while keeping the canvas alive when simply opening and closing the Menu on `"Live"`.

---

## C/Thumb-2 Extension & 43-Byte Whitelist Auditor

The custom extension in `firmware_src/` is compiled with `arm-none-eabi-gcc` (`-mcpu=cortex-m4 -mthumb -Os -nostdlib -nostartfiles -Wall -Wextra -Werror`) and linked at `0x080B6800`:

| File           | Responsibility                                                                                                                                          |
| :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `linker.ld`    | Places `.text`/`.rodata` at `0x080B6800` (288 KB), `.bss` at `0x2007A000`, asserts `SIZEOF(.data) == 0`                                                 |
| `stock_syms.h` | Verified `v1.1.1` ROM/RAM symbols, `lv_obj_class_t`, 24-bit **BGR** `lv_color_make()`, `STOCK_FONT_16` & `STOCK_FONT_47`                                |
| `rescue.c`     | Stackless `fault_to_bootloader()`, `hook_early_boot_wdt()`, and `hook_superloop_tick()`                                                                 |
| `live_proto.c` | Naked `hook_uart_5x_trampoline` intercepting `type == 0x80` (`IAMT`), table CRC-16/CCITT-FALSE, bounds-checked `lzo1x_validate()`, opcodes `0x00..0x04` |
| `live_page.c`  | `wxa_live_page_class`, pure-black `#000000` big-clock screensaver, synchronous pause/menu/app hooks, and `"Live"` Themes menu entry                     |

### Build-Time Integrity Guarantees (`tools/build_uf2.py`)

Before emitting a `.uf2` image, `tools/build_uf2.py` enforces strict safety checks:

- Verifies the input stock `v1.1.1` `.bin` matches its exact expected SHA-256.
- Asserts every single modified byte below `0x080B6800` belongs to an explicit **43-byte whitelist** (17 contiguous ranges) — **failing the build** if even 1 unexpected byte changes.
- Enforces the `<= 0xF6800` (`1,009,664 B`) flash limit so `eeconfig` pages (`0x080FE800..0x080FFFFF`) can never be touched (current image: `718,852 B` / `71.2%`).
- Embeds a self-identifying `.rodata` tag (`QK80MK2_LIVE_FW=v1.1.1-live.1.1.0`) readable via `--inspect`, and verifies UF2 round-trip integrity.

---

## `IAMT` Wire Protocol Specification

Master `nRF52840` (`v1.1.1`, stock) forwards `IAMT` files received over USB CDC (`0xE0` info / `0xE1` 56-byte chunks / `0xE2` cancel) across the internal 921,600-baud UART as `type = 0x80` (`0x50..0x54`). `hook_uart_5x_trampoline` intercepts `type == 0x80` in RAM before QSPI flash is ever touched.

### Inner 12-Byte Packet Header & Opcodes

Every inner packet carries `[x, y, w, h, op, seq, crc16]` validated with **CRC-16/CCITT-FALSE** (`poly=0x1021`, `init=0xFFFF`):

| Opcode | Name          | Payload                          | Firmware Behavior                                                                                              |
| :----- | :------------ | :------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| `0x00` | `RAW`         | `w * h * 2` B RGB565 LE          | Blits dirty rect directly into `g_live_canvas` and redraws                                                     |
| `0x01` | `LZO1X`       | Strict LZO1X stream              | Validated by `lzo1x_validate()` (exact `0x11 0x00 0x00` EOF + bounds checks) before calling stock `0x0803FE2C` |
| `0x02` | `DISCONNECT`  | _(empty)_                        | Immediately hides active frame and shows pure-black big-clock screensaver                                      |
| `0x03` | `HEARTBEAT`   | _(empty)_                        | Resets idle timeout without redrawing the LCD                                                                  |
| `0x04` | `STANDBY_CFG` | `u16 timeout_s` + ASCII (≤ 62 B) | Updates idle timeout (`1..3600 s`) and bottom standby status label                                             |

### Stock Master `v1.1.1` Quirks Engineered Around

- **Hardware `udiv` Zero-Trap:** Stock Master executes a hardware division by `outer_w * outer_h * 2`; sending `outer_w = 320, outer_h = 173` prevents resets and keeps `frame_idx == 0`.
- **Header-Only First `0xE1` Packet:** Master's buffer state machine (`0x0002C9BE..0x0002C9DE`) strips the first 20-byte outer header; isolating it into the initial `0xE1` packet (`offset=0, len=20`) guarantees tiny 12-byte control packets (`DISCONNECT`/`HEARTBEAT`) commit reliably.
- **Unchecked Stock LZO1X:** Stock `0x0803FE2C` performs zero bounds checks. `lzo1x_validate()` verifies every literal/match offset, output size, and EOF sentinel before decompression, and enforces `align4(12 + comp_len) + w*h*2 <= 114,688` for partial rects.

---

## Defense-in-Depth Hardware Rescue Parachutes

Because the AT32F435 vendor bootloader (`0x08000000..0x08007FFF`) is protected by hardware Flash Access Protection (FAP — disabling FAP over SWD triggers an automatic 1 MB mass-erase), the firmware implements **three independent recovery parachutes**:

1. **Stackless Fault-to-Bootloader (`HardFault` / `MemManage` / `BusFault` / `UsageFault`):** Disables IRQs, unlocks `PWC`, clears `ERTC->BPR6`, writes vendor OTA magic `0xF04669EF` into `ERTC->BPR5`, executes `DSB`, and triggers `SCB->AIRCR` system reset — using **zero stack** so recovery succeeds even if `SP` is corrupted.
2. **4-Second Hardware Watchdog + 3-Strike Boot-Loop Counter:** `hook_early_boot_wdt()` increments `ERTC->BPR6` and starts the independent `WDT` (~4 s). `hook_superloop_tick()` feeds `WDT` and clears `BPR6 = 0` after 2 s of healthy execution; 3 consecutive crashes auto-enter the OTA bootloader.
3. **Early Rescue Key Combo:** Holding **`Esc + Backspace + Space`** during the first 3 seconds of boot jumps immediately into the OTA bootloader.

---

## Unicorn AT32F435 Emulator & 21-Test Gate Suite

Rather than risking physical hardware on every iteration, the repository includes a full **Unicorn Engine** ARM Cortex-M4 emulator (`emu/`) with stubbed QSPI1 (`0xEB` Fast Read Quad I/O), SPI2+DMA LCD framebuffer, `USART3` 3-slot RX ring, `WDT`, `ERTC`, and an interactive 320×172 `tkinter` previewer (`python -m emu.viewer`).

Every change must pass **21 automated tests across 3 Gates (`pytest`)**:

- **Gate 1 — Stock Calibration (5 tests):** Validates unmodified stock `v1.1.1` (all 4 themes, `Flappy Bird`, `ABKT`+QSPI writes, `UART 0x60` OTA, and memory-safety traps).
- **Gate 2 — Custom Firmware & Adversarial Faults (12 tests):** Verifies default boot + `WDT`, stackless `HardFault` parachute, 3-strike boot-loop, early rescue combo, 5-theme cycle + `eeconfig` persistence, all `IAMT` opcodes + idle timeout, adversarial fuzzing, 1,000 consecutive updates, `Live → Menu → Default+ABKT` & `Flappy Bird` transitions, Menu canvas preservation, and embedded version tags.
- **Gate 3 — Streaming & Soak (4 tests):** Verifies bit-exact LZO1X parity against stock `0x0803FE2C`, dirty-rect diffing/dedup, `CDCTransport` Master-relay framing, and a **30-minute virtual-time soak test** asserting flat heap usage and **0 QSPI NAND writes**.

---

## Dual Versioning & Automated Releases

Releases follow `v<stock_version>-live.<major>.<minor>.<patch>` (currently **`v1.1.1-live.1.1.0`**) with `VERSION.json` as the single source of truth. Zero stock or prebuilt binaries are committed to git; pushing a bumped `VERSION.json` triggers GitHub Actions CI to compile, audit the 43-byte whitelist, run emulator gates, and publish signed checksums (`SHA256SUMS.txt`) alongside the versioned `.uf2` on GitHub Releases.

---

## Technical Competencies Demonstrated

- **Bare-Metal ARM Cortex-M4 Firmware Patching:** Writing zero-`.data` Thumb-2 C extensions (`arm-none-eabi-gcc`, custom linker scripts) integrated safely into a stripped vendor LVGL 8.x binary via a 43-byte audited patch table.
- **Embedded Safety & Fault Engineering:** Stackless exception-to-bootloader parachutes, independent hardware watchdogs, backup-register boot-loop detection, and strict bounds validation ahead of unchecked vendor decompressors.
- **Hardware Emulation & Verification:** Building a Unicorn Cortex-M4 peripheral emulator (QSPI, SPI/LCD, USART, WDT, ERTC) with interactive previewing and a 21-test adversarial/fuzz/30-min soak suite.
- **Low-Level Protocol & Memory Debugging:** Solving deferred-delete heap collisions (`lv_obj_del_async`), BGR vs RGB565 color-channel mismatches, and Master MCU hardware `udiv`/packet-stripping quirks.
