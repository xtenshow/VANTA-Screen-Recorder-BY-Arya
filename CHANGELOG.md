# Changelog

## v1.1.0 — 2026-12-18

Long-recording crash fix and a capture-path performance pass.

### Fixed — the crash when saving a long recording

- **Video samples got a fixed `1/fps` duration while their timestamps came from real capture time.** SA-MP drops frames whenever the game is busy, so the video track's clock ran slower than the audio track and slower than the wall clock; the divergence grew with every minute of recording, and finalize ended up with a timeline whose tracks no longer lined up. A sample's duration is now the real gap to the next frame (capped at 2 s), and timestamps are forced monotonic.
- **Audio can no longer run ahead of video.** Audio is dropped while it is more than 250 ms ahead of the newest video sample or behind the newest one, which stops the sink writer accumulating minutes of audio that finalize then has to resolve.
- **Finalization is bounded and never blocks the game thread.** The audio producer gets 6 s, the writer 20 s; if the writer is wedged, the file handle is released, the error is reported in chat, and the game stays playable instead of hanging on `SAVING MP4...`.
- **No C++ exception can escape the Present / Reset hooks or any exported function.** A failed buffer allocation used to throw `std::bad_alloc` straight through the hook, which kills the game; it now counts as a dropped frame.
- **`D3DERR_DEVICELOST` closes the session cleanly** instead of the hook retrying failed D3D9 calls until the game dies.
- **Finalize always runs**, even after a failed `WriteSample`, so a troubled session still leaves a playable MP4 up to its last good sample.

### Changed — frame loss

- Capture surfaces are created in the **backbuffer's own format**. SA-MP presents X8R8G8B8 while the recorder built A8R8G8B8 targets, and D3D9 refuses a filtered `StretchRect` between different formats on many drivers: every frame failed while the game still paid for the call. The snapshot stretch now tries LINEAR, then POINT, then NONE.
- Ring buffer **3 → 5 slots**, and every ready slot is harvested on each Present instead of at most two.
- **One `memcpy` per frame** when the surface pitch matches the row width.
- **Capture size is clamped to the real backbuffer size**: upscaling on the GPU and encoding a bigger image than the game renders only cost frames.
- **NV12 encoder input** when the encoder accepts it, with automatic fallback to RGB32. NV12 halves the bytes copied through the pipeline and removes the per-frame CPU colour-conversion pass that RGB32 needs.
- Hardware MFTs are tried first; a failed setup falls back to software encoders instead of failing the recording.
- Video queue 3 → 4 frames.
- New defaults **480p / 30 fps / 4000 kbps**, with a one-time migration for existing installs (720p remains available in the panel).

### Added

- `Recordings\vanta.log`: session start, one line every 10 s (written / dropped / audio drops / queue depth / writer lag / free virtual memory) and each shutdown step, capped at 2 MB and rotated once per session.
- `Recorder_GetSessionReport(char*, int)` and `Recorder_SetUseNV12(int)` exports; the Lua interface reports how a save ended in chat and shows the new version in the panel.

This is still a source-level change. It has been compiled for Win32 with a cross toolchain but not run inside GTA / SA-MP; see [Known issues](KNOWN_ISSUES.md) for the test matrix that decides whether the long-recording crash is closed.
