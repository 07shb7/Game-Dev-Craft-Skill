# Game Feel & Audio Engineering

Why two games with identical rules can feel either unforgettable or stiff and lifeless. **Game Feel** governs kinesthetics and player feedback; **Audio** grounds space, materials, impact, and emotional pacing.

---

## 1. Game Feel (Controls, Timing & Juice)

### Forgiving, Responsive Controls
Players judge responsiveness within the first 5 seconds of touching a stick or keyboard.

- **Responsive Controls**: Minimize input-to-photon latency; sample input every frame before movement integration; avoid sluggish startup inertia unless intentionally designing heavy tank/vehicle weight. Prefer snappy acceleration curves and faster deceleration/turnaround than startup.
- **Coyote Time**: Grace window (`80–120 ms`) after walking off a ledge where pressing Jump still executes a ground jump instead of dropping the player into a pit.
- **Input Buffering**: Stores a player's button press (`100–150 ms`) *before* landing or before a prior action finishes, executing it on the very first legal frame so controls never feel like they "ate" an input.
- **Animation Canceling**: Lets players interrupt non-critical recovery frames (or wind-up frames for dodge/parry) with movement or defensive actions, separating responsive action games from frustrating sluggish ones.

### Kinetic Principles & Impact Feedback
- **Hit Stop** (Freeze Frames): Pauses attacker + target animation/physics (or slows time to ~5%) for `30–90 ms` on heavy melee impacts, crits, or parries. Sells visceral force far better than larger damage numbers. (Keep camera/UI smooth or subtly vibrating during hit stop.)
- **Screen Shake**: Short directional punch on impacts + decaying multi-frequency rumble for explosions. Couple direction to hit vector, use trauma² falloff, cap amplitude, and expose an accessibility intensity slider.
- **Anticipation** & **Follow-Through**: Classic animation arcs applied to gameplay: brief readable wind-up (**Anticipation**) telegraphs enemy attacks and builds tension before release; overshoot and settle (**Follow-Through**) sell momentum after a swing, dash, or landing.
- **Squash & Stretch**: Subtle volume-preserving scale deformation on jump launch (vertical stretch), landing impact (vertical squash), or hit recoil; essential in stylized 2D/3D and useful as subtle micro-polish in realistic UI/props.
- **Easing Curves**: Never interpolate gameplay motion, UI pops, doors, or recoil linearly. Use ease-out curves for snappy responses (`1 - (1-t)^3`), ease-in-out for smooth camera pans, and spring/overshoot curves for bouncy pickups and buttons.
- **Juice**: Layered, non-essential micro-feedback reinforcing every player action (muzzle flash, shell casings, hit flash, damage numbers, dust puff on footstep/land, UI counter tick, pitch-climbing combo chimes). *Rule*: Juice must heighten clarity and never obscure enemy telegraphs or hitboxes.
- **Haptics / Rumble**: Sync controller dual-motor rumble or adaptive triggers to transient impact curves (sharp high-frequency tick for UI/footsteps/reloads, deep low-frequency thump for explosions/collisions).

### Camera Feel
- **Camera Lag / Smoothing**: Follow the player via frame-rate-independent exponential damping (`1 - exp(-lambda * dt)`) or critically damped springs rather than rigid parent attachment, absorbing micro-jitter while keeping tight control.
- **Camera Look-Ahead**: Smoothly shifts framing forward along velocity, facing direction, or cursor/aim vector so players always see incoming hazards and platforms with extra screen space ahead.

---

## 2. Spatial, Procedural & Dynamic Audio

Sound carries 50% of perceived game polish and spatial awareness; players hear enemies behind them before seeing them.

### 3D Positioning & Acoustics
- **Spatial Audio**: Attenuates volume by distance (inverse-square or custom rolloff curves), pans across stereo/surround speakers, and applies high-frequency air absorption at long range.
- **HRTF** (Head-Related Transfer Function): Filters audio using ear/head pinna acoustics so headphone players perceive front/back and above/below elevation accurately, not just left/right panning.
- **Ambisonics**: Spherical 3D soundfield representation (e.g., 1st/3rd-order ambisonics) ideal for rotating 360° **Ambient Soundscapes** (forest wind, rain on roof, distant traffic) smoothly as the camera turns.
- **Occlusion / Obstruction**:
  - **Occlusion**: Sound source is fully behind a wall/door; attenuate volume and apply a low-pass filter (muffled bass bleeds through while highs are blocked).
  - **Obstruction**: Direct line of sight is blocked by a pillar/crate, but sound reflects around it into the room; filter the *direct* path while preserving wet **Reverb** reflections.
  - Perform lightweight raycasts / audio portal propagation rather than per-frame full acoustics when on tight CPU budgets.
- **Reverb Zones** & **Convolution Reverb**:
  - **Reverb Zones**: Trigger volumes smoothly crossfading room acoustic presets (small tiled bathroom, wooden tavern, stone cathedral, open valley) based on listener and source positions.
  - **Convolution Reverb**: Convolves live game audio with recorded real-world Impulse Responses (IRs) for unmistakable hyper-real spaces (use algorithmic reverb on mobile/web for CPU savings).
- **Doppler Effect**: Shifts pitch upward as fast sources (missiles, race cars, flying debris) approach the listener and downward as they pass. Keep clamping limits so fast camera teleports don't trigger shrill pitch spikes.

### Grounded Sound Design & Mix Architecture
- **Footstep Surface Detection**: Queries physics material / terrain splat weight beneath each foot during animation foot-plant notifies to trigger surface-matched samples (gravel, wet puddle, wood plank, metal grate, snow) with subtle pitch (`±5–8%`), volume, and sample-pool randomization to kill "machine-gun" repetition.
- **Ambient Soundscapes**: Layer a low-level continuous bed (wind/room tone) with randomized spatial one-shots (creaking timber, distant birds, dripping pipes, hum of fluorescent lights) so worlds feel inhabited even when standing still.
- **Procedural Audio**: Synthesizes sound dynamically from physical parameters (engine RPM/load, wind whistling with velocity, sliding friction, weapon fire pitch scaling with ammo remaining), eliminating repetitive loops and shrinking memory footprints.
- **Adaptive Music**: Reacts seamlessly to gameplay state using horizontal re-sequencing (transitioning cleanly on musical bar/beat boundaries via stingers) and vertical remixing (muting/unmuting synchronized stems like percussion, brass, synth tension as combat escalates or stealth breaks).
- **Dynamic Mixing**: Real-time bus hierarchy (Dialogue > Critical Combat/Cues > Player SFX > Ambient > Music) with sidechain ducking, HDR loudness prioritization, and voice-count limiting so explosions never clip or bury dialogue and stealth footsteps stay audible in quiet rooms.
