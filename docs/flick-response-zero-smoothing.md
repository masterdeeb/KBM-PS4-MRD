# Flick response and zero-smoothing update (v00.11)

## What changed

- `smoothing_ms` now accepts **0–100 ms** in the shared settings parser and the Mouse screen.
- At `smoothing_ms=0`, the converter adds no smoothing delay. The stick still updates once per configured game frame, so the practical minimum is one frame (about 16.7 ms at 60 FPS or 33.3 ms at 30 FPS).
- The default `carry_ms` is now **500 ms**. Fast-flick movement that exceeds the game's per-frame turn capacity can be retained as angular debt and paid off over subsequent frames, rather than being discarded immediately.
- The Stick Lab exposes both smoothing and flick catch-up so the behavior can be compared before testing on console.

## Important limit

This remains a right-stick converter. The virtual stick is limited to its physical range, and the game controls the camera's maximum turn rate. A larger catch-up queue preserves more of a flick's requested angle; it does **not** make the game turn faster than its measured top rate. Finishing a large flick can therefore take longer.

## Configuration

```ini
smoothing_ms=0
carry_ms=500
```

Set `carry_ms` higher to preserve more of a very large flick, or lower it to reduce the time spent catching up after the mouse stops. A large value can make the camera continue turning after the flick.
