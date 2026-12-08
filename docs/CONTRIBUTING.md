# Contributing

Thanks for taking an interest in VANTA.

## Before opening an issue

Include the Windows version, GTA San Andreas / SA-MP setup, ASI Loader and MoonLoader versions, capture settings, selected capture path, and the relevant MoonLoader log or native error text. Remove personal information from logs before sharing them.

## Code changes

- Keep D3D9 device operations on the device-owning game thread.
- Keep the capture queues and frame pools bounded.
- Prefer dropping capture work over blocking the game's Present path.
- Keep TSDC experimental unless it has been tested across a representative set of GPUs and drivers.
- Do not commit generated binaries, recordings, private logs, or build folders.

## Validation

When possible, test a short capture, a longer capture, pause/resume, Save & Stop, audio synchronization, and a device reset. A compile-only check is useful but does not replace an in-game test.
