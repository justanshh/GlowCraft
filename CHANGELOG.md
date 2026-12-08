# Changelog

All notable changes to GlowCraft are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.0.1 - 2026-12-08

Performance release. No visual change: rendered output is bit-identical to
1.0.0 across all tested modes and settings.

### Changed

- Composite: specialised loop for the everyday settings, with the blend mode
  resolved at compile time, and a direct buffer walk when the working
  resolution equals the output resolution.
- Pyramid: row extents are propagated through downsampling so empty rows and
  columns are skipped; vertical downsample accumulates per source row;
  horizontal downsample and upsampling have branch-free interior paths.
- Lens Iris: interior convolution fast path without clamp checks.
- The Glow Input view no longer builds the glow pyramid it discards.

### Performance

Measured in the wasmi host at 1920x1080 (fuel budget 41.5 G):

| Scene | 1.0.0 | 1.0.1 | Improvement |
|---|---|---|---|
| Sparse lights | 13.58 G | 4.66 G | 2.9x less work (-66 %) |
| Dense frame | 26.58 G | 18.38 G | 1.45x less work (-31 %) |

## 1.0.0 - 2026-11-13

### Added

- Initial GlowCraft release for EffectCraft plug-in API v1.
- Four glow modes: Exponential, Gaussian, Inverse Square and Lens Iris.
- Lens Iris polygon bokeh from the reference kernel bank.
- Nine blend modes, tint, tone mapping, lens dirt, dither and quality presets.
- Hardened wasm release and documentation.
