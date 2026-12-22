# World Building & Performance Engineering

How large levels are structured, authored, composed visually for instant player navigation, and profiled to maintain rock-solid frame pacing without hitches or bottlenecks.

---

## 1. World Architecture & Production Tools

### Streaming & Level Organization
- **World Partition / Streaming** & **Open World Streaming**: Divides large maps into spatial grid cells loaded and unloaded asynchronously around the player (paired with **HLOD** proxies for unloaded distant cells) so massive worlds run inside fixed RAM/VRAM budgets without loading screens.
- **Data Layers**: Orthogonal toggles layered onto a world (e.g., Daytime vs Nighttime props, Pre-Destruction vs Post-Destruction state, Quest Phase A vs B) loaded dynamically without duplicating the base level.
- **Level Instances**: Reusable, self-contained sub-levels (a furnished house, guard outpost, dungeon room) placed repeatedly across a world while remaining editable from one source file.

### Terrain, Splines & Procedural Assembly
- **Landscape Sculpting**: Heightmap-based terrain sculpting (erosion, terraces, smooth ridges) combined with **Landscape Layers** and non-destructive edit layers for rivers, paths, and flattening pads under buildings.
- **Spline Tools** & **Road Generation**: Bezier/Catmull-Rom splines that deform terrain, blend road/river materials, stamp shoulder decals, and scatter fences, guardrails, power lines, and streetlamps automatically along curves.
- **Procedural Content Generation (PCG)**: Rule-based node graphs generating forests, village layouts, cliff debris, fencing, and interior clutter from splines, density maps, and exclusion volumes, speeding world production 10x while keeping deterministic seeds and artist overrides.

---

## 2. Visual Composition & Level Craft

Players navigate levels primarily by reading shapes, light, and color; good art direction eliminates the need for intrusive glowing waypoint arrows.

- **Composition**: Frame vistas and entryways intentionally from player eye height using foreground/midground/background layering so every new room or ridge presents a memorable silhouette.
- **Leading Lines**: Use roads, cables, pipes, light beams, railings, architectural ridges, and blood/scuff trails to naturally guide the player's gaze toward objectives and exits.
- **Value Hierarchy**: Control luminance contrast deliberately:
  - Keep navigable floor and background surfaces in restrained mid-values with low visual noise.
  - Reserve highest contrast (brightest light or darkest silhouette) for interactive objects, enemies, doors, and landmarks.
  - Test by viewing the scene in grayscale: if the objective disappears in black-and-white, fix lighting and value separation before tweaking color.
- **Color Scripting**: Plan an overarching color palette progression across the game's zones/acts (e.g., warm safe hubs → desaturated tense corridors → high-contrast crimson boss arena) to drive emotional arcs.
- **Silhouette Readability**: Characters, enemies, weapons, and interactable props must read unmistakably from their outer outline alone at gameplay distance. Avoid noisy micro-clutter breaking up key silhouettes.
- **Scale Reference**: Anchor grand architecture and vistas with familiar human-scale benchmarks (doors ~2.1–2.4 m tall, steps ~18 cm, railings ~1 m, chairs, crates, birds) so colossal environments actually *feel* colossal.
- **Set Dressing**, **Clutter / Props**, & **Environmental Storytelling**:
  - **Set Dressing**: Transforms greybox geometry into believable lived-in spaces while keeping collision boundaries clean and walkable paths unobstructed.
  - **Clutter / Props**: Cluster props in natural groupings (rule of thirds / big-medium-small hierarchy) near walls and corners rather than scattering them uniformly across open floors.
  - **Environmental Storytelling**: Communicate history without exposition dumps (overturned barricade + spent shells + dragged footprints + flickering emergency lamp tell a story instantly).

---

## 3. Performance Engineering & Frame Pacing

Smooth, consistent frame delivery (`16.67 ms` at 60 FPS with zero stutter) beats higher average FPS plagued by spikes.

### Profiling & Budgets
- **Frame Budget**: Allocate explicit millisecond budgets per pass up front (example 60 FPS = `16.67 ms` total: Base/Geometry `3.5 ms`, Shadows `2.0 ms`, Lighting/GI/Reflections `4.0 ms`, Sky/Water/VFX `2.5 ms`, Post/AA/UI `1.5 ms`, Headroom `3.17 ms`). Never optimize blindly before profiling.
- **GPU Profiling**: Capture full frame traces using a graphics frame debugger or your engine's built-in GPU profiler to determine whether a frame is **CPU-bound** (game thread/render thread draw calls), **GPU vertex/geometry-bound**, **GPU pixel/ALU/bandwidth-bound**, or **memory/streaming-bound**.

### Modern Rendering & Pipeline Optimizations
- **Draw Call Batching**: Merge static meshes, use **Instancing**, **Texture Atlases**, and **Trim Sheets** to minimize CPU state switches and draw submissions.
- **Bindless Rendering**: Indexes textures, buffers, and samplers via descriptor tables/heaps directly in shaders instead of rebinding per draw call, unlocking massive GPU-driven batching and cutting CPU driver overhead dramatically.
- **Render Graph**: Declares rendering passes and their input/output resources as a DAG each frame; the engine automatically inserts optimal GPU barriers, aliases transient render-target memory (slashing VRAM usage), culls unused passes, and schedules parallel execution.
- **Async Compute**: Overlaps independent compute workloads (particle sims, Hi-Z builds, GTAO, light culling, volumetric fog) alongside graphics passes (like depth/shadow rasterization) to fill idle GPU shader cores.
- **Variable Rate Shading** (VRS): Shades peripheral screen regions, fast motion-blurred zones, or low-contrast flat areas at coarser pixel blocks (`2×2`, `2×1`) while keeping high-detail focal areas at `1×1`, saving pixel shader cost with minimal visual loss.
- **Overdraw Reduction**:
  - Run a **Z-Prepass** (depth prepass) before heavy opaque shading so hidden pixels fail early-Z and skip expensive PBR/lighting shaders.
  - Trim transparent/alpha-cutout foliage and particle quad bounds tightly around opaque pixels; avoid stacking 10+ full-screen smoke billboards on top of each other.
  - Eliminate tiny sub-pixel triangles via proper **LOD**s or **Virtual Geometry** (tiny triangles cause severe 2×2 pixel-quad helper-lane waste).

### Eliminating Stutter & Hitching
- **Shader Caching** & **PSO Precaching** (Pipeline State Object Precaching): Compiling GPU shaders and PSOs on first draw causes notorious 50–500 ms mid-gameplay traversal/combat freezes. Always collect and precompile shaders/PSOs during install/boot/loading screens (or ship bundled PSO caches + background compilation) and fall back cleanly instead of stalling the main render thread.
- **Memory Streaming**: Pool frequently spawned objects (bullets, particles, debris, decals) to eliminate garbage-collection/allocation spikes, budget texture/mesh **Memory Streaming** pools per target VRAM tier, and stream audio/level chunks asynchronously off the main thread.
