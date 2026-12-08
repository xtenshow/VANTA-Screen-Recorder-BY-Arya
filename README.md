<div align="center">
  <img src="assets/vanta-banner.svg" alt="VANTA Screen Recorder — in-game recording for GTA San Andreas and SA-MP" width="100%" />
  <p><strong>In-game capture. A quieter footprint. Your gameplay, your way.</strong></p>
  <p>
    <a href="docs/README_FA.md">فارسی</a> ·
    <a href="docs/BUILDING.md">Build from source</a> ·
    <a href="docs/ARCHITECTURE.md">Architecture</a>
  </p>
  <p>
    <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white">
    <img alt="Lua" src="https://img.shields.io/badge/UI-MoonLoader%20%2F%20Lua-2C2D72?style=flat-square&logo=lua&logoColor=white">
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%20x86-0078D6?style=flat-square&logo=windows&logoColor=white">
    <img alt="Repository policy" src="https://img.shields.io/badge/repository-source%20only-BF3048?style=flat-square">
  </p>
</div>

---

## VANTA Screen Recorder

**VANTA** is an in-game screen recorder for **Grand Theft Auto: San Andreas and SA-MP**. It combines a native Direct3D 9 capture/encoding core with a MoonLoader + mimgui interface, so recording can be started and controlled from inside the game.

This repository contains **source code and documentation only**. It intentionally does not contain ready-built <code>.asi</code>, <code>.dll</code>, <code>.exe</code>, installer, or release packages.

> The project is designed to keep capture work away from the game's critical path where possible. Actual frame-rate impact and recording stability depend on the machine, graphics driver, game setup, and selected recording settings.

## Highlights

| Area | What is included |
|---|---|
| In-game controls | Open the VANTA panel with <code>/record</code>; start, pause/resume, and save/stop a recording without leaving the game. |
| Capture core | Direct3D 9 Present hook with an asynchronous ring-buffer path. |
| Optional TSDC | Experimental striped GPU readback path, disabled by default and exposed under Advanced settings. |
| Video | H.264 MP4 encoding through Windows Media Foundation. |
| Audio | Optional system-output capture through WASAPI loopback (not microphone input). |
| Settings | Resolution, frame rate, bitrate, and audio toggle; settings are persisted in an INI file. |
| Feedback | Recording timer, written-frame count, dropped-frame count, pause state, and recorder readiness. |

### Capture settings in the current Lua UI

- **Resolution:** 640×360, 854×480, 1280×720, or 1920×1080.
- **Frame rate:** 15, 20, 24, 30, or 60 FPS.
- **Bitrate:** 300–12,000 Kbps in the UI.
- **Audio:** optional system audio.
- **Advanced:** experimental TSDC capture. Leave it off unless you are specifically testing that path.

The UI source currently identifies itself as **revision 1.1** in its header. The in-game footer still displays <code>VANTA 1.0</code>.

## Quick start

VANTA is a source project; you must build the native plugin yourself.

1. Install the requirements listed in [Building from source](docs/BUILDING.md).
2. Build the Win32 target with CMake and Visual Studio.
3. Put the resulting <code>SA-MP-Recorder.asi</code> beside <code>gta_sa.exe</code>.
4. Copy [<code>src/moonloader/SA-MP-Recorder.lua</code>](src/moonloader/SA-MP-Recorder.lua) into the game's <code>moonloader</code> folder.
5. Launch the game and enter <code>/record</code>.

The MoonLoader script expects the native plugin to be named **<code>SA-MP-Recorder.asi</code>** and to be located beside the game executable. Recordings are written to the game's <code>Recordings</code> folder.

## Source layout

~~~text
VANTA-Screen-Recorder-BY-Arya/
├── assets/
│   └── vanta-banner.svg
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BUILDING.md
│   ├── CONTRIBUTING.md
│   ├── README_FA.md
│   └── LICENSING.md
├── src/
│   ├── asi/
│   │   ├── CMakeLists.txt
│   │   ├── recorder.cpp
│   │   ├── tsdc_capture.cpp
│   │   └── tsdc_capture.h
│   └── moonloader/
│       └── SA-MP-Recorder.lua
├── .gitignore
├── CHANGELOG.md
├── README.md
└── THIRD_PARTY_NOTICES.md
~~~

## Important notes

- The **standard ring-buffer capture path** is the recommended default.
- **TSDC is experimental**. Its performance and compatibility can vary by GPU and driver.
- The native core targets **32-bit Windows / Win32** and uses Windows APIs including Direct3D 9, Media Foundation, and WASAPI.
- Capturing system audio records audio routed through the default playback device; it is not a dedicated microphone recorder.
- A successful compilation is not the same as a successful in-game test. Test short recordings, longer recordings, pause/resume, and stop/finalization on the target setup.
- No project-wide open-source license has been selected yet. See [Licensing](docs/LICENSING.md) before redistributing or reusing this code.

## Credits

**A project by Arya.**  
VANTA is built around the idea of a practical, in-game recorder for SA-MP players.

---

<div align="center">
  <sub>VANTA Screen Recorder · Source repository · No prebuilt binaries</sub>
</div>
