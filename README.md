# K6WP — Windows live wallpaper

**Latest release:** [K6WP 0.3 Beta (`v0.3.0-beta.1`)](https://github.com/kor6ro/k6wp-releases/releases/latest) · Website: https://k6wp.k6devs.my.id

K6WP is a native live-wallpaper app for Windows packaged as a **single binary (`k6wp.exe`)**: a resident Rust engine renders video, image, and VRM 1.0 avatar wallpapers straight to the desktop (`k6wp.exe --engine`), and a new GPUI Studio manages the library, playlists, VRM inspector, native compression, preview, lock-screen still and settings.

**This is the public release channel only. K6WP is closed source; no source
code is published here.** Release binaries (installer, portable ZIP, and
checksums) are published on [GitHub Releases](https://github.com/kor6ro/k6wp-releases/releases).

## Download

- **[Latest release page (`v0.3.0-beta.1`)](https://github.com/kor6ro/k6wp-releases/releases/latest)**
- **[K6WP 0.3 Beta Installer (`K6WP-native-0.3.0-beta.1-setup.exe`)](https://github.com/kor6ro/k6wp-releases/releases/download/v0.3.0-beta.1/K6WP-native-0.3.0-beta.1-setup.exe)** — recommended
- **[K6WP 0.3 Beta Portable ZIP (`K6WP-native-0.3.0-beta.1.zip`)](https://github.com/kor6ro/k6wp-releases/releases/download/v0.3.0-beta.1/K6WP-native-0.3.0-beta.1.zip)**
- **[All releases & archive](https://github.com/kor6ro/k6wp-releases/releases)** (including `v0.2.0-beta.1` and `v0.1.0-beta.1`)
- Verify every download against [`CHECKSUMS.txt`](CHECKSUMS.txt) (SHA-256)

## Requirements

- Windows 10/11 x64
- Microsoft Visual C++ 2015–2022 Redistributable (x64)
- No FFmpeg, Qt, libmpv, or Vulkan loader is required (100% native Media Foundation + D3D11 + DirectComposition)
- No telemetry

## Install

1. Run `K6WP-native-0.3.0-beta.1-setup.exe` (per-user install, no elevation). Upgrading from `0.2 Beta` automatically removes retired split binaries and loose `.ico` files.
2. Accept the EULA.
3. Open **K6WP Studio** (`k6wp.exe`), add your video/image/VRM 1.0 media, then press **Apply**.
4. Enable **Start the engine with Windows** if you want the wallpaper to resume
   at login. Only the engine (`k6wp.exe --engine`) starts; Studio stays closed.

The portable ZIP can be extracted anywhere and run directly via `k6wp.exe` (icons are embedded; no loose `.ico` files).
User data lives in `%LOCALAPPDATA%\K6WP` and is not removed by uninstall.

## Beta notes

- This is pre-release software; expect changes and keep backups.
- The binaries are currently **unsigned**. Windows SmartScreen may warn; check
  the SHA-256 against [`CHECKSUMS.txt`](CHECKSUMS.txt) before running.
- The source code stays private. Reverse engineering and redistribution of
  modified binaries are prohibited by [`EULA.md`](EULA.md).

## Repository files

| File | Purpose |
| --- | --- |
| [`RELEASE-NOTES.md`](RELEASE-NOTES.md) | Release notes for `0.3 Beta`, `0.2 Beta`, and `0.1 Beta` |
| [`CHECKSUMS.txt`](CHECKSUMS.txt) | SHA-256 checksums for all published builds |
| [`EULA.md`](EULA.md) | End user license agreement |
