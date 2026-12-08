# Known issues and validation status

A long-recording shutdown problem has been reported: recordings around 4–6 minutes or longer may crash GTA when Save & Stop is pressed, and the MP4 may not be saved.

## Current source status

A stop/drain lifecycle patch has been applied to `src/asi/recorder.cpp`, and the saving-state UI/API integration is present in `src/moonloader/SA-MP-Recorder.lua`. The patch separates capture acceptance from writer shutdown, drains accepted TSDC work on the D3D9 owner thread, joins the audio producer before stopping the writer, drains both writer queues, and finalizes on a CPU-side worker thread.

The Fable 5.2 shutdown-order diagnosis is a plausible root-cause explanation. The fix is **not yet runtime-verified**. Do not describe the crash as definitively fixed until the validation below passes.

## Required validation

- Build the native plugin with Visual Studio 2022 / MSVC using the Win32 CMake configuration.
- Record short, 4-minute, 6-minute, and 10–15-minute clips.
- Test audio enabled and disabled.
- Test the standard capture path and the optional TSDC path.
- Stop while the game is under load and while queue pressure is present.
- Test stop requests from both the game/device thread and a non-device thread.
- Test repeated Stop requests and immediate Start after Stop.
- Confirm each resulting MP4 opens, includes the expected tracks, and has a plausible duration.

## Reporting a problem

Include the game/client version, Windows edition, GPU/driver, recording resolution/FPS/bitrate, capture mode, audio setting, the exact sequence before the failure, and `moonloader.log` where available. Do not upload private account tokens or unrelated personal files.
