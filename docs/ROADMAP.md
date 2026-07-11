# Plan: From-Scratch RT DOOM — 4-Month Roadmap

Build a GitHub-ready DOOM source port experiment that keeps the original gameplay core recognizable while adding a modern Windows platform layer, true freelook, Vulkan hardware path tracing, NVIDIA DLSS Super Resolution, Ray Reconstruction, a dynamic flashlight, and optional third-person camera support.

The project should be implemented from scratch on top of the included `linuxdoom-1.10` source rather than wrapping an existing RTX port. The practical goal is not to turn the original renderer into a perfect physically based renderer immediately; it is to build a clean, incremental architecture where the game remains playable at every milestone while the new real-time path-traced renderer matures.

## Project Goals

- **Playable first**: every phase should leave the repository in a buildable, runnable state.
- **Modern controls**: support mouse + keyboard, keyboard-only, configurable sensitivity, invert-Y, and optional freelook.
- **Correct high-resolution output**: support 1080p, 1440p, ultrawide, and 4K with aspect-correct scaling for software mode and native render targets for RT mode.
- **From-scratch renderer**: build a new Vulkan renderer that consumes DOOM map, texture, sprite, and light data directly from the original engine structures.
- **Path tracing focus**: support ray-traced visibility, shadows, reflections, global illumination, emissive materials, dynamic lights, muzzle flashes, projectiles, and a player flashlight.
- **NVIDIA feature showcase**: integrate DLSS Super Resolution and Ray Reconstruction through NVIDIA Streamline, targeting RTX 50-series hardware while keeping a non-DLSS fallback path.
- **Preserve DOOM feel**: keep movement, weapons, monsters, timing, and WAD compatibility as close to the original as possible unless deliberately modernized.

## Proposed Repository Shape

```text
DOOM_repo/
  CMakeLists.txt
  README.md
  docs/
	ROADMAP.md
	RENDERER.md
	CONTROLS.md
	DLSS_STREAMLINE.md
  external/
	SDL2/
	streamline/              # Not committed if license forbids vendoring; document install path instead.
  linuxdoom-1.10/             # Original gameplay and WAD-loading code, gradually modernized.
  src/
	platform/                 # SDL2 window/input/audio abstractions.
	renderer_software/        # Compatibility software blit/scaling path.
	renderer_rt/              # Vulkan path tracer.
	renderer_rt/shaders/      # Raygen, miss, closest-hit, denoiser, composition shaders.
	upscaling/                # Streamline/DLSS integration and fallback upscalers.
	config/                   # Settings, keybinds, profiles.
```

## Phase 1 — Foundation (Weeks 1–3)

1. **Modern build system**
   - Create a CMake project targeting Windows with MSVC and clang-cl.
   - Keep the original source visible and traceable; avoid giant rewrites until platform seams are established.
   - Add build options for `DOOM_ENABLE_SDL2`, `DOOM_ENABLE_VULKAN`, `DOOM_ENABLE_STREAMLINE`, and `DOOM_ENABLE_RT`.
   - Document required SDKs: CMake, Visual Studio Build Tools, Vulkan SDK, SDL2, and later NVIDIA Streamline.

2. **SDL2 platform layer**
   - Replace the old X11/video path in `linuxdoom-1.10/i_video.c` with SDL2 window creation and framebuffer presentation.
   - Implement aspect-correct scaling for the original 320×200 software framebuffer.
   - Support borderless fullscreen, exclusive fullscreen if practical, resizable windows, and integer scaling modes.
   - Implement relative mouse mode for playable mouselook and normal cursor mode for menus.

3. **Input model**
   - Preserve classic keyboard-only movement.
   - Add WASD + mouse defaults.
   - Add dedicated look up/down, center view, flashlight toggle, third-person toggle, renderer toggle, and DLSS quality hotkeys.
   - Ensure keyboard-only freelook is playable with configurable look speed.

4. **Audio modernization**
   - Replace or isolate the original `sndserv/` path behind a cleaner interface.
   - Use SDL2 audio or SDL2_mixer as the initial backend.
   - Keep sound non-blocking and avoid letting audio work delay render frames.

5. **Milestone**
   - Vanilla DOOM is playable on Windows at 1440p/4K through SDL2.
   - Software renderer remains visually faithful.
   - Mouse + keyboard and keyboard-only profiles both work.

## Phase 2 — Gameplay Modernization (Weeks 3–5)

1. **Freelook / pitch support**
   - Add a pitch field to `ticcmd_t` in `linuxdoom-1.10/d_ticcmd.h`.
   - Add persistent look state to `player_t` in `linuxdoom-1.10/d_player.h`.
   - Wire mouse Y and keyboard look controls through `G_BuildTiccmd` in `linuxdoom-1.10/g_game.c`.
   - Clamp pitch to a configurable range, e.g. `-85°` to `+85°`.
   - Add center-view behavior for classic play.

2. **Software-mode interim pitch**
   - Implement a simple y-shearing or projection offset in the software renderer so freelook can be tested before the RT renderer is ready.
   - Clearly mark this as an interim compatibility view, not the final renderer.

3. **Autoaim tuning**
   - Update aiming code around `P_AimLineAttack` in `linuxdoom-1.10/p_map.c`.
   - Add modes:
	 - `classic`: original DOOM-style horizontal autoaim behavior.
	 - `assist`: reduced vertical assistance around the current pitch.
	 - `off`: shots follow the camera pitch directly.
   - Update player bullet and missile paths in `linuxdoom-1.10/p_pspr.c` and `linuxdoom-1.10/p_mobj.c`.
   - Keep monster aiming behavior separate so enemy attacks do not accidentally inherit player freelook logic.

4. **Configuration and menus**
   - Add settings for sensitivity, invert-Y, freelook, pitch limit, autoaim mode, flashlight behavior, renderer mode, and resolution.
   - Persist settings through the existing config path in `linuxdoom-1.10/m_misc.c` or a new structured config layer.

5. **Milestone**
   - DOOM is playable with modern vertical camera control.
   - Autoaim can be tuned or disabled.
   - Keyboard-only play remains viable.

## Phase 3 — Vulkan Path Tracer (Weeks 5–12, Core Effort)

1. **Vulkan bootstrap**
   - Initialize Vulkan instance/device/swapchain.
   - Require and validate:
	 - `VK_KHR_acceleration_structure`
	 - `VK_KHR_ray_tracing_pipeline`
	 - `VK_KHR_deferred_host_operations`
	 - `VK_KHR_buffer_device_address`
	 - descriptor indexing support
   - Add clear error messages when required RTX/Vulkan features are missing.
   - Keep software rendering as a fallback path.

2. **Renderer abstraction**
   - Introduce a renderer interface with at least:
	 - initialize/shutdown
	 - begin frame/end frame
	 - upload map
	 - upload textures
	 - submit dynamic objects
	 - render world
	 - render HUD/composite
   - Avoid leaking Vulkan objects into gameplay code.
   - Allow runtime renderer switching where practical, or require a restart if simpler at first.

3. **Geometry extraction**
   - Convert DOOM map geometry into ray-traceable triangles:
	 - walls as quads
	 - two-sided midtextures as alpha-tested quads
	 - floors and ceilings as triangulated sector polygons
	 - doors, lifts, crushing ceilings, and moving floors as dynamic or refit geometry
   - Build static BLAS for level geometry.
   - Build/refit dynamic BLAS/TLAS entries for sprites, projectiles, doors, lifts, and moving sectors.

4. **Materials and texture system**
   - Decode WAD textures, patches, flats, sprites, and palettes through existing WAD/loading code.
   - Build GPU texture arrays or bindless descriptors.
   - Start with material classes:
	 - diffuse wall/floor/ceiling
	 - emissive surface
	 - masked/alpha-tested sprite
	 - sky
	 - liquid/lava/slime
	 - optional metal/roughness overrides for showcase materials
   - Provide a simple material override table outside the WAD so the GitHub project can tune RTX visuals without modifying original assets.

5. **Lighting model**
   - Interpret sector light levels as ambient or low-frequency area lighting hints.
   - Add emissive texture rules for tech panels, lava, nukage, torches, candles, fireballs, muzzle flashes, and explosions.
   - Use dynamic point/spot lights for projectiles, plasma, rockets, barrels, pickups, and muzzle flashes.
   - Keep lighting data deterministic enough that visual debugging is reproducible.

6. **Path tracing shaders**
   - Implement a first pass with direct lighting + hard/soft ray-traced shadows.
   - Add 1–2 bounce global illumination once direct lighting is stable.
   - Add next-event estimation for emissive geometry and important dynamic lights.
   - Add temporal accumulation with camera/object motion rejection.
   - Add alpha-tested hit shaders for sprites and masked walls.

7. **Denoising**
   - Implement a simple temporal accumulator first.
   - Add an SVGF-style fallback denoiser for non-DLSS mode.
   - Feed Ray Reconstruction when Streamline is enabled.
   - Expose debug views: albedo, normals, depth, motion vectors, direct lighting, indirect lighting, accumulation count.

8. **Milestone**
   - A full level renders through the Vulkan path tracer.
   - Player movement, monsters, weapons, pickups, doors, and elevators remain functional.
   - True camera pitch works in RT mode without software y-shearing.

## Phase 4 — DLSS, Ray Reconstruction, Flashlight, Third Person, Polish (Weeks 12–16)

1. **NVIDIA Streamline integration**
   - Integrate Streamline behind a compile-time option so the project can build without the SDK.
   - Add DLSS Super Resolution modes:
	 - Quality
	 - Balanced
	 - Performance
	 - Ultra Performance, if exposed and useful at 4K
	 - DLAA, if available
   - Add Ray Reconstruction support for the RT renderer path.
   - Provide fallback native rendering and fallback temporal/SVGF denoising when Streamline is unavailable.

2. **Motion vectors and frame data**
   - Generate camera motion vectors from current and previous view/projection matrices.
   - Generate object motion vectors for sprites, projectiles, doors, lifts, and moving platforms where practical.
   - Track jitter offsets for DLSS and temporal accumulation.
   - Ensure HUD/menu composition is done after upscaling.

3. **Flashlight**
   - Add a player-controlled flashlight bound to a key, defaulting to `F`.
   - Model it as a camera-relative or weapon-relative cone light in first person.
   - In third person, optionally attach it to the player/weapon instead of the camera.
   - Add settings:
	 - enabled/disabled
	 - toggle vs hold
	 - intensity
	 - cone angle
	 - range
	 - color temperature
	 - battery simulation off by default, optional later
   - Make the flashlight participate in ray-traced shadows and indirect lighting.
   - Add a cheaper fallback in software mode, such as brightness boost or no-op with UI indicator.

4. **Third-person camera**
   - Add a chase camera toggle.
   - Offset camera behind and slightly above `player->mo`.
   - Use world collision/pullback so the camera does not clip through walls.
   - Add shoulder side and distance settings.
   - Render the player sprite or a placeholder mesh in third-person mode.
   - Keep first-person weapon rendering separate from third-person player rendering.

5. **High-refresh presentation**
   - Keep the original 35 Hz simulation tick unless deliberately modernized later.
   - Interpolate camera and object transforms for uncapped rendering at 120/144/240 Hz.
   - Ensure interpolation data is available to motion vectors and DLSS.

6. **HUD, menus, and 4K presentation**
   - Scale HUD and menus cleanly at 1440p/4K.
   - Provide pixel-perfect classic HUD and high-resolution HUD modes.
   - Composite UI after path tracing/upscaling.

7. **Milestone**
   - The project demonstrates RTX-focused DOOM gameplay with path tracing, DLSS Super Resolution, Ray Reconstruction, dynamic flashlight, modern controls, and optional third-person camera.

## GitHub Readiness Checklist

- Add `README.md` with:
  - project summary
  - screenshots/GIF placeholders
  - current status
  - build instructions
  - required SDKs
  - supported GPUs/features
  - WAD ownership notice
  - license notes
- Add `docs/ROADMAP.md` with the phase roadmap.
- Add `docs/RENDERER.md` explaining geometry conversion, material rules, lights, TLAS/BLAS layout, shader stages, and debug views.
- Add `docs/DLSS_STREAMLINE.md` explaining how to install Streamline locally without committing restricted binaries if required by NVIDIA's license.
- Add issue labels:
  - `platform`
  - `renderer-rt`
  - `dlss`
  - `ray-reconstruction`
  - `controls`
  - `flashlight`
  - `third-person`
  - `good first issue`
- Add a visible project status badge only after CI exists.
- Avoid committing commercial IWAD files. Document that users must provide their own legally owned DOOM WAD or compatible free data.

## Technical Risks and Pruning Strategy

1. **Path tracing scope**
   - Full physical correctness is less important than stability and a compelling RTX showcase.
   - Start with direct lighting and shadows, then add bounces and denoising.

2. **Sector triangulation**
   - DOOM sectors are not always trivial polygons after considering subsectors and BSP data.
   - If direct sector polygon triangulation becomes complex, initially triangulate from subsector/seg data or build conservative floor/ceiling meshes per subsector.

3. **Dynamic geometry**
   - Doors/lifts/floors can be handled by rebuilding or refitting affected BLAS entries.
   - If per-frame BLAS updates become expensive, group moving sector geometry separately.

4. **Sprites in path tracing**
   - Billboard sprites require alpha-tested intersections and careful sorting/rejection.
   - Initial implementation can use camera-facing quads in TLAS, then improve orientation and animation handling.

5. **DLSS / Ray Reconstruction dependency**
   - Streamline integration may impose redistribution constraints.
   - Keep all Streamline code optional and documented.
   - Maintain native + SVGF fallback so the repository remains useful without DLSS.

6. **Demo/net compatibility**
   - Adding pitch to `ticcmd_t` breaks classic demo/net assumptions.
   - If compatibility matters later, add a classic mode that serializes original command structures.

7. **Schedule cuts if behind**
   - Cut third-person first.
   - Cut SVGF fallback second if DLSS/RR is the intended showcase.
   - Cut advanced material overrides third.
   - Keep SDL2 foundation, freelook, flashlight, and basic RT renderer as the core deliverables.

## Suggested Implementation Language

- Keep original gameplay code in C where possible.
- Write new platform/renderer/upscaling systems in C++17 or C++20.
- Use narrow C-compatible boundaries between gameplay and renderer systems.
- Prefer explicit data extraction from DOOM structures into renderer-owned frame data rather than direct renderer access to gameplay internals.

## First Implementation Targets

1. Add CMake and SDL2-based software presentation.
2. Add modern input abstraction and keybind config.
3. Add pitch/freelook and autoaim modes.
4. Add Vulkan feature detection and a blank swapchain renderer.
5. Add map geometry extraction debug view.
6. Add first RT pass: walls/floors/ceilings with direct lighting.
7. Add sprites and dynamic lights.
8. Add flashlight.
9. Add temporal accumulation/denoising.
10. Add DLSS Super Resolution and Ray Reconstruction.

