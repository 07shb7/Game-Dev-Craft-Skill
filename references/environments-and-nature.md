# Atmosphere, Sky, Water & Nature

How outdoor worlds convey scale, depth, weather, living vegetation, and believable bodies of water without collapsing frame budgets.

---

## 1. Atmosphere, Sky & Weather

### Physical Sky & Atmospheric Scattering
- **Physical Sky Atmosphere**: Simulates sunlight traveling through planetary air layers instead of painting static gradients, unifying sun color, horizon haze, and **Time-of-Day** transitions.
- **Rayleigh Scattering**: Wavelength-dependent scattering by small air molecules, producing crisp blue daytime skies and warm red/orange sunsets as sunlight traverses thicker atmosphere.
- **Mie Scattering**: Forward-peaked scattering by larger aerosols (**Dust / Haze**, moisture), producing bright glowing solar halos, misty horizons, and silver linings around clouds.
- **Aerial Perspective**: Progressive desaturation and bluish atmospheric tinting of distant mountains/buildings; essential for communicating massive scale and separating foreground from background.
- **Sky Dome**: Lightweight fallback/stylized hemisphere mesh using painted panoramas, procedural gradients, or baked HDRIs when full physical scattering isn't needed.
- **Star Field / Night Sky** & **Moonlight**: Procedural or cubemap starfields + milky way paired with a cool, low-intensity directional **Moonlight** (~4100K–6500K artistic cool tint, low lux, soft shadows) so nighttime remains readable rather than pitch black.

### Fog, Light Shafts & Clouds
- **Height Fog** & **Exponential Height Fog**: Analytic depth-and-altitude fog that thickens in valleys and thins at mountain peaks. Cheap, fast, and effective on every platform tier.
- **Volumetric Fog** & **Froxel Fog**: Injects local lights, shadow maps, and participating media into a camera-frustum 3D voxel grid (**Froxel Fog**: frustum-aligned voxels) with temporal reprojection, producing true 3D light beams through windows, headlights, and torches.
- **God Rays / Light Shafts** & **Crepuscular Rays**: Dramatic beams of sunlight piercing foliage canopies, cathedral windows, or cloud breaks. Build via **Volumetric Fog** (3D accurate), radial screen-space occlusion blur (cheap when sun is on-screen), or additive alpha-faded mesh cones (ultra-cheap, art-directable).
- **Volumetric Clouds** & **Cloud Shadows**: Ray-marched 3D noise clouds lit with multi-scattering silver-lining approximations; project their opacity downward as **Cloud Shadows** sweeping across landscapes to bring static environments alive.

### Weather & Environmental Motion
- **Weather System**: Central controller coordinating sky overcast coverage, wind strength, lighting color temperature, puddle wetness, audio ambience, and precipitation transitions smoothly via state blending.
- **Rain / Snow Particles**: Spawn GPU particles in a camera-following local bounding box rather than across the entire world; orient rain streaks along velocity + wind vector and add splash decals/ripples on ground hit.
- **Wind System**: Global wind vector (direction, speed, gust turbulence) read consistently by foliage, cloth, particles, clouds, and water so the whole world breathes together.
- **Dust / Haze**: Floating sunlit dust motes near windows or airborne desert haze to give air tangible thickness.
- **Heat Shimmer**: Screen-space UV refraction driven by scrolling noise masks above fire, exhaust vents, desert tarmac, or lava.

---

## 2. Water Engineering

Believable water combines **motion**, **optical depth**, **surface reflections**, and **shoreline interaction**. Never ship a flat scrolling blue plane.

### Surface Motion
- **Gerstner Waves**: Sum of 4-12 directional trochoidal sine waves displacing vertices horizontally and vertically into sharp crests and wide troughs. Cheap, deterministic (easy CPU/GPU buoyancy queries), and ideal for lakes, stylized oceans, browser games, and mobile.
- **FFT Ocean** (Fast Fourier Transform): Evaluates JONSWAP/Phillips oceanographic spectra on GPU compute shaders to generate non-repeating, physically authentic open-sea chop, swell, and folding foam masks.
- **Flow Maps**: 2D RG vector textures painted along riverbeds and around boulders to advect UV coordinates (with dual-phase crossfading to hide distortion reset), creating convincing rapids and eddies.
- **Ripples**: Dynamic normal perturbations from raindrops, footsteps, boats, or projectiles (expanding ring decals or 2D wave-equation heightfield simulation around the player).

### Optical Appearance & Boundaries
- **Depth-Based Water Color**: Compares water surface depth to opaque scene depth behind it (`sceneDepth - waterDepth`) using Beer-Lambert absorption: shallow edges stay clear/turquoise while deep water absorbs red light first and shifts toward dark blue-green.
- **Refraction**: Distorts the underwater scene color buffer along surface normals (clamped so foreground dry objects above water aren't falsely pulled into refraction).
- **Water Reflections**: Driven by **Fresnel** (grazing angles reflect sky/surroundings; steep top-down angles reveal underwater depth). Combine **Planar Reflections** (calm pools), **SSR**, or **Reflection Probes** / RT fallback.
- **Water Caustics**: Animated light refraction patterns projected onto submerged seabeds, pool floors, and hulls (scrolling dual-layer Voronoi/caustic textures or triplanar light functions modulated by water depth).
- **Underwater Fog**: Dense short-range distance fog + tinted color grading + suspended particulate + subtle screen distortion triggered when the camera crosses below the water heightfield.
- **Foam** & **Shoreline Waves**: White aerated foam where depth difference is tiny (shoreline contact), around obstacle intersections, and on steep wave crests; animate rhythmic **Shoreline Waves** washing up and receding on beaches.
- **Wet Surfaces**: Extend a darkened, low-roughness wet band above the waterline and wave wash zone so dry terrain blends seamlessly into water.

---

## 3. Foliage, Nature & Terrain

Foliage is one of the fastest ways to blow a frame budget via alpha overdraw and draw calls.

### Vegetation Rendering & Animation
- **Grass Instancing**: Draw hundreds of thousands of grass blades/clumps with GPU **Instancing** (or indirect compute culling) driven by terrain masks and distance density fade. Prefer tight opaque geometry blades over giant alpha-tested quads to slash overdraw.
- **Grass Interaction**: Bend grass away from characters, vehicles, and explosions by writing actor positions/velocities into a player-centered 2D render target or passing nearest trail capsules to the grass vertex shader.
- **Foliage Wind Animation** & **Vertex Wind**: Hierarchical vertex shader motion combining low-frequency trunk sway, medium branch bend, and high-frequency leaf flutter, phase-offset per instance world position so forests never sway in lockstep.
- **Pivot Painter**: Bakes hierarchical branch/leaf pivot positions and axes into textures/UVs offline so GPU vertex shaders rotate individual branches realistically around their true attachment points with zero skeletal bones.
- **Foliage Translucency** & **Leaf Backlighting**: Uses **Two-Sided Foliage Shading** with subsurface tint maps so sunlight shines warm yellow-green through leaves when viewed against the sun.
- **Alpha-to-Coverage**: Converts alpha masks to MSAA subpixel coverage masks for crisp, soft-looking vegetation edges without sorting errors (when using MSAA).
- **Tree Impostors** & **Dithered LOD Transition**: Swap distant trees to **Octahedral Impostors** / cross-cards and fade LOD transitions with screen-space stipple/dither (**Dithered LOD Transition**) resolved cleanly by TAA, eliminating jarring pop-in.

### Procedural Nature & Terrain
- **Procedural Scattering** & **Biome Rules**: Populate trees, shrubs, **Ground Cover**, and **Rocks & Debris Scattering** automatically using slope, altitude, moisture, soil mask, and distance-to-water **Biome Rules** (avoiding hand-placing 50,000 pebbles while allowing manual hero overrides).
- **Landscape Layers** & **Terrain Blending**: Paint/splat materials (grass, mud, scree, snow) across terrain heightmaps using **Height-Based Blending** and **Anti-Tiling**; blend rock/cliff meshes seamlessly into ground via **Runtime Virtual Texturing** or shader world-height transition skirts so props don't look "pasted" onto flat terrain.
