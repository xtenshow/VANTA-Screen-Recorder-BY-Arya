<div align="center">
  <img src="assets/branding/vanta-banner.svg" alt="VANTA Screen Recorder — in-game capture for GTA San Andreas and SA-MP" width="100%">
  <p><strong>In-game recording for GTA San Andreas and SA-MP.</strong></p>
  <p>Native C++ capture core · MoonLoader / Lua interface · Windows x86</p>
  <p>
    <a href="https://github.com/xtenshow/VANTA-Screen-Recorder-BY-Arya/actions/workflows/build-windows.yml"><img src="https://github.com/xtenshow/VANTA-Screen-Recorder-BY-Arya/actions/workflows/build-windows.yml/badge.svg" alt="Build and release"></a>
    <a href="https://img.shields.io/github/v/release/xtenshow/VANTA-Screen-Recorder-BY-Arya?include_prereleases&label=release"><img src="https://img.shields.io/github/v/release/xtenshow/VANTA-Screen-Recorder-BY-Arya?include_prereleases&label=release" alt="Latest release"></a>
  </p>
  <p>
    <a href="https://github.com/xtenshow/VANTA-Screen-Recorder-BY-Arya/releases">Downloads</a> ·
    <a href="docs/INSTALLATION.md">Installation & prerequisites</a> ·
    <a href="docs/BUILDING.md">Build from source</a> ·
    <a href="docs/ARCHITECTURE.md">Capture architecture</a> ·
    <a href="docs/README_FA.md">راهنمای فارسی</a>
  </p>
</div>

---

## VANTA

VANTA is an in-game screen recorder for **Grand Theft Auto: San Andreas and SA-MP**. It pairs a native Direct3D 9 capture and encoding core with a MoonLoader + mimgui interface, so recording can be controlled without leaving the game.

## Downloads

Open the **[GitHub Releases](https://github.com/xtenshow/VANTA-Screen-Recorder-BY-Arya/releases)** page and download `VANTA-SA-MP-Game-Files.zip` from the newest release. That package contains the native ASI plugin, the MoonLoader script, and an installation/prerequisites guide. A separate source archive and SHA-256 checksums are published alongside it.

The first release is marked **pre-release** because the stop/finalization changes have been applied at source level, but long-duration in-game validation is still required. Please read [Known issues and validation status](docs/KNOWN_ISSUES.md) before relying on long recordings.

## Key features

| Area | Details |
|---|---|
| In-game controls | Open the panel with `/record`; start, pause/resume, and save/stop a recording in-game. |
| Direct3D 9 capture | Capture is paced by the game's Present cycle. |
| Standard ring buffer | Three-slot asynchronous capture path; frames can be dropped when capacity is unavailable instead of blocking the game thread. |
| Experimental TSDC | Optional striped readback path, disabled by default. |
| Video output | H.264 video in MP4 through Windows Media Foundation. |
| Audio | Optional system-output capture through WASAPI loopback. This is not microphone recording. |
| Saving state | The interface reports `SAVING MP4...` while the writer drains and finalizes. |
| Status and settings | Recording time, written/dropped frame counts, pause/readiness state, resolution, frame rate, bitrate, and audio controls. |

## Capture architecture

<div align="center">
  <img src="assets/diagrams/capture-pipeline.svg" alt="VANTA capture pipeline: Direct3D 9 capture, bounded frame queue, media writer, and MP4 output" width="100%">
</div>

The standard ring-buffer path is the recommended starting point. TSDC divides readback into stripes and schedules bounded work over multiple Present calls; it remains experimental and may behave differently across GPUs and drivers. A dedicated writer thread handles media output, while optional WASAPI loopback supplies system audio.

## Prerequisites

For the exact dependency list, version guidance, and official download locations, see **[Installation & prerequisites](docs/INSTALLATION.md)**.

At minimum, a game installation needs:

- A 32-bit GTA San Andreas installation with a compatible SA-MP client.
- An ASI Loader to load `SA-MP-Recorder.asi`.
- MoonLoader and the `mimgui` module for the in-game interface.
- The `inicfg`, LuaJIT `ffi`, and `bit` modules supplied by the MoonLoader environment.
- Windows with Media Foundation available. Windows 10/11 N editions need Microsoft's Media Feature Pack.

VANTA does **not** redistribute GTA San Andreas, SA-MP, MoonLoader, ASI Loader, or mimgui. Download those components from their respective project pages.

## Quick installation

1. Install the prerequisites listed in [Installation & prerequisites](docs/INSTALLATION.md). Do not install a second ASI Loader if one is already working in your game directory.
2. Extract `VANTA-SA-MP-Game-Files.zip` from the latest release.
3. Copy `SA-MP-Recorder.asi` into the folder containing `gta_sa.exe`.
4. Copy `moonloader/SA-MP-Recorder.lua` into the game's `moonloader` folder.
5. Keep the filename `SA-MP-Recorder.asi` unchanged; the Lua interface loads that exact path.
6. Launch GTA San Andreas / SA-MP and enter `/record` in chat.

Recordings are saved in the game's `Recordings` folder. The downloadable package includes a plain-text copy of these steps.

## Recording settings

| Setting | Available options |
|---|---|
| Resolution | 640×360, 854×480, 1280×720, 1920×1080 |
| Frame rate | 15, 20, 24, 30, or 60 FPS |
| Video bitrate | 300–12,000 Kbps |
| System audio | Optional WASAPI loopback capture |
| Capture mode | Standard ring buffer (recommended) or experimental TSDC (off by default) |
| Preferences | Saved through the Lua interface's INI configuration |

## Stop / finalization update

The current source separates the capture boundary from writer shutdown:

- New Present-frame capture is closed before the writer is stopped.
- D3D9 and TSDC drain/release remain on the device-owning game thread.
- Accepted TSDC drain callbacks can still submit their final frames while capture is closing.
- The audio producer is stopped and joined before the writer is told that no more samples can arrive.
- The writer drains both queues before Media Foundation finalization.
- CPU-side joins and finalization run on a dedicated finalizer thread.
- `Recorder_IsFinalizing()` and the Lua `SAVING MP4...` state expose the saving phase.

This is an **implemented source-level change, not proof that the reported long-recording crash is fixed**. A successful CI build verifies compilation and packaging only; it does not replace recording and MP4 playback tests inside SA-MP. See [Known issues](docs/KNOWN_ISSUES.md).

## Build from source

Build requirements are Visual Studio 2022 with the **Desktop development with C++** workload and a Windows SDK, CMake 3.20+, and internet access on first configure to fetch MinHook v1.3.4. The build targets **Win32 / x86**, not x64.

~~~powershell
cmake -S src/asi -B build/win32 -G "Visual Studio 17 2022" -A Win32
cmake --build build/win32 --config Release
~~~

See [Building VANTA](docs/BUILDING.md) for the full build and CI details. MinHook is fetched and statically linked during the build; end users do not need a separate MinHook installation.

## Project structure

~~~text
VANTA-Screen-Recorder-BY-Arya/
├── .github/workflows/       # Win32 build and release automation
├── assets/                 # Repository artwork and diagrams
├── docs/                   # Installation, architecture, build, and validation notes
├── src/
│   ├── asi/                 # Native C++ recorder core
│   └── moonloader/          # MoonLoader Lua interface
├── CHANGELOG.md
├── README.md
└── THIRD_PARTY_NOTICES.md
~~~

## Credits

**A project by Arya.**

Community updates: [@TenshoRecords](https://t.me/TenshoRecords)
