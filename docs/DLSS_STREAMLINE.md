# DLSS and NVIDIA Streamline Plan

This project intends to use NVIDIA Streamline as the integration path for DLSS Super Resolution and Ray Reconstruction in the Vulkan path-traced renderer.

## Goals

- Render internally below output resolution when appropriate.
- Upscale cleanly to 1440p and 4K.
- Use Ray Reconstruction for the path-traced lighting path when available.
- Keep native rendering and a non-DLSS denoising path available.
- Keep the repository buildable without Streamline if the SDK is not installed.

## Planned Features

- DLSS Super Resolution modes:
  - Quality
  - Balanced
  - Performance
  - Ultra Performance, if useful at 4K
  - DLAA, if exposed and appropriate
- Ray Reconstruction for RT mode.
- Runtime quality selection in graphics settings.
- Debug overlay showing input resolution, output resolution, selected DLSS mode, jitter, and frame timing.

## Integration Boundary

Streamline should live behind an optional module, likely under `src/upscaling/`, with compile-time controls such as:

- `DOOM_ENABLE_STREAMLINE`
- `DOOM_ENABLE_DLSS`
- `DOOM_ENABLE_RAY_RECONSTRUCTION`

When disabled, the project should compile and run using native rendering plus the fallback temporal/SVGF denoising path.

## Required Frame Inputs

DLSS and Ray Reconstruction typically require stable frame data. The renderer should provide:

- color input
- depth
- motion vectors
- exposure or pre-exposure data, if used
- jitter offsets
- render resolution and display resolution
- reset/invalid history flags
- camera matrices for current and previous frames
- object motion where practical

## Motion Vectors

The renderer should generate:

- camera motion vectors from previous/current view-projection matrices
- dynamic sprite/projectile vectors from previous/current positions
- moving sector vectors for doors, lifts, and platforms where practical

HUD and menus should be composited after DLSS so text and UI do not get blurred by reconstruction.

## Ray Reconstruction Notes

Ray Reconstruction should be treated as part of the path-traced renderer path, not the software renderer. The project should expose clear fallbacks:

1. Ray Reconstruction if available and enabled.
2. Project fallback denoiser, such as temporal accumulation + SVGF.
3. Native noisy/debug path for development.

## SDK and Redistribution Notes

Do not assume NVIDIA Streamline SDK binaries can be committed directly. Before pushing public binaries or SDK files, verify the current Streamline license and redistribution terms.

Recommended GitHub approach:

- Keep Streamline SDK out of the repository unless redistribution is explicitly allowed.
- Document where users should install the SDK locally.
- Add CMake cache variables for SDK include/library paths.
- Make Streamline optional so contributors without the SDK can still build the project.

## Validation Checklist

- Native RT render path works with Streamline disabled.
- DLSS modes report correct render and display resolutions.
- Camera cuts and map loads reset temporal history.
- HUD/menu composition happens after upscaling.
- Motion vectors are stable during player movement, doors, lifts, and projectile motion.
- Flashlight movement does not smear badly during reconstruction.

