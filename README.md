<p align="center">
  <img src="glowcraft-wordmark-red.png" alt="GlowCraft" width="520">
</p>

# GlowCraft

**Multi-scale glow for EffectCraft, with real polygon lens-iris bokeh.**

<p>
  <img alt="version 1.0.1" src="https://img.shields.io/badge/version-1.0.1-red">
  <img alt="license: proprietary" src="https://img.shields.io/badge/license-Proprietary-black">
  <img alt="platform: EffectCraft, wasm32" src="https://img.shields.io/badge/platform-EffectCraft%20%C2%B7%20wasm32-blue">
</p>

GlowCraft is a glow plug-in for **EffectCraft**. Its core is a Rust port of a
reference C engine: thresholding, a fitted Gaussian ladder over a Gaussian
pyramid, display-space blending and a procedural Lens Iris kernel bank. It
ships as a single WebAssembly module and runs under the host's wasmi
interpreter without SIMD128.

## Features

- **Shape the light, not just blur it.** Four glow modes, including Lens Iris
  with a real six-blade polygon aperture.
- **Grade while it glows.** Nine blend modes, solid / gradient / 3-tone tint,
  and ACES, Uncharted 2, Reinhard, Clamp or Lottes tone mapping.
- **HDR-safe.** Energy-preserving quadratic-knee threshold and a
  display-space blend, so highlights roll off instead of clipping.
- **Anamorphic control.** Aspect Ratio and Angle stretch the halo around each
  light source.
- **Lens character.** Seeded procedural lens dirt, pixel and glow chromatic
  aberration, channel shuffle, and Bayer or temporal TPDF dither.
- **Fast where it matters.** 2.9x less wasm work on sparse frames and 1.45x on
  dense frames since 1.0.0 (wasmi, 1920x1080).

## Install

**Requires:** EffectCraft with plug-in API v1.

1. Get `GlowCraft.wasm` from this repository.
2. Copy it into the EffectCraft plug-ins folder (table below).
3. Restart EffectCraft.
4. Add **GlowCraft** from the **Stylize** category.

| OS | Plug-ins folder |
|---|---|
| Windows | `%APPDATA%\EffectCraft\Plug-ins` |
| macOS / Linux | EffectCraft's Plug-ins folder (path not verified here) |

## Quick start

1. Apply GlowCraft and keep the defaults (Radius 500, Threshold 50,
   Standard quality).
2. Raise **Radius** for a wider halo; raise **Exposure** or **Glow Intensity**
   to brighten it.
3. Switch **Glow Mode** to `Lens Iris` to see the polygon aperture.

## Usage

GlowCraft exposes one effect with a flat parameter list. The table groups the
parameters by purpose for readability.

| Group | Controls | Example |
|---|---|---|
| Glow | Glow Mode, Radius, Exposure, Glow Intensity, Blend Mode | `Lens Iris` + Radius 800 for bokeh |
| Threshold | Threshold, Threshold Smooth, Threshold By, Saturation Bias | Quadratic knee at 50 / 30 |
| Shape | Aspect Ratio, Enable Angle, Angle | Aspect 3 + Angle 30 for anamorphic streaks |
| Optics | Pixel Aberration, Glow Aberration, channel multipliers, shuffle | Radial aberration, 2 px |
| Colour | Tint Mode, tint blend, 3-tone colours, Tone Map, mix | 3-Tone tint + ACES |
| Lens Dirt | Opacity, inherit, exposure, gamma, scale, contrast, seed | 40 % dirt, seed 7 |
| Quality | Preset or custom downsample, glow levels, blur passes | `Draft` while scrubbing |
| View | Final, Glow Input, Raw Glow | `Raw Glow` to inspect falloff |
| Output | Source Opacity, Unmultiply Alpha, input mask, dither | Unmultiply for alpha footage |

Quality presets: `Draft`, `Low`, `Medium`, `Standard`, `High`, `Extreme`,
`Custom`.

## Performance

Measured in the wasmi host at 1920x1080 (fuel budget 41.5 G):

| Scene | 1.0.0 | 1.0.1 | Improvement |
|---|---|---|---|
| Sparse lights | 13.58 G | 4.66 G | **2.9x less work** (-66 %) |
| Dense frame | 26.58 G | 18.38 G | **1.45x less work** (-31 %) |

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

1.0.1 is a pure optimisation release: rendered output is bit-identical to
1.0.0 across all tested modes and settings.

## Compatibility

- **Host:** EffectCraft, plug-in API v1 (`glowcraft.plugin.v1`).
- **Target:** `wasm32-unknown-unknown`, scalar wasm only. No SIMD128, because
  the host runs plug-ins in wasmi.
- **OS:** the plug-in is a wasm module; the install path documented here is for
  Windows.

### Limitations

- Very large frames depend on the host's memory limit: the glow working buffer
  is capped at about 2.1 Mpx, but the input and output buffers still scale with
  frame size.
- No GPU acceleration: plug-in API v1 exposes no GPU interface.
- Lens Iris is the most expensive mode; lower the Quality preset if it is too
  slow for interactive work.
- Lens dirt, tint, dither and tone mapping are per-pixel finishing stages and
  add cost on top of the glow.

## Roadmap

- **Done:** reference C glow core port, four glow modes, Lens Iris bokeh,
  1.0.1 performance pass.
- **In progress:** nothing public.
- **Planned:** nothing is committed. GPU acceleration is not possible through
  plug-in API v1, which exposes no GPU interface.

## FAQ

**Is GlowCraft open source?**
No. It is proprietary software. This repo distributes the compiled wasm only;
the source is not published.

**Does it work in other hosts?**
No. It implements the EffectCraft plug-in API v1.

**Why is the wasm stripped?**
The release build removes symbols, custom sections and panic/source strings to
deter copying. This is deterrence, not DRM.

**Does the glow match the reference C engine?**
The Exponential halo energy matches the reference to 1.000x on the test frame;
Lens Iris matches within 0.2 % energy.

**Why is there no GPU mode?**
Plug-in API v1 gives a plug-in a CPU memory buffer and a render call. There is
no GPU interface to dispatch compute to.

## Troubleshooting

| Symptom | Fix |
|---|---|
| GlowCraft does not appear in the effect list | Confirm `GlowCraft.wasm` is in `%APPDATA%\EffectCraft\Plug-ins`, restart EffectCraft, and check the host supports plug-in API v1. |
| No visible glow | Lower Threshold, raise Exposure or Glow Intensity, and check the View menu is not set to `Glow Input`. |
| Preview is slow | Pick a lower Quality preset or reduce Radius. |
| Edges look cut off | Raise Radius or lower Threshold Smooth. |
| Output looks washed out | Check Unmultiply Alpha and Source Opacity for footage with alpha. |

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Credits

- **Author:** PluginCraft
- **Host:** EffectCraft

## License

**Proprietary - All rights reserved.** See [LICENSE](LICENSE).

No permission is granted for reverse engineering, decompilation,
redistribution or resale. The plug-in is provided as-is, without warranty.

## Issues

Report bugs and request features at
**[github.com/justanshh/GlowCraft/issues](https://github.com/justanshh/GlowCraft/issues)**.

Before opening one: check the FAQ and Troubleshooting sections above, and search
existing issues.

When reporting a bug, include:

| Field | Example |
|---|---|
| GlowCraft version | `1.0.1` (release version) |
| Host | EffectCraft, plug-in API v1 |
| OS | Windows 11 |
| Steps to reproduce | `Add GlowCraft, set Radius 800, Glow Mode Lens Iris` |
| Expected / actual | `soft halo` / `no glow` |
| Parameters | the values in the panel, or a screenshot |
| Sample frame | if the frame can be shared |

Feature requests: describe the shot or workflow first, then the control you
would expect.
