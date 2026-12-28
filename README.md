# AjazzRust Studio

A fast, lightweight Windows controller for **Ajazz & Mirabox Stream Docks**, rebuilt from the ground up in **Rust** to eliminate the heavy RAM and CPU overhead of the stock Stream Dock software.

[![Download Latest Installer](https://img.shields.io/badge/Download-AjazzRust--Setup--1.1.2.exe-22c55e?style=for-the-badge&logo=windows)](https://github.com/DefinitelyNotTheChosenOne/AjazzRust-Studio/releases/latest/download/AjazzRust-Setup-1.1.2.exe)
[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/definitelynotthechosenone)

---

## Why I Built This (RAM Comparison)

The official Stream Dock software keeps a Qt5 + embedded Chromium (`QCefView`) main process (~454 MB), multiple `node20.exe` plugin runtimes, and helper services alive in the background even when minimized to the system tray. **AjazzRust Studio** splits the app into a single native Rust tray daemon (`ajazz-daemon.exe`) and an on-demand desktop editor (`ajazz-studio.exe`):

| Mode | Processes | Background Memory (Task Manager Private WS) |
| :--- | :---: | :---: |
| **Official Stream Dock AJAZZ (with active plugins)** | 12 processes | **~806 MB** (~454 MB app + ~352 MB plugins) |
| **AjazzRust Daemon v1.1.2 (Studio closed, steady idle)** | **1 process** | **~5 – 15 MB** (~98–99% less RAM) |

When you close the **AjazzRust Studio** editor window, 100% of the UI / WebView2 memory is immediately freed back to Windows while `ajazz-daemon.exe` keeps running silently in your system tray at **~5–15 MB**.

---

## What's New in v1.1.2

- **Ultra-Low Background RAM Pass (~48 MB → ~5–15 MB steady idle):**
  - Capped the Tokio async runtime from per-core defaults (e.g., 12 worker threads) down to **2 worker threads**, eliminating idle thread stacks and allocator arenas.
  - Added **automatic off-page GIF cache eviction** on scene switches so only animated GIFs on your currently active page stay decoded in RAM.
  - Added **periodic idle Windows working-set trimming** (`K32EmptyWorkingSet`) so one-time startup/WinRT pages return to Windows Standby RAM over multi-hour uptimes.
- **Includes all v1.1.1 & v1.1.0 Improvements:**
  - Native hotkey recording + manual `Ctrl`/`Alt`/`Shift`/`Win` + key dropdown picker, hardware-scancode `SendInput`, and **1-click Admin Mode** for NVIDIA ShadowPlay & elevated games.
  - Automatic English cleanup for garbled/Chinese imported Discord action names.
  - Full **Windows 10 (64-bit) & Windows 11** compatibility with standalone static MSVC CRT (zero `VCRUNTIME140.dll` dependency), automatic WebView2 setup + offline browser fallback, DPI-aware manifests, and explicit TLS 1.2/1.3 WinHTTP support.

---

## Features

- **Multi-Device Auto-Detection:** Automatically adapts its USB HID protocol, LCD resolution/rotation, and Studio layout for:
  - **Ajazz AKP03E Rev.2 (AKP03EV25) / AKP03 Rev.1 / Mirabox N3 / Soomfon CN003** (`3×2` + 3 macro buttons + 3 knobs)
  - **Ajazz AKP153 / AKP153E / AKP153R** (`6×3` = 15 keys + 3 side LCDs)
  - **Stream Dock 293 / 293S / 293V3 / M18** (`5×3`)
  - **Stream Dock N4 / N4 Pro / Ajazz AKP05** (`5×2` + 4 bottom knobs)
  - **Stream Dock XL** (`8×4`) and compatible vendor HID devices
- **Real-Time 125 Hz WASAPI Voice Meter:** Live mic/output loudness bar spanning 1–3 horizontal LCD keys (`NVIDIA Broadcast` segmented LED or `Staircase` styles, including processed NVIDIA Broadcast output monitoring)
- **Built-In Native Rust Integrations (Zero Background Bloat):**
  - **Discord:** Automatic local IPC hookup for Mic Mute, Deafen, and live Soundboard browsing *(enter your own Discord Client ID & Secret locally inside Studio)*
  - **Spotify Easy:** Live album art, scrolling track title marquee, playback & per-app Spotify volume
  - **Audio & Volume Controller:** Per-device Speaker/Earphone/Mic volume & mute, 1-click default audio output switching, per-app volume, and native Windows Volume OSD
  - **System Performance Monitor:** Live CPU temp (via MSI Afterburner / HWiNFO shared memory), NVIDIA GPU temp (NVML), RAM usage %, and customizable Windows Toast alerts
  - **Smooth 55 FPS Hardware Page-Slide Animations** & atomic power-cut-safe settings saving
- **Marketplace & Plugin Compatibility:**
  - Optional curated plugins selectable via checkboxes during installation
  - One-click browser installs directly from `https://ajazz.key123.vip/home?lang=en` (`StreamDock://` protocol + `.streamDockPlugin` / `.SDICON` files)
  - Remove any 3rd-party plugin directly from the right sidebar

---

## Installation

1. Download **`AjazzRust-Setup-1.1.2.exe`** from the [**Latest Release**](https://github.com/DefinitelyNotTheChosenOne/AjazzRust-Studio/releases/latest).
2. Close or uninstall the original Stream Dock software so only one app communicates with your USB Stream Dock.
3. Run the installer (per-user install to `%LOCALAPPDATA%\AjazzRust` — no admin/UAC required), choose which optional plugins you want, and launch **AjazzRust Studio**.

> **Note on Windows SmartScreen / Antivirus:** Because this is a free, unsigned indie build without a paid Authenticode certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the SHA-256 checksum below.

### Checksum (`v1.1.2`)

```text
788579B6DA56DF4858BEE4CC70559CB98844BF493DF8CD3D8FF6F28715F0BE27  AjazzRust-Setup-1.1.2.exe
```

Verify in PowerShell:
```powershell
Get-FileHash .\AjazzRust-Setup-1.1.2.exe -Algorithm SHA256
```

---

## Privacy

- All settings, profiles, and credentials you configure stay strictly local on your PC in `%APPDATA%\AjazzRust\state.json`.
- Zero telemetry, zero analytics, and zero pre-filled tokens or accounts.

---

## Support

If **AjazzRust Studio** saved your RAM and improved your Stream Dock setup, feel free to support development:

- **Ko-fi:** https://ko-fi.com/definitelynotthechosenone
- **GitHub:** https://github.com/DefinitelyNotTheChosenOne
