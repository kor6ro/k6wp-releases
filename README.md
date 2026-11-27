# K6WP 0.1 Beta — Windows live wallpaper

K6WP is a native live-wallpaper app for Windows: a resident Rust engine renders
video and images straight to the desktop, and an egui Studio manages the
library, playlists, compression, preview, lock-screen still and settings.

**This is the public release channel only. K6WP is closed source; no source
code is published here.** This repository contains the compiled installer,
portable ZIP, checksums and the EULA.

## Download

- **[K6WP 0.1 Beta installer](https://github.com/kor6ro/k6wp-releases/releases/tag/v0.1.0-beta.1)** — recommended
- Portable ZIP is attached to the same release
- Verify every download with `CHECKSUMS.txt` (SHA-256)

## Requirements

- Windows 10/11 x64
- Microsoft Visual C++ 2015–2022 Redistributable (x64)
- No FFmpeg, Qt, libmpv or Vulkan loader is required
- No telemetry

## Install

1. Run `K6WP-native-0.1.0-beta.1-setup.exe` (per-user install, no elevation).
2. Accept the EULA.
3. Open **K6WP Studio**, add your media, then press **Apply**.
4. Enable **Start the engine with Windows** if you want the wallpaper to resume
   at login. Only the engine starts; Studio stays closed.

The portable ZIP can be extracted anywhere and run with `k6wp-studio.exe`.
User data lives in `%LOCALAPPDATA%\K6WP` and is not removed by uninstall.

## Beta notes

- This is pre-release software; expect changes and keep backups.
- The binaries are currently **unsigned**. Windows SmartScreen may warn; check
  the SHA-256 against `CHECKSUMS.txt` before running.
- The source code stays private. Reverse engineering and redistribution of
  modified binaries are prohibited by the EULA.

## Files

| File | Purpose |
| --- | --- |
| `K6WP-native-0.1.0-beta.1-setup.exe` | Installer (recommended) |
| `K6WP-native-0.1.0-beta.1.zip` | Portable build |
| `CHECKSUMS.txt` | SHA-256 for the downloads |
| `EULA.md` | End user license agreement |
| `RELEASE-NOTES.md` | What changed in 0.1 Beta |

Website: https://k6wp.k6devs.my.id
