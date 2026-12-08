# Building VANTA from source

The native recorder is a **32-bit Windows ASI plugin**. Build it with MSVC using the Win32 target; an x64 build will not load into the 32-bit game process.

## Build prerequisites

- Windows 10/11 development machine.
- Visual Studio 2022 with the **Desktop development with C++** workload.
- MSVC v143 toolset and a Windows 10/11 SDK installed through Visual Studio Installer.
- CMake 3.20 or newer.
- Git and internet access on first configure, because CMake FetchContent retrieves MinHook v1.3.4.

The end-user runtime prerequisites are separate from build prerequisites. See [Installation & prerequisites](INSTALLATION.md).

## Configure and build

Open **Developer PowerShell for VS 2022** at the repository root:

~~~powershell
cmake -S src/asi -B build/win32 -G "Visual Studio 17 2022" -A Win32
cmake --build build/win32 --config Release --parallel
~~~

Expected output:

~~~text
build/win32/Release/SA-MP-Recorder.asi
~~~

The exact output location may vary by generator, so automation searches the build directory for the expected filename and fails if it is missing.

## Native dependencies

- **MinHook v1.3.4** is downloaded by CMake FetchContent and statically linked into the ASI. End users do not install MinHook separately.
- Direct3D 9, Media Foundation, COM, and WASAPI are Windows SDK / operating-system APIs linked by the native target.
- CMake configures the MSVC static runtime (/MT) for the native target.

See `THIRD_PARTY_NOTICES.md` for the MinHook BSD-2-Clause notice.

## GitHub Actions build and release

`.github/workflows/build-windows.yml` builds on a Windows Server 2022 runner with the Visual Studio 2022 generator and `-A Win32`. After a successful compile it:

1. Checks that `SA-MP-Recorder.asi` was produced and is PE machine type x86 (`0x014c`).
2. Packages the ASI, MoonLoader script, installation guide, and third-party notices.
3. Produces a source archive, build metadata, and SHA-256 checksums.
4. Publishes a GitHub **pre-release** with the files attached. The pre-release label is intentional until long-duration in-game tests pass.

A successful CI build proves compile/package completion on the runner; it does not prove runtime stability on every game setup or GPU driver.

## Install the local build

1. Copy `SA-MP-Recorder.asi` beside `gta_sa.exe`.
2. Copy `src/moonloader/SA-MP-Recorder.lua` into the game's `moonloader/` folder.
3. Install MoonLoader and mimgui as described in [Installation & prerequisites](INSTALLATION.md).
4. Launch GTA San Andreas / SA-MP and enter `/record`.

## Validation still required

Test the standard capture path first, with short clips, then test audio on/off and longer clips. TSDC is experimental and disabled by default. See [Known issues](KNOWN_ISSUES.md) for the requested 4-, 6-, and 10–15-minute validation matrix.
