# Materials, Surfaces, Geometry & Detail

How surfaces react to light physically, how art assets avoid tiling and repetition, and how engines render millions of triangles and textures within memory and draw-call budgets.

---

## 1. Physically Based Materials (PBR)

- **PBR (Physically Based Rendering)**: Conserves energy (a surface never reflects more light than it receives) so materials look consistent under any lighting condition without manual per-scene hacking.
- **Metallic / Roughness Workflow**: Standard real-time parameterization:
  - **Albedo / Base Color**: Diffuse reflectance for dielectrics (`metallic = 0`), specular tint (`F0`) for bare metals (`metallic = 1`). *Rule*: Keep dielectric albedos in sRGB ~30–240 (avoid pure black `#000000` or pure white `#FFFFFF`) and bake *no* directional lighting or harsh shadows into albedo.
  - **Roughness Maps**: Microsurface smoothness (`0` = mirror, `1` = chalky matte). The single most important map for breaking up "plastic" CG surfaces; vary roughness across smudges, dust, oil, and wear.
- **GGX / Microfacet BRDF**: Industry-standard specular distribution with realistic long highlight tails.
- **Multi-Scatter Energy Compensation**: Single-scatter GGX loses energy and looks overly dark on rough metals (`roughness > 0.5`). Energy compensation restores realistic brightness on brushed/oxidized metals.

### Surface Relief & Micro-Detail
- **Normal Maps**: Perturb surface shading normals per texel to simulate bevels, panels, and grain without adding polygons. Keep tangent-space convention consistent (DirectX `-Y` vs OpenGL `+Y` green channel).
- **Detail Normal Maps** & **Detail Textures**: High-frequency tiled maps blended at close range so large assets stay crisp when the player walks right up to them.
- **Height Maps**: Grayscale elevation data driving parallax, blending, or true geometry displacement.
- **Parallax Occlusion Mapping (POM)**: Ray-marches a **Height Map** in tangent space to fake deep 3D relief (cobblestones, bullet holes, brick mortar) on flat quads. Watch silhouette edges (stays flat) and grazing-angle stepping artifacts.
- **Displacement**, **Tessellation**, & **Micro-Displacement**: Subdivides meshes (hardware tessellation or virtual micro-polygon displacement) and offsets real vertices along normals using a height map for true silhouettes. Reserve for terrain, hero stonework, or virtual-geometry workflows.

### Specialized Shading Models
- **Clear Coat**: Secondary low-roughness specular layer over a base material (car paint, lacquered wood, wet resin, carbon fiber).
- **Anisotropy**: Stretches specular highlights directionally along brushed metal grooves, silk threads, vinyl records, or hair strands.
- **Sheen**: Grazing-angle velvety retro-reflection for cloth, suede, peach fuzz, and dusty fabrics.
- **Thin-Film Iridescence**: Wavelength interference shifting specular color by viewing angle (soap bubbles, oil slicks, beetle shells, heat-treated titanium).
- **Subsurface Scattering (SSS)** & **Screen-Space Subsurface Scattering**: Light enters translucent media, scatters internally, and exits nearby (skin, wax, jade, ears, foliage). Screen-space SSS applies a depth/normal-aware diffusion blur in post, avoiding expensive per-light integration.
- **Translucency** & **Transmission**: Light passing through thin or solid media (frosted glass, cloth curtains, murky liquids, tinted crystal with Beer-Lambert thickness absorption).
- **Two-Sided Foliage Shading**: Approximates thin-leaf backlighting by wrapping diffuse light from the opposite normal side using a subsurface color/opacity mask.

---

## 2. Layered Materials, Anti-Tiling, Decals & Weathering

### Blending & Authoring Workflows
- **Triplanar Mapping**: Projects textures along world X, Y, Z axes based on surface normal; eliminates UV stretching on cliffs, sculpted rocks, and caves without manual unwrapping.
- **Layered Materials** & **Material Blending**: Combines reusable base materials (metal, paint, rust, mud) via masks rather than authoring monolithic unique textures per prop.
- **Vertex Color Blending**: Paints RGBA channels on mesh vertices to blend materials (e.g., brick → plaster → moss). Always pair with **Height-Based Blending** so mortar cracks fill with dirt or snow first instead of soft blurry linear fades.
- **Texture Atlases**: Packs multiple smaller textures into one sheet to reduce draw calls and texture binds (watch mipmap bleeding across atlas borders).
- **Trim Sheets**: Strips of reusable architectural patterns (moldings, bolts, panels, bevels) mapped across modular kits to achieve high texel density across huge levels with very few textures.
- **Tileable Textures**: Seamlessly repeating materials for large surfaces.
- **Texture Bombing / Anti-Tiling** & **Stochastic Texturing**: Breaks visible grid repetition on large terrain/floors by randomly rotating/offsetting Voronoi/hex tiles or blending multi-scale UV lookups.
- **Procedural Materials**: Node-graph or shader-generated textures (procedural noise and math graphs) offering resolution independence, parametric variation, and tiny disk footprints.

### Grounding Surfaces with History (**Decals** & **Weathering**)
Clean uniform surfaces scream "CG." Ground environments by layering environmental history:
- **Decals**, **Deferred Decals**, & **Mesh Decals**: Project stains, posters, cracks, puddles, bullet impacts, and drainage streaks onto underlying geometry. Use **Deferred Decals** for flexible world-space projection into the G-buffer, and **Mesh Decals** (floating offset geometry strips) for crisp hero bolts, panel seams, and lettering on curved assets without G-buffer overhead.
- **Curvature Maps**: Prebaked convex/concave edge masks driving automatic **Wear & Tear / Edge Wear** (chipped paint, polished metal corners) and cavity grime.
- **Weathering**, **Grime / Dirt Masks**, **Moss / Age Layers**: World-space upward-normal masks accumulate dust, **Moss / Age Layers**, and **Snow Accumulation** on top faces; bottom/cavity masks add splash mud and stains.
- **Wetness / Rain Puddles**: Darkens porous albedo (multiple internal scatter), drops roughness toward `0.05–0.15`, flattens normals inside pooled **Height-Based Blending** depressions, and adds animated ripple normals.

---

## 3. Geometry, Mesh Detail & Asset Architecture

- **Modular Assets** & **Kitbashing**: Build levels from standardized snapping architectural kits (walls, corners, pillars on a metric grid) plus kitbashed hero assemblies for rapid iteration, high reuse, and efficient instancing.
- **Silhouette Detail**: Prioritize polygon budget on outer silhouette curves and structural shapes the player reads from afar; delegate interior surface detail to normal/detail maps.
- **Bevel / Chamfer Edges**: Real-world objects rarely have razor-sharp 90° edges. Small chamfers catch **Specular Highlights** and immediately elevate realism.
- **Weighted Normals** & **Smoothing Groups**: Face-area-weighted vertex normals push shading curvature onto bevels so flat panels stay optically flat without needing heavy baked normal maps; **Smoothing Groups** control hard vs smooth shading seams.

### Scaling Geometry Across Distance
- **Level of Detail (LOD)** & **Mesh Simplification**: Swaps progressively decimated meshes at distance (LOD0 → LOD1 → LOD2 → LOD3) to eliminate sub-pixel triangle overshading (quad overdraw).
- **HLOD (Hierarchical LOD)**: Merges clusters of distant static meshes and textures into single simplified proxy meshes + atlased materials so whole city blocks render in one draw call.
- **Billboards**, **Impostors**, & **Octahedral Impostors**: Replace distant trees/props with camera-facing textured quads (**Billboards**) or pre-rendered multi-angle sprite sheets (**Octahedral Impostors**) that blend smoothly across viewing angles with normals and depth.
- **Virtual Geometry (Nanite-style)** & **Meshlets / Cluster Culling**: Splits high-poly meshes into small triangle clusters (~64–128 tris, **Meshlets**), streams and culls clusters per-frame on the GPU to pixel-sized detail, removing manual LOD authoring and pop-in.
- **GPU-Driven Rendering** & **Indirect Draw**: Moves visibility culling, LOD selection, and draw argument generation onto GPU compute shaders (`DrawIndexedIndirect` / mesh shaders), eliminating CPU draw-call bottlenecks.
- **Instancing** & **Hierarchical Instanced Meshes**: Renders thousands of identical meshes (trees, rocks, bolts, grass) in a single draw call with per-instance transforms/parameters; hierarchical instancing adds per-cluster frustum/LOD culling.

---

## 4. Culling & Texture Streaming

- **Frustum Culling**: Skips objects outside the camera view frustum.
- **Distance Culling**: Drops tiny clutter/decals beyond a screen-size or distance threshold.
- **Occlusion Culling** & **Hi-Z Occlusion**: Skips objects completely hidden behind walls/hills using software rasterizers, portals, or GPU compute tests against the previous frame's hierarchical depth buffer (**Hi-Z Occlusion**).
- **Mipmapping**: Pre-filtered power-of-two texture downscales preventing moiré aliasing and improving GPU texture cache hit rates. Always generate mipmaps for world textures (with anisotropic filtering).
- **Streaming** & **Texture Streaming**: Dynamically loads only the mip levels needed for current camera distance into VRAM, preventing out-of-memory crashes while prioritizing hero/close surfaces.
- **Virtual Texturing** & **Runtime Virtual Texturing**: Pages massive textures in small tiles on demand (like virtual memory). **Runtime Virtual Texturing** bakes blended terrain layers, splines, and decals into a cached virtual page table at runtime so complex multi-layer landscape shaders cost a single lookup per pixel.
