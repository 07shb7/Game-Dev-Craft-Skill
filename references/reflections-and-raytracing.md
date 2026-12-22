# Reflections, Ray Tracing & Path Tracing

How surfaces mirror their surroundings and how modern real-time ray tracing replaces screen-space approximations while staying within frame budgets.

---

## 1. Specular Fundamentals & Reflections Stack

Every dielectric and metallic surface reflects light according to its microfacet roughness and viewing angle:

- **Fresnel**: Reflectivity increases dramatically at grazing viewing angles (Schlick approximation). Even matte materials (rough wood, asphalt, fabric) develop grazing sheen; never disable Fresnel on PBR surfaces.
- **Specular Highlights**: Direct reflections of analytical light sources shaped by surface roughness (tight/bright on polished metal, wide/soft on rough stone).
- **Specular Anti-Aliasing**: High-frequency normal maps and curved thin edges cause harsh shimmering ("fireflies" / sparkle) as pixels move. Mitigate by increasing effective roughness proportionally to screen-space normal variance (Toksvig / Kaplanyan specular AA) or prefiltering normal variance into roughness mipmaps.
- **Glossy Reflections**: Blurred environment reflections whose lobe width grows with surface roughness. Requires mip-filtered cubemaps or multi-sample importance-sampled rays.

### Building a Layered Reflection Stack

Real-time games rarely rely on a single reflection method. Layer fallbacks from fastest/most local to broadest:

| Technique | Mechanism | Strengths | Limitations & Mitigations |
| :--- | :--- | :--- | :--- |
| **Reflection Probes** / **Reflection Captures** | Pre-captured (or periodically updated) 360° cubemaps placed throughout a level. | Very fast, handles off-screen geometry, works on all tiers. | Parallax breaks in rooms unless box-projected; stale for moving objects. |
| **Box-Projected / Parallax-Corrected Cubemaps** | Intersects reflection ray against a bounding box around the room before sampling the cubemap. | Anchors indoor reflections accurately to walls and floors at almost zero extra cost. | Fits rectangular rooms best; blend multiple probes across doorways. |
| **Planar Reflections** | Re-renders the scene from a mirrored camera across a flat plane. | Razor-sharp, artifact-free mirrors and calm architectural water. | Doubles geometry/draw cost per mirror plane; only valid for a single flat plane. |
| **Screen-Space Reflections (SSR)** | Marches reflected rays across the camera's depth buffer and samples previous-frame color. | Accurate contact reflections for dynamic objects, cheap on mid-range GPUs. | Cannot reflect off-screen or back-facing objects; fade gracefully to cubemaps at screen edges. |
| **Hi-Z SSR** | Uses a hierarchical min/max depth pyramid (Hi-Z) to skip empty space during screen-space marching. | Much faster and longer-range than linear SSR with fewer missed thin objects. | Requires building a Hi-Z depth mip chain each frame (reusable for occlusion culling). |
| **Stochastic SSR** | Fires fewer jittered rays distributed over the GGX roughness lobe, then resolves spatially + temporally. | Supports accurate rough **Glossy Reflections** that blur with distance (contact-hardening). | Needs temporal reuse and clamping to prevent ghosting/noise. |
| **Ray-Traced Reflections** | Traces hardware rays against the scene acceleration structure. | Reflects off-screen objects, back faces, dynamic characters, and curved mirrors accurately. | Expensive at high roughness or multi-bounce; cap max roughness threshold and fallback to probes/GI. |
| **Hybrid Reflections (SSR + RT Fallback)** | Tries **Hi-Z SSR** first; only fires hardware rays on screen-space misses or grazing failures. | Cuts RT ray count dramatically while eliminating SSR edge/occlusion holes. | Match shading/lighting between SSR color buffer and RT hit shaders to avoid visible seams. |

---

## 2. Hardware Ray Tracing Architecture

- **Hardware Ray Tracing**: Dedicated GPU RT cores accelerate ray-triangle and ray-box intersection tests, making selective real-time ray effects viable at 60 FPS.
- **Ray Queries / Inline Ray Tracing**: Lets compute or pixel shaders trace rays directly inline without full ray-generation/miss/hit shader binding tables. Ideal for shadow rays, AO, and hybrid passes with lower driver/dispatch overhead.
- **BVH (Bounding Volume Hierarchy)**: Tree of axis-aligned bounding boxes enclosing scene geometry so rays skip empty space in $O(\log N)$ time.
- **TLAS / BLAS**:
  - **BLAS (Bottom-Level Acceleration Structure)**: Per-mesh triangle geometry BVH. Built once for static meshes; refitted/rebuilt for skinned or deforming meshes.
  - **TLAS (Top-Level Acceleration Structure)**: Scene-wide instance list referencing BLAS nodes with transforms, masks, and material offsets. Rebuilt quickly every frame for dynamic transforms.
  - *Performance rule*: Keep BLAS count compact via instancing, avoid excessive alpha-tested (any-hit) foliage triangles in RT scenes, and exclude tiny clutter via instance masks.

---

## 3. Ray-Traced Effects & Path Tracing

- **RT Shadows**: Exact visibility rays toward directional/area light disks; eliminates shadow map biasing and cascade seams.
- **RT Reflections**: Specular rays sampled along the microfacet normal; use roughness cutoffs (e.g., fallback to GI/probes above roughness `0.5–0.6`) and simplified hit shaders for speed.
- **RT Global Illumination (RTGI)**: Diffuse hemisphere rays capturing multi-bounce color bleeding and dynamic sky/emissive bounce without lightmaps or screen-space loss.
- **RT Translucency**: Traces refractive rays through glass, ice, and crystal with accurate internal reflections and absorption instead of distorted screen-space refraction.
- **RT Caustics**: Traces or guides light paths through refractive/reflective surfaces (water, glass) onto receivers; typically reserved for hero moments or photon/path-guided budgets due to high variance.
- **Path Tracing**: Unifies GI, reflections, shadows, translucency, and caustics into one unbiased Monte Carlo transport loop with multiple bounces. Used for photo modes, offline bakes, high-end PC overdrive modes (paired with neural upscaling/denoising), or ground-truth reference renders during art development.

---

## 4. Sampling & Denoising (Making Low-SPP Ray Tracing Clean)

Real-time RT can typically afford only 0.5 to 2 rays per pixel (spp). Raw output is heavily speckled unless paired with smart sampling and denoising:

- **Importance Sampling**: Concentrates random ray directions toward regions that contribute the most energy (cosine-weighted hemispheres for diffuse, GGX VNDF for glossy specular, light-power/ReSTIR PDFs for direct lights) to slash variance.
- **Blue Noise Sampling**: Uses spatio-temporal blue noise masks instead of white noise so per-pixel estimation error concentrates in high frequencies that human eyes barely notice and denoisers blur cleanly.
- **Denoising**: Reconstructs clean images from sparse noisy samples without smearing fine geometry edges or texture detail. Always feed denoisers demodulated radiance (separate lighting from albedo/normal detail so textures stay sharp) plus depth, normals, roughness, and motion vectors.
- **SVGF / Temporal Denoiser** (Spatiotemporal Variance-Guided Filtering): Accumulates history over frames via motion-vector reprojection, rejects disoccluded pixels using depth/normal checks, estimates local variance, and applies an edge-stopping À-Trous wavelet spatial blur.
- **NRD-style Denoising** (real-time signal-specific denoisers such as ReBLUR, ReLAX, or SIGMA): Separately tuned denoisers for diffuse/specular radiance, shadows, and reflections, factoring in hit-distance parallax so moving reflections don't smear or lag behind moving mirrors.

### Common RT Failure Modes & Fixes
- **Reflection ghosting / lag**: Reject specular history using virtual hit-distance motion vectors, not just surface motion vectors.
- **Dark/black ray-traced surfaces**: Missing sky miss shader, inverted normals in BLAS, or self-intersection (add a tiny normal-scaled ray `tMin` bias).
- **Frame time spikes in forests**: Any-hit shaders on alpha-cutout leaves stall traversal. Use tight leaf geometry masks, opaque proxy LODs in BLAS, or exclude dense distant foliage from TLAS.
