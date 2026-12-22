# Game Dev Craft (`game-dev-craft`)

An engine-agnostic Agent Skill that equips AI coding agents with practical, production-grade knowledge of real-time game engineering, covering **lighting, shadows, reflections, ray tracing, PBR materials, geometry/LODs, atmosphere, water, foliage, cameras, post-processing, upscaling, character animation, VFX, physics, game feel, spatial audio, world building, and GPU/frame performance**.

Built for developers creating games with AI agents in **any game engine, framework, graphics API, or custom runtime** (2D, 2.5D, or 3D; web, mobile, desktop, console, or VR).

---

## Why Use This Skill?

Out of the box, AI agents often generate flat default lighting, floaty movement, noisy shaders, unspatialized audio, or mismatched rendering techniques for your target hardware. `game-dev-craft` uses **progressive disclosure** to keep context lean:

- **`SKILL.md`** gives the agent a compact workflow, hardware tier matrix (Web/Mobile vs Desktop Indie vs High-End/AAA), cross-system gameplay recipes, and a domain routing table.
- **`references/*.md`** hold deep, actionable engineering guides loaded on demand only for the subsystem you are building or debugging.

---

## Package Structure

```text
game-dev-craft/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
└── references/
    ├── lighting-and-shadows.md
    ├── reflections-and-raytracing.md
    ├── materials-and-geometry.md
    ├── environments-and-nature.md
    ├── camera-postfx-and-upscaling.md
    ├── animation-vfx-and-physics.md
    ├── game-feel-and-audio.md
    └── world-building-and-performance.md
```

---

## Covered Disciplines (17 Domains, 345 Concepts)

| Reference File | Domains Included |
| :--- | :--- |
| [lighting-and-shadows.md](./references/lighting-and-shadows.md) | Lighting (GI, probes, DDGI, Lumen-style, IBL, physical units, Kelvin, ReSTIR) & Shadows/Occlusion (CSM, VSM, PCSS, contact shadows, GTAO, RTAO) |
| [reflections-and-raytracing.md](./references/reflections-and-raytracing.md) | Reflections (Hi-Z SSR, box-projected probes, planar, Fresnel, specular AA) & Ray/Path Tracing (BVH, TLAS/BLAS, SVGF/NRD denoising, blue noise) |
| [materials-and-geometry.md](./references/materials-and-geometry.md) | Materials & Surfaces (PBR, GGX, POM, clear coat, SSS, trim sheets, decals, weathering) & Geometry & Detail (LOD/HLOD, meshlets, instancing, impostors, Hi-Z culling, virtual texturing) |
| [environments-and-nature.md](./references/environments-and-nature.md) | Atmosphere & Sky (Rayleigh/Mie, froxel volumetric fog, clouds, weather), Water (FFT/Gerstner, caustics, flow maps, foam), & Foliage & Nature (Pivot Painter, grass interaction, biomes, terrain blending) |
| [camera-postfx-and-upscaling.md](./references/camera-postfx-and-upscaling.md) | Post-Processing & Camera (HDR, ACES/AgX, EV100, bloom, DoF, bokeh, physical camera) & Anti-Aliasing & Upscaling (TAA, TSR, DLSS, FSR, XeSS, motion vectors, jitter, frame gen) |
| [animation-vfx-and-physics.md](./references/animation-vfx-and-physics.md) | Animation & Characters (IK, foot placement, motion matching, root motion, motion warping, cloth, strand hair, skin/eye shading) & VFX & Physics (GPU particles, flipbooks, soft particles, fracture, rigid/vehicle/soft body) |
| [game-feel-and-audio.md](./references/game-feel-and-audio.md) | Game Feel (hit stop, screen shake, coyote time, input buffering, animation canceling, camera look-ahead, juice) & Audio (spatial audio, HRTF, occlusion/obstruction, convolution reverb, ambisonics, adaptive music, dynamic mixing) |
| [world-building-and-performance.md](./references/world-building-and-performance.md) | World Building (world partition, PCG, splines, composition, value hierarchy, color scripting, storytelling) & Performance (frame budgets, GPU profiling, batching, async compute, PSO precaching, VRS, bindless, render graphs) |

---

## Installation

### Install via Agent Skills CLI
```bash
npx skills add 07shb7/Game-Dev-Craft-Skill
```

### Manual Installation
Copy the `game-dev-craft/` directory into your agent's skills folder:

- **Project-local (recommended for teams):** `.agents/skills/game-dev-craft/`
- **Global (Antigravity):** `~/.gemini/config/skills/game-dev-craft/`
- **Global (generic agents):** `~/.agents/skills/game-dev-craft/`

---

## Publishing Checklist

To make this skill publicly installable:

1. Review `SKILL.md` and all files under `references/`.
2. Switch the GitHub repository visibility from **Private** to **Public** when ready.
3. Share the install command so any user can add it to their AI coding agent:
   ```bash
   npx skills add 07shb7/Game-Dev-Craft-Skill
   ```

---

## Example Prompts

- *"My 3D forest scene looks flat and drops to 25 FPS. Upgrade the lighting, grass instancing, fog, and tone mapping within a 16 ms frame budget."*
- *"Our melee combat feels floaty. Add hit stop, input buffering, animation canceling, directional screen shake, and layered impact VFX and audio."*
- *"Design an indoor-to-outdoor lighting and audio transition with auto-exposure, local exposure, reverb zones, and wall occlusion."*
- *"Fix shadow acne, specular shimmering on wet concrete, and tiling seams on our cliff terrain."*

---

## License

MIT License. See [LICENSE](./LICENSE) for details.
