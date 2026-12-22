# Animation, Characters, VFX & Physics

How characters move with physical weight, how cloth/hair/faces avoid the uncanny valley, and how particle effects and physical simulation sell impact and destruction.

---

## 1. Character Animation Architecture

### Core Rigging & Locomotion Pipelines
- **Skeletal Animation**: Hierarchical bone transforms deforming skinned meshes via vertex weights (Linear Blend Skinning or Dual Quaternion Skinning to prevent candy-wrapper shoulder/wrist collapse).
- **Retargeting**: Remaps animation clips between skeletons with different proportions or joint orientations (using IK goals + bone chains) so one mocap library powers tall, short, and stylized characters.
- **State Machines**: Graph of discrete behavioral states (Idle, Walk, Run, Jump, Fall, Attack) with deterministic transition rules and crossfade durations (**Animation Blending**). Keep state graphs modular using layered sub-machines (lower-body locomotion + upper-body aim/action).
- **Blend Spaces**: 1D or 2D parametric interpolation grids (e.g., speed × turn angle or strafe X × forward Y) that smoothly blend walk/jog/sprint/lean loops without combinatorial state explosion. Always synchronize foot phases (sync groups) so legs don't cross awkwardly mid-blend.
- **Motion Matching**: Replaces fragile locomotion state-machine webs by searching a large database of mocap poses every few frames for the clip frame whose pose + future trajectory best matches the player's current velocity and input trajectory, then inertialization-blending seamlessly into it.
- **Root Motion**: Drives capsule world translation/rotation from the animation's root bone so foot plants never slide on the ground. Best for melee combat, climbs, and weighty realistic characters; blend toward code-driven movement for hyper-responsive twitch platformers/shooters.
- **Motion Warping**: Dynamically stretches, compresses, or rotates root-motion windows toward a runtime world target (e.g., vaulting over varying wall heights, aligning a sword lunge to an enemy, grabbing a ledge).

### Procedural & Physics-Driven Motion
- **Control Rig**: Real-time procedural rigging graph running in-engine (not just in offline 3D DCC tools) for runtime constraints, aim offsets, weapon recoil, and procedural secondary rigs.
- **IK (Inverse Kinematics)**, **Full-Body IK**, & **Foot IK / Foot Placement**:
  - **Foot IK / Foot Placement**: Raycasts under each foot to plant soles flush onto slopes, stairs, and rubble while lowering the pelvis so legs don't hyperextend.
  - **Full-Body IK**: Solves whole-body posture constraints (e.g., reaching for a doorknob, leaning on cover, climbing ladders) naturally across spine, shoulders, and hips.
- **Procedural Animation**: Code-driven motion (spring dampers, gait generators, spider/mech leg steppers, look-at head tracking) reacting dynamically to arbitrary terrain and physics.
- **Additive Animation**: Layers delta poses on top of a base pose (breathing, aiming offsets, hit-react flinches, fatigue) without replacing underlying locomotion.
- **Secondary Motion**: Overlapping delayed movement of capes, pouches, chains, antennae, and hair responding to character acceleration, which instantly adds weight and life.
- **Ragdoll** & **Physical Animation**: Full **Ragdoll** turns limbs into jointed rigid bodies on death/knockout; **Physical Animation** blends physics motors toward animated target poses so living characters stumble realistically when shoved, deflect limbs around doorways, and take directional bullet impacts.

---

## 2. Cloth, Hair, Faces & Believable Characters

- **Cloth Simulation**: Real-time Verlet/XPBD particle meshes or bone-chain proxies with backstop/collision capsules so coats and skirts flow with wind and stride without clipping through legs.
- **Hair / Groom** & **Strand Hair**: Stylized/mid-tier games use alpha hair cards with anisotropic flow maps; high-end characters use **Hair / Groom** **Strand Hair** (thousands of simulated/rendered curves with Marschner dual-lobe scattering). Budget LOD transitions from strands to cards at distance!
- **Facial Animation** & **Blend Shapes / Morph Targets**: Combine bone rigs (jaw, eyelids, tongue) with FACS-based **Blend Shapes / Morph Targets** (smiling, brow furrow, lip sync visemes) and wrinkle normal maps driven by morph weights.
- **Skin Shading**: Requires **Subsurface Scattering (SSS)** (warm red scatter at ears/nose/lips), dual-lobe specular (broad dry skin + tight oily T-zone pore micro-detail), and roughness variation to avoid plastic wax mannequins.
- **Eye Shading**: Never paint an eye onto one flat sphere. Layer a refractive glossy cornea bulge over a recessed iris (parallax-offset caustics), damp tear-line meniscus mesh, subtle sclera SSS, and a soft ambient-occlusion shadow band under the upper eyelid.

---

## 3. VFX & Particle Systems

- **Particle Systems** & **GPU Particles**: Simulate emitters on CPU when particles need gameplay physics callbacks or low counts; offload thousands of sparks, embers, rain, and leaves to **GPU Particles** using compute shaders and depth-buffer collision.
- **Niagara-style VFX**: Modular programmable particle pipelines where attributes (velocity, curl noise, color over life, mesh orientation, audio triggers, light emission) compose as data-driven stacks rather than fixed emitter templates.
- **Flipbook Textures**: Packed sprite sheets (e.g., 6×6 or 8×8 frames) playing pre-simulated explosions, fire curls, and splashes; pair with motion-vector flow blending between frames to keep slow-motion playback silky smooth.
- **Soft Particles**: Fade particle alpha smoothly as pixel depth approaches opaque scene depth (`depthFade`), eliminating ugly razor-sharp intersection lines where smoke or fire clips through floors and walls.
- **Smoke / Fire Simulation** & **Fluid Simulation**: Offline 3D Eulerian/FLIP sims baked into flipbooks, volumetric textures, or vertex animation textures (VAT) for low runtime cost, or real-time 2D/3D grid sims for interactive hero smoke/liquids.
- **Impact Effects**: Multi-layered moment on hit combining an instant bright flash (1-2 frames), fast directional sparks/splinters, lingering low-opacity smoke puff, surface-matched **Decals**, and brief point-light flash.
- **Screen-Space Effects**: Full-screen overlays tied to gameplay states (raindrops trickling on visor, frost creeping at edges, speed lines, blood vignette, underwater distortion). Keep edges clear of critical HUD indicators.

---

## 4. Physics & Destruction

- **Rigid Body Physics**: Dynamic solid bodies with mass, inertia tensors, friction, restitution, and collision shapes (prefer compound primitives like boxes, spheres, capsules, and convex hulls over expensive triangle meshes for dynamic movers). Use fixed timesteps (e.g., 60 Hz with sub-stepping + visual transform interpolation) to prevent tunneling and frame-rate-dependent jumps.
- **Soft Body**: Deformable spring-mass or FEM meshes (jelly, tires, cushions, inflatable props, organic impacts).
- **Vehicle Physics**: Raycast or swept-cylinder suspension springs + Pacejka-style tire slip/grip curves (longitudinal acceleration/braking vs lateral cornering friction) + engine torque curve + anti-roll bars + center-of-mass lowering so cars feel planted and driftable rather than flipping like cardboard boxes.
- **Destruction**, **Fracture**, & **Debris**:
  - Pre-fracture breakable props/walls using Voronoi or Boolean **Fracture** chunks swapped cleanly upon impact threshold.
  - Apply outward radial impulse + angular velocity scaled by damage direction.
  - Pool, sleep, shrink, or fade small **Debris** aggressively and drop tiny chunks from colliding with the player controller so rubble never snags movement or tanks CPU physics.
