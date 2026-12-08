# Installation and prerequisites

This guide lists the runtime requirements for the VANTA game package. The release archive contains VANTA's own files and this guide; it does not bundle third-party mod loaders, libraries, or the game itself.

## Required game environment

- **GTA San Andreas, 32-bit PC edition**, with a compatible SA-MP client installed.
- **Windows 10 or Windows 11** recommended. The native plugin is built for Win32/x86 and uses Direct3D 9, Windows Media Foundation, and WASAPI.
- **ASI Loader** — required so the game can load `SA-MP-Recorder.asi`. Silent's ASI Loader project and releases: https://github.com/GTAmodding/ASI-Loader/releases. If an ASI Loader is already installed and working, keep using it; do not install a second loader alongside it. Back up files before replacing a loader DLL.
- **MoonLoader** — required to run the .lua interface. Project/download page: https://blast.hk/threads/13305/ . Follow the MoonLoader project's instructions for a compatible GTA San Andreas installation.
- **mimgui 1.7.1** — required by this UI (`require 'mimgui'`). Use the matching legacy MoonLoader package: https://github.com/THE-FYP/mimgui/releases/tag/v1.7.1 . Install the `mimgui` folder under `GTA San Andreas/moonloader/lib/`.

## MoonLoader modules

The script imports these modules at startup:

- `ffi` — LuaJIT FFI, provided by the MoonLoader runtime; no separate FFI installer is required when MoonLoader is installed correctly.
- `bit` — LuaJIT bit operations, provided by the same runtime.
- `inicfg` — MoonLoader's INI configuration module. A standard MoonLoader setup provides it in its library environment. Confirm `inicfg` can be required if the script reports a missing-module error.
- `mimgui` — install separately as shown above if it is not already present.

The script's configuration is saved as `SA-MP-Recorder.ini` in MoonLoader's configuration area.

## Windows media components

VANTA creates MP4 files through **Windows Media Foundation** and encodes H.264 through the installed Media Foundation transforms.

- On standard Windows 10/11 editions, Media Foundation is part of Windows.
- On **Windows 10/11 N editions**, install the Microsoft **Media Feature Pack** from Settings → Apps → Optional features → Add an optional feature → Media Feature Pack, then restart Windows. Microsoft instructions: https://support.microsoft.com/en-us/windows/experience/platform-variants/media-feature-pack-for-windows-10-11-n-february-2023 .

If Windows Media Foundation or an H.264 encoder is unavailable, recorder initialization may fail. Check the in-game error message before changing other components.

## Install VANTA

1. Install and test the game, SA-MP, an ASI Loader, and MoonLoader first.
2. Install mimgui 1.7.1 into `moonloader/lib/mimgui/`.
3. Extract `VANTA-SA-MP-Game-Files.zip` from the VANTA release.
4. Copy `SA-MP-Recorder.asi` beside `gta_sa.exe`.
5. Copy `moonloader/SA-MP-Recorder.lua` into the game's `moonloader/` folder.
6. Keep the native plugin name exactly `SA-MP-Recorder.asi`.
7. Start the game, wait for MoonLoader to initialize, and enter `/record` in chat.

The plugin creates a `Recordings` folder in the game directory and writes MP4 files there.

## Troubleshooting checklist

- **The /record command or panel does not appear:** check that MoonLoader created `moonloader.log`, and confirm the Lua script is in `moonloader/` rather than `moonloader/lib/`.
- **The UI reports module mimgui not found:** verify the folder layout is `moonloader/lib/mimgui/` and that the legacy v1.7.1 package is installed.
- **The ASI core does not load:** confirm the ASI Loader is active, the file is beside `gta_sa.exe`, and the filename is unchanged.
- **The encoder cannot initialize:** verify Windows Media Foundation is available; Windows N editions need the Media Feature Pack.
- **The UI displays SAVING MP4...:** the writer is still draining and finalizing. Wait for the state to clear before starting another recording.

For crashes or incomplete MP4 files, include `moonloader.log`, the recorder error shown in the UI, the selected capture mode, and whether system audio was enabled when reporting the issue. Long-duration stability remains under validation; see [Known issues](KNOWN_ISSUES.md).

## Not bundled

VANTA does not include or redistribute GTA San Andreas, SA-MP, open.mp, MoonLoader, an ASI Loader, mimgui, or Microsoft Windows components. Use the linked upstream project pages and their own installation instructions.
