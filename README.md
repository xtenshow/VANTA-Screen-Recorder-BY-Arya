<div align="center">
  <img src="assets/branding/vanta-banner.svg" alt="VANTA Screen Recorder — in-game capture for GTA San Andreas and SA-MP" width="100%">
  <p><strong>In-game recording for GTA San Andreas and SA-MP.</strong></p>
  <p>Native C++ capture core · MoonLoader / Lua interface · Windows x86</p>
  <p>
    <a href="docs/BUILDING.md">Build from source</a> ·
    <a href="docs/ARCHITECTURE.md">Capture architecture</a> ·
    <a href="docs/README_FA.md">راهنمای فارسی</a>
  </p>
</div>

---

## VANTA

VANTA is an in-game screen recorder for **Grand Theft Auto: San Andreas and SA-MP**. It pairs a native Direct3D 9 capture and encoding core with a MoonLoader + mimgui interface, so recording can be controlled without leaving the game.

This repository is **source only**. It contains the C++ and Lua sources plus project documentation; compiled ASI, DLL, EXE, installer, video sample, and release packages are not committed.

## The interface

<div align="center">
  <img src="assets/screenshots/vanta-recorder-ui.webp" alt="Actual VANTA Screen Recorder in-game interface" width="428">
  <p><sub>The supplied screenshot of the real VANTA recorder panel.</sub></p>
</div>

## Key features

| Area | Details |
|---|---|
| In-game controls | Open the panel with `/record`; start, pause/resume, and save/stop a recording in-game. |
| Direct3D 9 capture | Capture is paced by the game's Present cycle. |
| Standard ring buffer | Three-slot asynchronous capture path; frames can be dropped when capacity is unavailable instead of blocking the game thread. |
| Experimental TSDC | Optional striped readback path, disabled by default. |
| Video output | H.264 video in MP4 through Windows Media Foundation. |
| Audio | Optional system-output capture through WASAPI loopback. This is not microphone recording. |
| Status and settings | Recording time, written/dropped frame counts, pause/readiness state, resolution, frame rate, bitrate, and audio controls. |

## Capture architecture

<div align="center">
  <img src="assets/diagrams/capture-pipeline.svg" alt="VANTA capture pipeline: Direct3D 9 capture, bounded frame queue, media writer, and MP4 output" width="100%">
</div>

The standard ring-buffer path is the recommended starting point. TSDC divides readback into stripes and schedules bounded work over multiple Present calls; it remains experimental and may behave differently across GPUs and drivers. A dedicated writer thread handles media output, while optional WASAPI loopback supplies system audio.

## Performance principles

- Keep Direct3D 9 device operations on the game/device-owning thread.
- Use delayed GPU-query readback and a small, bounded frame ring instead of waiting synchronously for every frame.
- Keep frame pools and queues bounded; drop frames under pressure rather than allowing unbounded work or stalling Present.
- Move CPU-side copying and media writing away from the render path. The writer thread runs below normal priority.

These are design goals, not a promise of zero frame-rate impact. Results depend on the game setup, GPU, drivers, and recording settings.

## Recording settings

| Setting | Available options |
|---|---|
| Resolution | 640×360, 854×480, 1280×720, 1920×1080 |
| Frame rate | 15, 20, 24, 30, or 60 FPS |
| Video bitrate | 300–12,000 Kbps |
| System audio | Optional WASAPI loopback capture |
| Capture mode | Standard ring buffer (recommended) or experimental TSDC (off by default) |
| Preferences | Saved through the Lua interface's INI configuration |

## Installation

VANTA needs a **32-bit GTA San Andreas / SA-MP** setup, an ASI Loader, MoonLoader, mimgui, and the MoonLoader INI configuration module (`inicfg`).

1. Build the native plugin locally using the [build instructions](docs/BUILDING.md).
2. Place the resulting `SA-MP-Recorder.asi` beside `gta_sa.exe`.
3. Copy `src/moonloader/SA-MP-Recorder.lua` into the game's `moonloader` folder.
4. Launch GTA San Andreas / SA-MP and enter `/record` in chat.

Keep the native plugin filename as `SA-MP-Recorder.asi`; the Lua loader expects that exact name. Recordings are saved in the game's `Recordings` folder.

## Build from source

**Requirements:** Windows with the Win32 build target, Visual Studio 2022 with *Desktop development with C++* and a Windows SDK, CMake 3.20 or newer, and internet access during the first configure so CMake FetchContent can retrieve MinHook v1.3.4.

Run these commands from the repository root in a Developer PowerShell for Visual Studio:

```powershell
cmake -S src/asi -B build/win32 -G "Visual Studio 17 2022" -A Win32
cmake --build build/win32 --config Release
```

The expected output is `build/win32/Release/SA-MP-Recorder.asi` (the exact path may vary by generator). Build output is local and ignored by Git. See [Building VANTA](docs/BUILDING.md) for the full requirements and test notes.

## Project structure

```text
VANTA-Screen-Recorder-BY-Arya/
├── assets/
│   ├── branding/
│   │   ├── vanta-banner.svg
│   │   └── tensho-channel-artwork.webp
│   ├── diagrams/
│   │   └── capture-pipeline.svg
│   └── screenshots/
│       └── vanta-recorder-ui.webp
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BUILDING.md
│   ├── CONTRIBUTING.md
│   ├── LICENSING.md
│   └── README_FA.md
├── src/
│   ├── asi/                 # Native C++ recorder core
│   └── moonloader/           # MoonLoader Lua interface
├── .gitignore
├── CHANGELOG.md
├── README.md
└── THIRD_PARTY_NOTICES.md
```

## You're invited

<table>
  <tr>
    <td align="center" width="32%">
      <img src="assets/branding/tensho-channel-artwork.webp" alt="Original Tensho Records Telegram channel artwork" width="180">
    </td>
    <td valign="middle">
      <sub>YOU'RE INVITED</sub><br>
      <strong>JOIN OUR CHANNEL</strong><br>
      <a href="https://t.me/TenshoRecords">@TenshoRecords</a>
    </td>
  </tr>
</table>

Project updates and community posts are shared on the official Telegram channel.

## Credits

**A project by Arya.**

---

<div align="center">
  <sub>VANTA Screen Recorder · Source only · No prebuilt binaries</sub>
</div>
