# Lighting, Shadows & Occlusion

How light enters a scene, bounces between surfaces, casts shadows, and grounds objects in crevices. Good lighting establishes mood, depth, and gameplay readability before shaders or post-processing ever run.

---

## 1. Global Illumination & Indirect Light

Direct light alone leaves shadowed surfaces flat and dead. **Global Illumination (GI)** simulates indirect light bouncing off surfaces (**Multi-Bounce Indirect Light**) so colored walls tint nearby geometry (**Color Bleeding**).

### Choosing a GI Architecture

| Technique | How It Works | Best For | Tradeoffs / Pitfalls |
| :--- | :--- | :--- | :--- |
| **Baked GI** (**Lightmaps** + **Light Probes**) | Offline path tracer stores static indirect light in UV2 lightmaps and dynamic object irradiance in sparse 3D probes (**Irradiance Volumes**) encoded as **Spherical Harmonics (SH) Lighting**. | Mobile, browser, VR, and static levels with fixed lighting. | Static lights/geometry cannot move; requires non-overlapping lightmap UVs; baking iteration time. |
| **Real-time GI**: **DDGI (Dynamic Diffuse Global Illumination)** | Uniform 3D grid of irradiance + visibility probes updated every frame via ray tracing. Visibility depth moments prevent light leaking. | Dynamic time-of-day, destructible rooms, desktop/console. | Probe grid resolution limits fine contact bounce; needs careful probe placement near thin walls. |
| **Screen-Space GI (SSGI)** | Marches rays in screen space against the depth + color buffer. | Cheap dynamic bounce boost on top of probes/IBL. | Off-screen light sources disappear when you look away; view-dependent flicker. |
| **Voxel GI (VXGI)** | Voxelizes scene into a 3D clipmap and cone-traces diffuse/specular bounce. | Stylised or mid-scale dynamic scenes without hardware RT. | High VRAM/bandwidth; coarse voxel leaks on thin walls. |
| **Surfel GI** & **Radiance Cache** | Places persistent world-space surface elements (surfels) or hierarchical spatial cells that accumulate filtered radiance over time. | High-end dynamic open worlds with low per-frame ray budgets. | Requires temporal convergence; sudden lighting changes can lag slightly. |
| **Lumen-style Hybrid GI** | Combines screen traces (near detail) + signed distance fields / software ray tracing or hardware RT (mid-range) + surface cache / **Radiance Cache** (far). | High-end fully dynamic worlds without offline baking. | Heavy baseline GPU cost; requires clean modular thickness to avoid leaks. |

### Environment & Sky Lighting
- **Image-Based Lighting (IBL)** / **HDRI Environment Lighting**: Uses a 360° high-dynamic-range cubemap (convolved into diffuse irradiance and prefiltered specular mip chains) to light the whole scene cohesively.
- **Sky Light**: Captures distant sky/atmosphere into an environment probe for ambient fill. Pair with **Skylight Occlusion** so interiors aren't lit by the outdoor sky.
- **Physical Sun & Sky**: Couples solar elevation, atmospheric scattering, and sky irradiance so **Time-of-Day Lighting** shifts color and intensity automatically rather than hand-keying disconnected colors.
- **Bent Normals**: Precomputed average unoccluded direction per texel; bends diffuse/IBL lookups away from occluded crevices to sharpen indirect lighting and reduce leaks.

---

## 2. Direct Lights, Art Direction & Physical Units

### Light Types & Shaping
- **Directional Light**: Infinite parallel rays (sun/moon). Primary shadow caster outdoors.
- **Point / Spot / Rect / Area Lights**: Local analytical emitters. Use **LTC Area Lights** (Linearly Transformed Cosines) for physically plausible glossy rectangular/tube highlights without noise.
- **IES Light Profiles**: Measured photometric distributions from real fixtures; instantly breaks sterile uniform spotlights into realistic wall scallops.
- **Light Functions / Gobos / Cookies**: Projected 2D textures/masks on lights to fake window blinds, foliage dapples, moving fans, or water caustics cheaply.
- **Emissive Lighting**: Self-illuminated surfaces (screens, neon, lava). Only illuminates surrounding objects if fed into GI (baked, Lumen, DDGI, or placed proxy lights).
- **Light Portals**: Guide environment/sky sampling through windows and doorways so interiors receive clean, noise-free bounce from outside.

### Cinematographic Lighting Craft
- **Motivated Lighting**: Every key light should have a believable in-world source (window, torch, overhead fixture, sky opening).
- **Practical Lights**: Visible diegetic light fixtures in the scene (lamps, monitors, sconces) that justify local illumination.
- **Three-Point Lighting**: Classic character/hero rig using a Key (primary direction), Fill (softens shadows), and **Rim Light** (separates silhouette from dark backgrounds).
- **Bounce Card / Fill Light**: Low-intensity, shadowless or softly shadowed area light placed to fake strong bounce off floors/walls for readability without washing out contrast.

### Physically Based Calibration
- **Physically Based Light Units (Lux, Lumens, Candela)**:
  - Directional sun/sky in **Lux** (e.g., bright sun ~80,000–120,000 lux; overcast ~5,000–15,000 lux; moonlight ~0.1–0.3 lux).
  - Point/Area bulbs in **Lumens** (e.g., 800 lm household bulb; 3,000 lm shop light).
  - Spotlights/flashlights in **Candela** (luminous intensity per steradian).
- **Kelvin Color Temperature**: Use physical color temperatures (1800K candle, 2700K warm tungsten, 4000K office fluorescent, 5500K midday sun, 7000K–10,000K blue sky shade) instead of arbitrary saturated RGB tints.

---

## 3. Many-Light Pipelines & Leak Prevention

- **Tiled Lighting**: Subdivides the screen into 2D tiles (e.g., 16×16 px), culls lights per tile frustum on compute. Breaks down with large depth discontinuities inside a tile.
- **Clustered Forward / Deferred Lighting**: Extends tiled culling into 3D depth slices (clusters), eliminating depth-discontinuity waste and supporting transparent/forward-lit objects cleanly.
- **Many-Light Sampling** / **ReSTIR** (Reservoir-based Spatiotemporal Importance Resampling) / **MegaLights-style Stochastic Lighting**: Handles hundreds to thousands of shadowed area/emissive lights in real time by sampling a small subset of important lights per pixel and reusing samples spatially and temporally before denoising.
- **Light Leaking Prevention**:
  - Give architectural walls real thickness (typically ≥ 15–30 cm, never single-sided zero-thickness planes).
  - Use probe visibility / Chebyshev depth tests (DDGI) and normal-offset biasing.
  - Keep **Light Probes** / **Irradiance Volumes** out of solid wall geometry.

---

## 4. Shadows

| Technique | Mechanism | When to Use | Key Fixes & Tuning |
| :--- | :--- | :--- | :--- |
| **Shadow Maps** | Render scene depth from the light's POV; compare receiver depth. | Default for local spot/point lights. | Set tight near/far planes to maximize depth precision. |
| **Cascaded Shadow Maps (CSM)** + **Cascade Blending** | Splits camera frustum into depth slices, each with its own directional shadow map; blends seams between slices. | Outdoor directional sunlight. | Use logarithmic-linear split distribution; tune 3–4 cascades; enable **Cascade Blending** to hide resolution pops. |
| **Virtual Shadow Maps** | Sparse tiled high-res shadow atlas paged on demand for visible pixels only. | High-end scenes with dense geometry (pairs with virtual geometry). | Monitor page pool overflow; avoid invalidating static shadow pages unnecessarily. |
| **PCF Soft Shadows** | Averages multiple shadow-map depth tests in a kernel. | Standard smooth shadow edges. | Fixed penumbra width; use Poisson disk / rotated noise to hide grid banding. |
| **PCSS (Percentage-Closer Soft Shadows)** | Blocker search scales filter radius by blocker-to-receiver distance. | Realistic contact-hardening shadows (sharp near feet, soft far away). | Cap blocker search radius to protect GPU budget. |
| **Contact Shadows** / **Screen-Space Shadows** | Short ray march in the screen depth buffer toward the light. | Fine grounding shadows on grass, eyebrows, pebbles, props that shadow maps miss. | Keep ray length short (a few centimeters) to avoid false dark halos behind foreground silhouettes. |
| **Distance Field Shadows** | Traces signed distance fields of meshes for soft area-light shadows at mid/far distances. | Open-world distant soft shadows without expensive CSM cascades. | Works best on static rigid assets, not skinned characters. |
| **Capsule Shadows** | Approximates skinned character limbs with capsules for cheap soft indirect/direct grounding shadows. | Crowds, subtle indoor grounding shadows under characters. | Pair with directional shadows rather than replacing crisp sunlit silhouettes. |
| **Ray-Traced Shadows** | Hardware ray queries against BVH with area-light disk jitter + denoiser. | Physically accurate variable penumbra and zero shadow acne. | Budget rays per pixel (1 spp + temporal denoiser). |
| **Cloud Shadows** | Scrolling 2D coverage mask projected onto world terrain/objects. | Instantly adds scale and motion to static outdoor landscapes. | Match scroll direction and speed to the wind system. |

### Fixing Shadow Artifacts (**Shadow Bias / Slope Bias**)
- **Shadow Acne** (striped self-shadowing on lit faces): Increase normal offset bias and **Slope Bias** (scales bias with surface grazing angle to light).
- **Peter Panning** (shadows detached from object base): Excessive constant depth bias. Lower depth bias, prefer normal-offset bias, and enable **Contact Shadows** to lock feet and props to the ground.

---

## 5. Ambient Occlusion & Micro-Shadowing

**Ambient Occlusion (AO)** darkens cavities and crevices where ambient/indirect light cannot easily reach (apply AO to *indirect* light, never indiscriminately multiply direct sunlight by AO).

- **Baked AO**: High-quality static cavity darkening stored in textures or vertex colors; practically free at runtime.
- **SSAO**: Screen-space random hemisphere depth sampling. Cheap, works everywhere, prone to halos and noise.
- **HBAO+** / **Horizon-Based Occlusion**: Marches screen-space horizons to estimate unoccluded solid angle accurately with fewer halos than basic SSAO.
- **GTAO** (Ground-Truth Ambient Occlusion): Modern horizon-integrated screen-space AO that closely matches ray-traced ground truth at low cost; default choice for desktop 3D.
- **Ray-Traced AO (RTAO)**: Traces short hardware rays in a hemisphere around the shading normal; eliminates screen-space edge/off-screen artifacts.
- **Distance Field AO**: Computes large-scale sky occlusion from mesh signed distance fields; ideal for dynamic mid-range ambient grounding outdoors.
- **Specular Occlusion**: Derives specular darkening from diffuse AO, roughness, and view angle (e.g., Lagarde's formula) so wet/metallic surfaces don't glow unnaturally inside dark corners.
- **Micro-Shadowing**: Uses high-frequency normal/cavity/AO maps to attenuate direct light in tiny pores, fabric weaves, and bark crevices where macro shadow maps lack resolution.
