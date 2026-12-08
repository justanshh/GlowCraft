<p align="center">
  <img src="glowcraft-wordmark-red.png" alt="GlowCraft" width="520">
</p>

# GlowCraft 1.0.1

**by PluginCraft** · for EffectCraft

GlowCraft is a multi-scale glow plug-in for EffectCraft with four glow modes
(Exponential, Gaussian, Inverse Square, Lens Iris), real polygon lens-iris
bokeh, HDR-safe threshold and blending, colour finishing, procedural lens dirt
and precision quality controls.

## Install

1. Copy `GlowCraft.wasm` into `%APPDATA%\EffectCraft\Plug-ins`.
2. Restart EffectCraft.
3. Add **GlowCraft** from the Stylize category.

## Performance

1.0.1 is a pure optimisation release: same look, much less work. Output is
bit-identical to 1.0.0 across all tested modes and settings.

Measured in the wasmi host at 1920×1080 (fuel budget 41.5 G):

| Scene | 1.0.0 | 1.0.1 | Improvement |
|---|---|---|---|
| Sparse lights | 13.58 G | 4.66 G | **2.9× less work** (−66 %) |
| Dense frame | 26.58 G | 18.38 G | **1.45× less work** (−31 %) |

Per-case timings (V8, minimum of runs):

| Case | Before | After |
|---|---|---|
| Default | 649 ms | 392 ms |
| Gaussian | 588 ms | 355 ms |
| Inverse Square | 569 ms | 354 ms |
| Lens Iris | 791 ms | 570 ms |
| Glow Input view | 255 ms | 90 ms |
| Raw Glow view | 497 ms | 423 ms |
| Aspect 3 + Angle 30 | 1517 ms | 1465 ms |

## Contents

- `GlowCraft.wasm` — prebuilt plug-in binary (1.0.1)
- `glowcraft-wordmark-red.png` — GlowCraft logo

## Copyright

Copyright (c) 2026 PluginCraft. All rights reserved.

This software is proprietary. Unauthorized reverse engineering, decompilation,
redistribution or resale is prohibited. See [LICENSE](LICENSE).

## Issues

Report bugs and request features at
**[github.com/justanshh/GlowCraft/issues](https://github.com/justanshh/GlowCraft/issues)**.

Please include the GlowCraft version, your host and OS, steps to reproduce,
and the parameter values you used (a screenshot helps).
