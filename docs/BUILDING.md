# Building VANTA from source

This repository intentionally stores source code only. Build the native plugin locally; no compiled plugin or installer is committed here.

## Requirements

- Windows with the **32-bit / Win32** build target available.
- Visual Studio 2022 with **Desktop development with C++** and a Windows SDK.
- CMake 3.20 or newer.
- Internet access during the first CMake configure, so FetchContent can retrieve MinHook v1.3.4.
- For in-game use: 32-bit GTA San Andreas, an ASI Loader, MoonLoader, mimgui, and the MoonLoader INI configuration module.

The CMake project requests the Windows 7 API baseline through _WIN32_WINNT=0x0601. This is a build target setting, not a guarantee that every driver or Windows installation will behave identically.

## Configure and build

Open a Developer PowerShell for Visual Studio, change to the repository root, and run:

~~~powershell
cmake -S src/asi -B build/win32 -G "Visual Studio 17 2022" -A Win32
cmake --build build/win32 --config Release
~~~

Expected output:

~~~text
build/win32/Release/SA-MP-Recorder.asi
~~~

The exact output location can vary with the CMake generator and configuration.

## Install into the game

1. Copy your locally built SA-MP-Recorder.asi beside gta_sa.exe.
2. Copy src/moonloader/SA-MP-Recorder.lua into the game's moonloader folder.
3. Confirm that MoonLoader, mimgui, and the required Lua modules are installed.
4. Start GTA San Andreas / SA-MP and enter /record in chat.

The Lua script loads the native plugin by its expected filename, SA-MP-Recorder.asi. Keep that filename unchanged unless you also update the script.

## First test

Start with a short recording at a modest resolution and frame rate. Verify that the MP4 plays correctly, then separately test pause/resume and Save & Stop. TSDC is experimental and disabled by default; test it only after the standard capture path is working.

A successful build does not replace testing inside the game. Driver differences, injected plugins, game modifications, and device resets can affect capture stability.

## Build artifacts

Build output is ignored by Git. Do not commit .asi, .dll, .exe, object files, generated installers, or release archives to this source repository.
