# Renderer Architecture Notes

This document outlines the intended from-scratch renderer architecture for the RT DOOM project.

## Rendering Modes

The project should support two renderer families:

1. **Software compatibility renderer**
   - Presents the original 320×200 framebuffer through SDL2.
   - Supports aspect-correct scaling to modern resolutions.
   - Acts as a fallback and reference for gameplay correctness.

2. **Vulkan path-traced renderer**
   - Uses DOOM world data to build ray-traceable scene geometry.
   - Supports true camera pitch, dynamic lights, emissive materials, ray-traced shadows, GI, and DLSS/Ray Reconstruction.

## Renderer Boundary

Gameplay code should not directly own Vulkan resources. The renderer should consume extracted frame/map data through a narrow interface:

- static map geometry
- moving sector geometry
- texture/material tables
- sprite instances
- dynamic light instances
- camera state
- weapon/HUD composition data

This keeps the original gameplay code understandable and prevents Vulkan details from spreading into core simulation files.

## Geometry Conversion

### Walls

- Convert linedefs/sidedefs into quads.
- Split upper, middle, and lower wall sections where needed.
- Treat masked midtextures as alpha-tested geometry.

### Floors and Ceilings

- Prefer robust triangulation from sector/subsector data.
- If sector polygon reconstruction is difficult, start with conservative subsector-based meshes.
- Moving floors/ceilings should be isolated so BLAS refits or rebuilds are localized.

### Sprites

- Start with camera-facing billboard quads.
- Use alpha-tested closest-hit logic.
- Add dynamic TLAS instances for monsters, pickups, projectiles, particles, and decorations.
- Later improvements can include orientation-aware quads or simple replacement meshes for showcase objects.

## Acceleration Structures

- Static level geometry: static BLAS built when loading a map.
- Moving sectors: dynamic BLAS refit/rebuild as needed.
- Sprites/projectiles/lights: dynamic TLAS updates per render frame.
- Keep debug counters for BLAS/TLAS build cost and instance counts.

## Material System

Initial material classes:

- diffuse wall/floor/ceiling
- alpha-tested sprite or masked texture
- emissive surface
- sky
- liquid/lava/slime
- optional RTX showcase overrides such as metalness/roughness

Material overrides should live outside WAD files so the project can tune visuals without redistributing modified commercial assets.

## Lighting

Lighting sources should include:

- sector brightness as an ambient or low-frequency hint
- emissive wall/floor textures
- torches, candles, fireballs, plasma, rockets, explosions, barrels, pickups
- muzzle flashes
- player flashlight

The flashlight should be implemented as a cone/spot light that can cast ray-traced shadows and contribute to indirect lighting in RT mode.

## Path Tracing Pipeline

Suggested incremental pipeline:

1. Primary rays and basic material lookup.
2. Direct lighting and ray-traced shadows.
3. Dynamic light sampling.
4. Emissive texture sampling.
5. One-bounce GI.
6. Temporal accumulation.
7. SVGF-style fallback denoising.
8. DLSS Ray Reconstruction path when Streamline is enabled.

## Debug Views

Useful debug modes:

- albedo
- normals
- depth
- motion vectors
- roughness/material ID
- direct lighting
- indirect lighting
- emissive contribution
- accumulation count
- TLAS instance visualization
- flashlight cone visualization

## HUD and UI Composition

HUD and menus should be composited after path tracing and upscaling. This avoids blurring text and classic UI elements through DLSS or denoising.

