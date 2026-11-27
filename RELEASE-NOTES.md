# K6WP 0.1 Beta — release notes

**Version:** 0.1.0-beta.1
**Date:** 2026-11-28
**Channel:** first public beta

## Highlights

- egui Studio is the shipping UI: library grid, search/filter/sort, import,
  preview HUD, playlist editor, compression, settings, engine status.
- Native Media Foundation playback, thumbnails and H.264 compression. No Qt,
  libmpv, FFmpeg, Vulkan loader or legacy C++ renderer in the package.
- Per-monitor wallpaper, fit mode, transition, monitor target and playlist
  rotation. Rotation continues in the engine when Studio is closed.
- Lock-screen still sync and fast boot: the last applied wallpaper stays
  visible while the engine starts.
- Engine-only autostart; no Studio window at login.
- Engine IPC sessions stay connected while the Studio is open; the status chip
  no longer flashes offline on a transient apply or poll failure.

## Install

Download the installer from this release, accept the EULA, and launch K6WP
Studio. The portable ZIP is also available.

## Known limitations

- Beta software; APIs and UI may change.
- Binary is unsigned; SmartScreen may warn. Verify SHA-256.
- Windows 10/11 x64 only.
- Microsoft Visual C++ 2015–2022 Redistributable (x64) is required.
- Source code is not published. No telemetry.

## Checksums

See `CHECKSUMS.txt` in this repository or on the release page.
