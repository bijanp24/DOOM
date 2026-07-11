# RT DOOM From Scratch

An experimental DOOM source-port project exploring a from-scratch modern renderer on top of the original `linuxdoom-1.10` codebase: SDL2 platform modernization, true freelook, Vulkan hardware path tracing, NVIDIA DLSS Super Resolution, Ray Reconstruction, a dynamic flashlight, high-resolution output, and optional third-person camera support.

> Status: planning / early architecture. The original source is present; modern build, SDL2, Vulkan, and DLSS work are planned in phases.

## Project Goals

- Keep classic DOOM gameplay recognizable while modernizing presentation and controls.
- Make the game playable with mouse + keyboard and keyboard-only profiles.
- Support clean 1080p, 1440p, ultrawide, and 4K presentation.
- Build a Vulkan path tracer from scratch using DOOM map, WAD, sprite, and lighting data.
- Showcase RTX features: ray-traced shadows, reflections, GI, emissive materials, dynamic lights, flashlight, DLSS Super Resolution, and Ray Reconstruction.
- Keep the renderer optional enough that the classic software path can remain a fallback.

## Planned Highlights

- SDL2 window/input/audio platform layer.
- Configurable freelook and vertical camera pitch.
- Tunable autoaim modes: classic, assist, off.
- Vulkan ray tracing pipeline with BLAS/TLAS scene extraction.
- Path-traced walls, floors, ceilings, sprites, masked textures, dynamic lights, and emissive materials.
- Player flashlight with configurable cone angle, range, intensity, color temperature, and toggle/hold behavior.
- NVIDIA Streamline integration for DLSS Super Resolution and Ray Reconstruction.
- Temporal accumulation and fallback denoising for non-DLSS mode.
- Optional third-person chase camera with collision pullback.
- 4K-scaled HUD/menu composition after upscaling.

## Documentation

- [`plan-rtDoomFromScratch.prompt.md`](plan-rtDoomFromScratch.prompt.md) — expanded project plan for further refinement.
- [`docs/ROADMAP.md`](./docs/ROADMAP.md) — GitHub-facing roadmap.
- [`docs/RENDERER.md`](./docs/RENDERER.md) — renderer architecture notes.
- [`docs/CONTROLS.md`](./docs/CONTROLS.md) — planned controls and accessibility/input notes.
- [`docs/DLSS_STREAMLINE.md`](./docs/DLSS_STREAMLINE.md) — planned NVIDIA Streamline/DLSS integration notes.

## Expected Dependencies

The exact build setup will be added during Phase 1. Planned dependencies include:

- CMake
- Visual Studio Build Tools or clang-cl on Windows
- SDL2
- Vulkan SDK
- RTX-capable GPU for path tracing
- NVIDIA Streamline SDK for DLSS / Ray Reconstruction support

## WAD / Asset Notice

This repository should not include commercial DOOM IWAD files. Users must provide their own legally owned WAD data or use compatible free data such as Freedoom where appropriate.

## License Notes

The original DOOM source release is included in this repository and should remain governed by its existing license terms. New project code should use a clearly stated compatible license before public release. NVIDIA Streamline and any SDK binaries should be handled according to their own redistribution terms.

## Roadmap Summary

1. Modern CMake + SDL2 foundation.
2. Modern controls, freelook, and autoaim modes.
3. Vulkan path tracing renderer from DOOM world data.
4. DLSS Super Resolution, Ray Reconstruction, flashlight, third-person, and polish.

See [`docs/ROADMAP.md`](./docs/ROADMAP.md) for the detailed phased plan.


