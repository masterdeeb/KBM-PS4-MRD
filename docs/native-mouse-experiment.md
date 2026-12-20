# Native mouse experiment: engineering notes

## Goal

Explore a game-specific path that applies USB mouse displacement to camera yaw/pitch without first converting it to a DualShock 4 right-stick value. This is an experiment, not a claim that a universal PS4 mouse API exists.

## Confirmed in the current v00.10 source

- `usb_thread()` already decodes boot-protocol and report-protocol HID mouse X/Y fields.
- It accumulates movement in `g_mdx` and `g_mdy`.
- The normal output path consumes those counters and feeds `kbm_stick_frame()`, which models the game's right-stick dead zone and turn-rate curve, then writes `d.rx` / `d.ry` into a virtual DualShock 4 report.
- The existing tester packet contains raw mouse counts for diagnostics, but that is not a game-facing camera API.
- `mouse_to_game` / `game_mouse` releases the physical mouse interface to the OS. It only helps titles that already read a USB mouse; it does not add mouse support to a title that only reads pad input.

## Required architecture

1. Keep the existing virtual-pad path as the default and fallback.
2. Add an opt-in raw-delta transport with explicit packet versioning, sequence numbers, timestamps, and overflow handling. It must not silently replace or break the current tester protocol.
3. Build a title-specific consumer/bridge that receives those deltas and applies them to the title's own camera input path. The consumer must be designed against the exact title/build and its actual runtime input code; sending deltas to the console alone cannot rotate a game's camera.
4. Measure and document firmware/API compatibility for the user's PS4 firmware before enabling any firmware-dependent calls.
5. Keep all changes on this experimental branch until build and console tests pass.

## Acceptance tests

- Existing keyboard bindings and virtual-pad mouse mode remain unchanged.
- Raw X/Y reports preserve sign, magnitude, and high-rate movement without the right-stick 0..255 clamp.
- Packet loss, reconnect, and idle states do not leave the camera moving.
- The title-specific bridge demonstrably applies mouse displacement to camera yaw/pitch; a raw-input diagnostic alone is not considered success.
- A reproducible build and a rollback path are documented.

## Known blockers

A game that imports only pad input cannot consume a new raw-mouse stream unless its own code (or an authorized title-specific runtime component) is changed to read it. There is no evidence yet of a universal external PS4 API that can force arbitrary games to rotate their cameras. No EBOOT/SELF protection bypass is part of this experiment.
