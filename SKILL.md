---
name: game-dev-craft
license: MIT
description: >-
  Engine-agnostic game engineering, real-time rendering, lighting, audio, animation,
  VFX, game feel, world-building, and performance guide for AI agents building games.
  Use when designing, implementing, tuning, debugging, or reviewing game mechanics,
  cameras, shaders, materials, lighting, shadows, reflections, water, foliage,
  post-processing, character animation, physics, spatial audio, level design, or
  frame budgets in any game engine, framework, graphics API, or custom runtime.
---

# Game Dev Craft

Build games that look cohesive, feel responsive, sound grounded, and hit their frame budget. This skill translates high-level artistic or gameplay goals ("make lighting moody", "combat feels floaty", "water looks flat", "FPS drops in the forest") into concrete real-time game engineering techniques across 17 disciplines.

## Core Workflow

Follow this four-step loop whenever building or upgrading a game system:

1. **Lock Engine & Frame Budget First**
   - Identify the target platform and engine (2D/Web/Mobile, Indie 3D Desktop, or High-End/AAA) before picking techniques.
   - Establish the target frame time budget (e.g., `16.67 ms` for 60 FPS, `33.33 ms` for 30 FPS, `8.33 ms` for 120 FPS). Never stack high-end features (RTGI + volumetric clouds + full-res translucent VFX) without budgeting them.
2. **Load Only the Relevant Domain Reference**
   - Use the routing table below to open only the reference file(s) needed for the current task. Do not load all references at once.
3. **Wire Cross-System Couplings**
   - Games feel flat when subsystems operate in isolation. Pair visuals, audio, camera, and controls intentionally (see [Cross-System Recipes](#cross-system-recipes)).
4. **Verify Against Visual, Feel & Budget Failure Modes**
   - Before declaring a system done, check its specific failure modes (shadow acne, light leaking, specular aliasing, input latency, shader stutter, overdraw, audio clipping) listed in each reference.

---

## Domain Routing Table

Read the matching reference file before implementing or troubleshooting a subsystem:

| Task, Goal, or Symptom | Domains Covered | Reference |
| :--- | :--- | :--- |
| Scene looks flat; setting up GI, sun/sky, interior mood, physical light units, shadow acne, peter panning, AO | Lighting, Shadows & Occlusion | [lighting-and-shadows.md](./references/lighting-and-shadows.md) |
| Glass, metal, puddles, mirrors, glossy floors, RT reflections/shadows/GI, BVH setup, noisy ray tracing | Reflections, Ray Tracing & Path Tracing | [reflections-and-raytracing.md](./references/reflections-and-raytracing.md) |
| PBR setup, shaders, tiling seams, decals, weathering, SSS/foliage/iridescence, LODs, meshlets, culling, streaming | Materials & Surfaces, Geometry & Detail | [materials-and-geometry.md](./references/materials-and-geometry.md) |
| Sky/fog/clouds/god rays, weather, wind, oceans/rivers/caustics, grass instancing, trees, terrain & biome blending | Atmosphere & Sky, Water, Foliage & Nature | [environments-and-nature.md](./references/environments-and-nature.md) |
| Blown-out highlights, washed-out color, ACES/AgX tone mapping, exposure, bloom/DoF/bokeh, camera optics, TAA/DLSS/FSR/jitter | Post-Processing & Camera, Anti-Aliasing & Upscaling | [camera-postfx-and-upscaling.md](./references/camera-postfx-and-upscaling.md) |
| Character rigs, IK/foot placement, motion matching, root motion, cloth/hair/face, particles, destruction, rigid/vehicle physics | Animation & Characters, VFX & Physics | [animation-vfx-and-physics.md](./references/animation-vfx-and-physics.md) |
| Controls feel floaty or stiff; combat impact, coyote time, buffering, juice, spatial audio, HRTF, reverb, adaptive music | Game Feel, Audio | [game-feel-and-audio.md](./references/game-feel-and-audio.md) |
| Open worlds, streaming, PCG, splines/roads, level composition, environmental storytelling, profiling, batching, PSO stutter | World Building, Performance | [world-building-and-performance.md](./references/world-building-and-performance.md) |

---

## Platform & Fidelity Tier Guide

Match techniques to the project's actual hardware tier instead of defaulting to either bare-bones primitives or unrunnable AAA stacks:

| Subsystem | Tier 1: Web / Mobile / Lightweight 2D-3D | Tier 2: Desktop / Indie 3D | Tier 3: High-End / AAA 3D |
| :--- | :--- | :--- | :--- |
| **Lighting** | Baked Lightmaps + Light Probes + IBL + Directional/Point lights | Clustered Forward/Deferred + Baked/DDGI or SSGI + Physical Sun & Sky | Hybrid GI (Lumen-style / RTGI / Surfel) + ReSTIR / MegaLights |
| **Shadows & AO** | Single/2-split CSM + PCF + Baked AO / lightweight SSAO | 3–4 split CSM + PCSS / Contact Shadows + GTAO / HBAO+ | Virtual Shadow Maps / RT Shadows + RTAO / Distance Field AO |
| **Reflections** | Box-projected Reflection Probes + Fresnel + Specular AA | Hi-Z SSR + Reflection Probes fallback; Planar for hero mirrors/water | Hybrid Reflections (SSR + RT Fallback) or Hardware RT Reflections |
| **Materials** | PBR Metallic/Roughness, Trim Sheets, Texture Atlases, Vertex Blending | Detail Normals, POM, Deferred Decals, Height Blending, SSS, Weathering | Layered Materials, Micro-Displacement, Clear Coat/Anisotropy/Sheen, RVT |
| **Geometry** | Manual LODs, Instancing, Frustum/Distance Culling, Billboards | HLOD, GPU Instancing, Hi-Z Occlusion Culling, Octahedral Impostors | Virtual Geometry (Nanite-style), Meshlets, GPU-Driven Indirect Draw |
| **Post & AA** | HDR + AgX/ACES Tone Mapping + Bloom + FXAA/SMAA or MSAA | Physical Camera, EV100 Auto-Exposure, LUTs, TAA + Motion Vectors | Local Exposure, Per-Object Motion Blur, TSR / DLSS / FSR / XeSS + Frame Gen |
| **Audio** | Spatial panning, pitch/volume randomization, simple reverb zones | HRTF, Occlusion/Obstruction raycasts, Footstep Surface Detection, Adaptive Music | Convolution Reverb, Ambisonics, Procedural Audio, Dynamic Mixing |

---

## Cross-System Recipes

When a user asks for a complete gameplay moment or scene, combine these synchronized building blocks rather than tuning a single knob:

### 1. Weighty Combat & Action Impact
- **Game Feel**: 30–80 ms **Hit Stop** on heavy hits + directional **Screen Shake** with damped decay + **Anticipation** wind-up and **Follow-Through** recovery + **Input Buffering** (100–150 ms) + **Animation Canceling** on recovery frames.
- **VFX & Animation**: **Impact Effects** (spark burst + directional **Decals**) + **Additive Animation** hit-react flinch + brief emissive flash.
- **Audio & Haptics**: Layered transient impact SFX (punch + material crack) with pitch randomization + **Dynamic Mixing** ducking ambient beds briefly + **Haptics / Rumble** impulse matching impact weight.

### 2. Responsive Character Movement & Camera
- **Controls**: **Coyote Time** (80–120 ms) + **Input Buffering** (100–150 ms) + nonlinear acceleration/deceleration via **Easing Curves** + **Squash & Stretch** on jump/land.
- **Animation**: **Blend Spaces** / **Motion Matching** + **Foot IK** for stairs/slopes + **Root Motion** (or **Motion Warping** for vaults/climbs) + **Secondary Motion** on gear/cloth.
- **Camera**: **Camera Lag / Smoothing** with critically damped springs + **Camera Look-Ahead** in velocity/aim direction.

### 3. Believable Outdoor Scene
- **Lighting & Sky**: **Physical Sun & Sky** (Rayleigh + Mie scattering) + **Sky Light** + **Exponential Height Fog** for **Aerial Perspective** + **Cloud Shadows** scrolling across terrain.
- **Materials & Nature**: **Terrain Blending** with **Height-Based Blending** + **Anti-Tiling / Stochastic Texturing** + **Grass Instancing** with **Vertex Wind** + **Foliage Translucency** & **Leaf Backlighting**.
- **Color & Optics**: **HDR Rendering** + **ACES** or **AgX** **Tone Mapping** + subtle **EV100 Auto-Exposure** + **Color Scripting** to separate foreground, midground, and background via **Value Hierarchy**.

### 4. Atmospheric Interior
- **Lighting**: **Motivated Lighting** from **Practical Lights** (lamps, windows, consoles) + **IES Light Profiles** + **Light Portals** at openings + **Color Temperature** contrast (warm 2700–3200K practicals vs cool 6500K+ skylight).
- **Detail**: **Wear & Tear / Edge Wear**, **Grime / Dirt Masks**, **Deferred Decals** for story clutter, **Contact Shadows** and **GTAO** grounding props to surfaces.
- **Audio**: **Reverb Zones** matched to room volume/materials + **Occlusion / Obstruction** filtering sounds through walls and doorways + layered **Ambient Soundscapes**.

---

## Pre-Delivery Verification Checklist

Before finishing any game implementation or review, verify:

- [ ] **Visual readability**: Clear **Silhouette Readability** and **Value Hierarchy** (gameplay-critical objects stand out from backgrounds without blowing out highlights).
- [ ] **Physical sanity**: PBR albedos stay in realistic reflectance ranges (no pure `#000000` charcoal or `#FFFFFF` snow except emissives); lighting uses consistent exposure/tone mapping.
- [ ] **Feel & responsiveness**: Inputs register immediately with zero unintended dead frames; camera motion never fights player control or induces nausea.
- [ ] **Audio grounding**: No raw dry mono sound effects looping identically; sounds have spatial placement, variation, and mix headroom.
- [ ] **Performance hygiene**: Draw calls batched/instanced, LODs/culling active, shaders/PSOs accounted for to avoid hitches, and overdraw minimized on transparent particles/foliage.
