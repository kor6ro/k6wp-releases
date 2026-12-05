# K6WP Release Notes

## K6WP 0.2 Beta (`0.2.0-beta.1`)

**Date:** 2026-12-05
**Download:** https://github.com/kor6ro/k6wp-releases/releases/tag/v0.2.0-beta.1

### Highlights

- **Resource efficiency & deep sleep**: event-driven idle loops (`INFINITE` wait when stopped/paused/unloaded), automatic `UnloadMachine` decoder unload during continuous invisible pauses, working-set & `IDXGIDevice3::Trim()` cleanup, single-decoder transitions on Eco/Balanced presets, and idle-only Windows EcoQoS.
- **Native monitor-matched compression (zero FFmpeg)**: aspect-ratio-preserving monitor sizing, smart-skip for already-optimal H.264 files, GPU hardware-first encoding with automatic CPU fallback (`Auto / Hardware / Software`), wired CRF (`16..=28`) via `ICodecAPI` Quality-VBR + low-DPB tuning, up to 60 FPS compression, reusable `Nv12Scaler`, and a non-destructive 2 GiB LRU variant cache with **Restore original** and **Clean variant cache**.
- **Smoother 60 FPS playback**: monitor-capped `NativeVideoSession` transfer textures, 60 FPS partial-occlusion cadence on Balanced (30 FPS on Eco), removed 24 FPS battery judder cap, 4 ms timer-jitter tolerance, and `0.5x–2.0x` playback speed + `PerformancePreset` (`Hemat / Seimbang / Maksimal`) controls.
- **Studio UI & packaging**: per-card optimization status badges (`Optimizing…`, `Queued`, `Optimized`, `Original`), file size & savings metadata, top optimization progress banner with Cancel, automatic active-wallpaper/playlist sync, and embedded `k6wp-on.ico` icons in both `k6wp-engine.exe` and `k6wp-studio.exe`.

---

## K6WP 0.1 Beta (`0.1.0-beta.1`)

**Date:** 2026-11-28
**Download:** https://github.com/kor6ro/k6wp-releases/releases/tag/v0.1.0-beta.1

### Highlights

- egui Studio is the shipping UI: library grid, search/filter/sort, import, preview HUD, playlist editor, compression, settings, engine status.
- Native Media Foundation playback, thumbnails and H.264 compression. No Qt, libmpv, FFmpeg, Vulkan loader or legacy C++ renderer in the package.
- Per-monitor wallpaper, fit mode, transition, monitor target and playlist rotation. Rotation continues in the engine when Studio is closed.
- Lock-screen still sync and fast boot: the last applied wallpaper stays visible while the engine starts.
- Engine-only autostart; no Studio window at login.
- Engine IPC sessions stay connected while the Studio is open; the status chip no longer flashes offline on a transient apply or poll failure.

## Install & Limitations

- Download the installer from [GitHub Releases](https://github.com/kor6ro/k6wp-releases/releases/latest), accept the EULA, and launch K6WP Studio. The portable ZIP is also available.
- Beta software; binaries are unsigned (verify SHA-256 in [`CHECKSUMS.txt`](CHECKSUMS.txt)).
- Windows 10/11 x64 only; Microsoft Visual C++ 2015–2022 Redistributable (x64) is required.
- Source code is not published. No telemetry.
