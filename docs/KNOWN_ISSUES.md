# Known issues and validation status

## Reported problem

Recordings around 4–6 minutes or longer could crash GTA when Save & Stop was pressed, and the MP4 was often not saved. Frame loss while recording was also high.

## What v1.1 changes

The 6-minute crash was consistent with a **video-timeline defect, not a shutdown-order one**. Every video sample was given a fixed `1/fps` duration while its timestamp came from the real capture time. Because SA-MP drops frames whenever the game is busy, the video track's clock fell further behind the audio track and the wall clock with every dropped frame, so after a few minutes finalize was asked to close an MP4 whose two streams no longer lined up. v1.1 derives each sample's duration from the real gap to the next frame, forces monotonic timestamps on both streams, and keeps audio within 250 ms of video so the sink writer cannot pile up minutes of audio. Shutdown is additionally bounded, exception-safe and device-loss aware. The full list is in [CHANGELOG](../CHANGELOG.md).

A second, independent risk was raised during review and is addressed as far as is safe: Media Foundation allocated a fresh multi-megabyte buffer for every frame inside a 32-bit process. NV12 input (accepted by hardware encoders natively, roughly half the bytes) and RGB32 fallback reduce that churn; a full refcounted Media Foundation buffer pool is deliberately **not** included yet, because it cannot be proven safe without a Windows run.

## Status

- Source-level change, compiled for Win32 (x86) with a cross toolchain.
- **Not** run inside GTA San Andreas / SA-MP. CI verifies compilation and packaging only.
- Do not treat the long-recording crash as closed until the matrix below passes.

## Required validation

- Short clip, then 4-, 6- and 12-minute clips, audio on and off.
- Standard ring path and the optional TSDC path.
- Stop while the game is under load, while the queue is full, and from both the device thread and a non-device thread.
- Repeated Stop presses, and Start immediately after Stop.
- Change resolution in-game (device reset) mid-recording.
- Audio/video sync at the end of a 12-minute clip, and overall colour (NV12 path).
- Confirm each MP4 opens, has both tracks, and has a duration close to the recording time.

## Reading `Recordings\vanta.log`

Every session appends to `Recordings\vanta.log` (2 MB cap, rotated once per session). A healthy session looks like:

~~~text
=== session start 856x482 @ 30 fps, 4000 kbps, audio=1, capture=ring, input=NV12
t=10000 ms written=... dropped=... audio_drop=... ahead=0 order=0 conv=0 q=0 lag_ms=... free_mb=...
stop requested from the device thread (written=... dropped=...)
finalize: producers stopped ...
writer: drained, finalize ...
writer: finalize ok
finalize: done
~~~

- `free_mb` falling steadily across a session points at the memory theory.
- A large or growing `lag_ms`, `ahead` or `order` count points at the timeline.
- `finalize: writer did not finish within 20 s` with the game still alive means the old crash is now a reported error instead of a hang — send that log.
- Every `ERROR` line carries the HRESULT that caused it.

## Reporting a problem

Include the game/client version, Windows edition, GPU/driver, recording resolution/FPS/bitrate, capture mode, audio setting, the exact sequence before the failure, `moonloader.log`, and `Recordings\vanta.log`. Do not upload private account tokens or unrelated personal files.

## Still open

- Fragmented MP4 output (`MFCreateFMPEG4MediaSink`) would make a save near-instant and leave a playable file even after a hard crash, but it changes the container; it needs its own validation pass on editors and players.
- A refcounted Media Foundation buffer pool to remove the last per-frame allocation.
