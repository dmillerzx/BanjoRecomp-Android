# 📱 Banjo: Recompiled — Community Android & Handheld Port

<p align="center">
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/releases/latest">
    <img src="https://img.shields.io/github/v/release/dmillerzx/BanjoRecomp-Android?label=Latest%20Android%20APK&color=brightgreen&style=for-the-badge" alt="Latest Android APK">
  </a>
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/releases">
    <img src="https://img.shields.io/badge/Platform-Android%20arm64--v8a-blue?style=for-the-badge&logo=android" alt="Platform: Android arm64-v8a">
  </a>
  <img src="https://img.shields.io/badge/Graphics-Vulkan%201080p%2060FPS-red?style=for-the-badge&logo=vulkan" alt="Vulkan 1080p 60FPS">
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/dmillerzx/BanjoRecomp-Android">
    <img src="https://img.shields.io/badge/Updates-Obtainium%20Ready-purple?style=for-the-badge" alt="Obtainium Ready">
  </a>
  <img src="https://img.shields.io/badge/Verified-Retroid%20Pocket%205-blueviolet?style=for-the-badge" alt="Verified on Retroid Pocket 5">
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/blob/android/LICENSE">
    <img src="https://img.shields.io/github/license/dmillerzx/BanjoRecomp-Android?style=for-the-badge&color=lightgrey" alt="License">
  </a>
  <img src="https://img.shields.io/badge/Game%20Data-BYOD%20Required-blue?style=for-the-badge" alt="BYOD Required">
  <a href="https://github.com/sponsors/dmillerzx">
    <img src="https://img.shields.io/badge/Sponsor-%40dmillerzx-pink?style=for-the-badge&logo=githubsponsors" alt="Sponsor @dmillerzx">
  </a>
  <a href="https://ko-fi.com/dmillerzx">
    <img src="https://img.shields.io/badge/Ko--fi-%40dmillerzx-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi @dmillerzx">
  </a>
  <a href="https://droidports.com/games/banjo-kazooie-dmillerzx/">
    <img src="https://img.shields.io/badge/Listed%20on-DroidPorts-2ea44f?style=for-the-badge" alt="Listed on DroidPorts">
  </a>
  <br>
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/issues">
    <img src="https://img.shields.io/github/issues/dmillerzx/BanjoRecomp-Android?style=for-the-badge&color=orange" alt="GitHub Issues">
  </a>
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/releases">
    <img src="https://img.shields.io/github/downloads/dmillerzx/BanjoRecomp-Android/total?style=for-the-badge&color=teal" alt="Total Downloads">
  </a>
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/commits/android">
    <img src="https://img.shields.io/github/last-commit/dmillerzx/BanjoRecomp-Android/android?style=for-the-badge&label=Last%20Commit&color=blue" alt="Last Commit">
  </a>
  <a href="https://github.com/dmillerzx/BanjoRecomp-Android/actions/workflows/android-apk.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/dmillerzx/BanjoRecomp-Android/android-apk.yml?branch=android&style=for-the-badge&label=Android%20CI" alt="Android CI">
  </a>
</p>

> [!NOTE]
> **Native Android-Only Fork**: This repository is a community-driven fork maintained by [dmillerzx](https://github.com/dmillerzx) dedicated **exclusively to native Android (`arm64-v8a`) handheld releases** — actively maintained and verified on the **Retroid Pocket 5** (Qualcomm Snapdragon 865, Adreno 650, Android 13) and generic AArch64 handhelds.
>
> * **Android Releases Only**: We do **not** publish Windows, Linux, or macOS releases from this repository. Desktop releases and core recompilation live upstream at [BanjoRecomp/BanjoRecomp](https://github.com/BanjoRecomp/BanjoRecomp) / [N64Recomp/N64Recomp](https://github.com/N64Recomp/N64Recomp).
> * **Issue Reporting**: Please report Android-specific issues on [dmillerzx/BanjoRecomp-Android/issues](https://github.com/dmillerzx/BanjoRecomp-Android/issues) rather than upstream desktop trackers.
> * **No Game Assets**: This repository and its releases do not contain game assets or ROMs. You must provide an authentic **Banjo-Kazooie (USA) v1.0** ROM (`.z64`).

> [!TIP]
> **Save Data & Checksum Verification**: Save files and runtime logs live in `/sdcard/Android/data/com.aure.banjorecomp/files/` (back up this folder before uninstalling if a signing key ever rotates). Every release includes a `.sha256` file (`sha256sum -c BanjoRecompiled-v*-Android-ARM64.apk.sha256`).

| Title Screen (1080p 16:9 on RP5) | In-Game 16:9 Widescreen |
| :---: | :---: |
| ![Banjo Recompiled title screen on Retroid Pocket 5](docs/assets/android-rp5/title.png) | ![Banjo Recompiled in-game widescreen](docs/assets/android-dual-screen/mumbos-mountain-primary.png) |

---

### Upstream vs. This Fork

> **Latest Verified Build:** [`android-v0.1.10`](https://github.com/dmillerzx/BanjoRecomp-Android/releases/latest) — verified 1080p 60 FPS on Retroid Pocket 5 (Snapdragon 865 / Adreno 650)

| | Upstream (`AurelioB` / `BanjoRecomp`) | This Fork (`dmillerzx/BanjoRecomp-Android`) |
| :--- | :--- | :--- |
| **Target Hardware** | Desktop / AYN Thor dual-screen | Android `arm64-v8a` handhelds (RP5 primary target) |
| **APK Releases / Obtainium** | Limited / older Android builds | Signed, Obtainium-ready APKs + `.sha256` checksums |
| **Key Additions** | Core N64 recomp & dual-screen base | Adreno 650 crash guard, Turnip driver loader, zero-touch MicroSD ROM scan, `VibratorManager` rumble fallback, `ZL`+`L1` crouch |
| **Issue Tracker** | Upstream trackers | [Android Issues](https://github.com/dmillerzx/BanjoRecomp-Android/issues) |

### What Makes This Android Fork Different

| Feature | Android Handheld Implementation |
| :--- | :--- |
| **Adreno 650 / RT64 Crash Guard** | Fixes Qualcomm Adreno 650 startup crashes and prevents null-`VkPipeline` driver `SIGSEGV` faults |
| **Turnip GPU Driver Loader** | Built-in AdrenoTools driver loader with `meta.json` extraction (supports Mesa Turnip v24.3.0 R9v2) |
| **Zero-Touch ROM Hydration** | Auto-scans `/storage/*/ROMs/n64/` for `Banjo-Kazooie (USA).z64` / `banjo.z64` (when storage is readable) or imports `.z64/.n64/.v64/.zip` via in-app Android file picker |
| **ROM & Log Diagnostics** | Detects unsupported ROM revisions/corrupt files with on-screen dialogs and writes persistent boot logs to `Android/data/com.aure.banjorecomp/files/banjo.log` |
| **Handheld Controls & Display** | `ZL` + `L1` crouch multi-bind, `VibratorManager` device-motor rumble fallback (`android-v0.1.10`), `WindowInsetsController` immersive mode, and `sensorLandscape` orientation |

---

### 🎮 Android Quick Start & Hardware Compatibility

1. **Download**: Grab the latest `BanjoRecompiled-v*-Android-ARM64.apk` from [GitHub Releases](https://github.com/dmillerzx/BanjoRecomp-Android/releases/latest).
2. **ROM Setup (Auto-Scan or In-App Picker)**: Provide an authentic **Banjo-Kazooie (USA) v1.0** ROM. You can **either** place `Banjo-Kazooie (USA).z64` or `banjo.z64` in `<MicroSD>/ROMs/n64/` or `Android/data/com.aure.banjorecomp/files/` for automatic zero-touch hydration on launch, **or** select any `.z64`, `.n64`, `.v64`, or `.zip` manually via the **in-app Android file picker** on first launch.
3. **Diagnostics & Logs**: Boot, ROM validation, and GPU driver logs are written to `Android/data/com.aure.banjorecomp/files/banjo.log`. Unsupported revisions (e.g., Rev A / v1.1) and invalid files display a clear explanation dialog rather than failing silently.
4. **Verified Hardware**: Verified at native 1080p, locked 60 FPS in `16:9` widescreen on **Retroid Pocket 5** (Snapdragon 865 / Adreno 650, Android 13) and compatible ARM64 handhelds.
5. **Obtainium Auto-Updates**: Add `https://github.com/dmillerzx/BanjoRecomp-Android` in Obtainium with APK filter `BanjoRecompiled-v.*-Android-ARM64\.apk$` to receive automatic updates.

---

## Features

- **Native Performance & Visuals**: High-framerate and `16:9` widescreen support, faithful audio, and original game behavior with modern QoL features such as note saving.
- **Mod & Texture Pack Support**: Full mod support, including local mod and texture-pack import (tested with [BK Reloaded](https://thunderstore.io/c/banjo-recompiled/p/GhostlyDark/BK_Reloaded/)).
- **Android Save Management**: Built-in **Save Management** page for importing/exporting saves and syncing `banjo-kazooie.bin` to an Android DocumentsUI folder (see [Android save storage](docs/plans/android-save-storage.md)).
- **Dual-Screen Companion Display (Supported Devices)**: On dual-screen handhelds (such as the upstream AYN Thor target), double-tapping toggles a live companion stats/collectibles display.

---

## Upstream Project & Credits

This Android port is based on **[AurelioB/BanjoRecomp-Android](https://github.com/AurelioB/BanjoRecomp-Android)** and **[BanjoRecomp/BanjoRecomp](https://github.com/BanjoRecomp/BanjoRecomp)**. See [README.original.md](README.original.md) for the original desktop overview and FAQ, and [docs/android-port.md](docs/android-port.md) for build notes.

Core upstream projects include:
- [N64: Recompiled](https://github.com/N64Recomp/N64Recomp) · [RT64](https://github.com/rt64/rt64) · [N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) · [RecompFrontend](https://github.com/N64Recomp/RecompFrontend) · [Banjo-Kazooie Decompilation](https://gitlab.com/banjo.decomp/banjo-kazooie)

---

## More Android Ports

Check out my other native Android ports on [github.com/dmillerzx](https://github.com/dmillerzx) (**OutRun 2006**, **Castlevania: SotN**, **Diddy Kong Racing**, **Banjo-Kazooie**, **SSX 3**, **TimeSplitters**, **DriftDroid**), or track automatic APK updates with [Obtainium-Emulation-Pack](https://github.com/dmillerzx/Obtainium-Emulation-Pack).

---

## Support

Every port I maintain stays free and open source. If this build saved you some tinkering or brought a favorite game back to your handheld, you can toss a tip toward my AI dev usage and extra Mali/Snapdragon test hardware on [GitHub Sponsors](https://github.com/sponsors/dmillerzx), [Ko-fi](https://ko-fi.com/dmillerzx), or [Buy Me a Coffee](https://buymeacoffee.com/dmillerzx). Zero pressure—just playing it and filing bug reports helps plenty.
