# Architecture

VANTA is split into two cooperating pieces: a native Win32 ASI plugin and a MoonLoader Lua interface.

## Native capture and encoding core

The native plugin hooks Direct3D 9 device operations and uses the game's Present cycle as its capture cadence. It supports two capture paths.

### Standard ring-buffer path

The compatibility path keeps a small three-slot ring of capture surfaces. A frame is read back and associated with a GPU event query; the system-memory surface is locked only on a later Present after the query reports completion. When the ring is full or a frame is not ready, the implementation can drop a frame rather than hold the game thread waiting for capacity.

This is the recommended default path.

### Experimental TSDC path

TSDC (the striped capture path) is optional and disabled by default. It divides frame readback into stripes and schedules bounded work over multiple Present calls. The current implementation defines a maximum of three frame jobs, up to eight stripes per job, and a bounded copy-task queue.

The Direct3D 9 device is owned by the game thread. The TSDC worker handles CPU-side copy work and frame submission; it does not call into D3D9. Queue pressure is bounded, and overload can result in dropped frames rather than unbounded memory growth or a blocking Present path.

### Encoding and audio

A dedicated writer thread consumes timestamped video and audio packets and writes an MP4 using Windows Media Foundation. The video stream is H.264. When system audio is enabled, audio is captured through WASAPI loopback and encoded as AAC.

The frame pool and queues are bounded. The writer thread is assigned below-normal priority so it is less likely to compete aggressively with the game.

## Stop and device reset

The TSDC shutdown path drains snapshots that were already accepted before stopping the worker. GPU queries are polled with a finite timeout; any unfinished work after the timeout can be dropped so shutdown can continue and the MP4 writer can finalize. D3D9 resources are released on the device-owning thread.

This is a bounded shutdown path: it aims to avoid an indefinite wait, but a timeout can mean the final video is missing an unfinished frame.

## Lua interface

The MoonLoader script uses LuaJIT FFI to call the exported native functions. It provides the /record menu, recording settings, status information, pause/resume, and save/stop controls. The current uploaded UI revision is 1.1.

The Lua settings are stored through inicfg. The script expects the native plugin beside gta_sa.exe and is installed separately in the MoonLoader directory.

## Threading principles

- D3D9 device interaction stays on the game/device-owning thread.
- CPU readback copying and media writing are handled away from Present.
- Queues and frame pools are bounded.
- When capture capacity is exhausted, dropping a frame is preferred to stalling the game indefinitely.
- TSDC remains opt-in because GPU/driver behavior can differ between systems.
