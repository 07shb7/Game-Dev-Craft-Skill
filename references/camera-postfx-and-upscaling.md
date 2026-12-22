# Post-Processing, Camera, Anti-Aliasing & Upscaling

How raw linear HDR radiance is exposed, mapped to display gamut, framed through realistic camera optics, and reconstructed cleanly without jagged edges or temporal ghosting.

---

## 1. HDR Pipeline, Exposure & Tone Mapping

Always light and shade in **linear HDR** before converting to display sRGB at the end of the pipeline:

- **HDR Rendering**: Stores framebuffers in floating-point formats (`RGBA16F` / `R11G11B10F`) so bright light sources, specular highlights, and sky luminance exceed `1.0` without premature clipping.
- **EV100 Exposure**: Standard photographic exposure scale tied to physical lighting (`EV100 = log2(N^2 / t) - log2(ISO / 100)`). Sunny outdoors sits around `EV 13–15`; overcast `EV 10–12`; bright interiors `EV 5–8`; night `EV -2 to +2`.
- **Auto-Exposure / Eye Adaptation**: Computes a luminance histogram each frame to smoothly brighten dark rooms and darken bright exteriors. *Rule*: Clamp min/max EV limits so night scenes don't auto-expose to look like bright gray daytime, and keep transition speeds natural (faster brightening than dark adaptation).
- **Local Exposure**: Applies local contrast preservation (subtle bilateral/pyramid tone adjustments) so both sunlit exteriors visible through windows and dim interior rooms stay readable simultaneously without crushed blacks or clipped skies.
- **Tone Mapping**: Compresses unbounded HDR values into display range (`0..1` SDR or HDR10/PQ) with pleasing highlight roll-off:
  - **Filmic Tone Curve**: S-shaped contrast curve with crisp blacks and gentle highlight shoulder (better than naive Reinhard, which washes out mids).
  - **ACES** (Academy Color Encoding System): Cinema-standard wide-gamut transform with rich contrast and natural desaturation of ultra-bright highlights; note that intense saturated blues/reds can hue-shift ("notorious six" shift toward cyan/yellow).
  - **AgX**: Modern filmic display transform engineered to desaturate extreme emissives/neon gracefully *without* ACES's harsh hue skews, making it a strong default for vibrant stylized or neon-heavy games.
- **White Balance**: Adjusts temperature (blue↔amber) and tint (green↔magenta) before creative grading to neutralize or stylize the dominant light source.
- **Color Grading** & **LUTs** (Look-Up Tables): Creative lift/gamma/gain, hue/saturation curves, and 3D texture **LUTs** (e.g., 32³ log-encoded) to lock a unified cinematic mood across scenes.

---

## 2. Physical Camera & Optical Effects

Ground the player's viewport with intentional camera optics, using subtle restraint for gameplay cameras and stronger styling for cinematics:

- **Physical Camera (Aperture, Shutter, ISO)**:
  - **Aperture (f-stop)**: Lower f-numbers (`f/1.4–f/2.8`) widen shallow depth of field and let in more light; higher (`f/8–f/16`) keeps landscapes sharp.
  - **Shutter Speed**: Controls exposure and **Motion Blur** streak length (180° cinema shutter rule = `1 / (2 × FPS)`).
  - **ISO**: Sensor sensitivity gain (pairs with subtle **Film Grain** in dark scenes).
- **Cine Camera** & **Focal Length / Sensor Size**: Sensor width + focal length determine field of view and perspective compression. Wide lenses (`18–28mm`) exaggerate speed and spatial scale; standard (`35–50mm`) feel natural; telephoto (`85–135mm`) compress backgrounds for dramatic character portraits and cutscenes.
- **Camera Shake**: Procedural Perlin/trauma-based translational + rotational impulses (keep trauma squared `shake = trauma^2` for snappy peaks and smooth settle; always provide an accessibility toggle/slider).

### Post-Processing Stack (Order Matters)
Apply effects in physically logical order: *HDR scene → Motion Blur / DoF → Bloom / Lens Flares → Exposure & Tone Mapping → Color Grading / LUT → Vignette / Grain / Chromatic Aberration / Sharpening → UI overlay*.

- **Bloom**: Simulates optical light scatter off bright HDR pixels (thresholded soft mip-pyramid convolution, e.g., Dual Kawase / Jiménez 13-tap). Never bloom mid-tones into milky fog; bloom only true HDR energy.
- **Lens Flare** & **Anamorphic Flare**: Internal glass ghosting artifacts and horizontal cyan/amber streaks from intense lights (sun, headlights, plasma). Keep subtle during gameplay so flares never blind HUD readability.
- **Depth of Field (DoF)** & **Bokeh**: Blurs foreground/background outside the focal plane according to Circle of Confusion (CoC); shaped aperture blades turn point lights into cinematic circular/hexagonal **Bokeh** disks.
- **Motion Blur** & **Per-Object Motion Blur**: Blurs moving pixels along screen-space velocity vectors to smooth 30–60 FPS motion. **Per-Object Motion Blur** blurs fast-swinging limbs, wheels, and blades independently of camera rotation; always offer a user toggle.
- **Chromatic Aberration**: Slight RGB lateral color fringing near frame edges (or pulsed briefly on damage/concussion). Overuse degrades text and sharpness.
- **Vignette**: Subtle darkening at screen corners to draw the eye toward center composition (or pulsed for stealth/low-health feedback).
- **Film Grain**: High-frequency animated luminance noise that breaks up 8-bit color banding in dark gradients and adds tactile texture.
- **Lens Distortion**: Mild barrel/pincushion warp for ultra-wide lenses, helmet visors, or security cameras.
- **Sharpening**: Edge-aware contrast adaptive sharpening (CAS) run *after* TAA or upscaling to recover crisp texture micro-detail without ringing halos.

---

## 3. Anti-Aliasing & Temporal Upscaling

Modern deferred/PBR pipelines suffer from both geometric jagged edges and sub-pixel shader/specular shimmer.

### Spatial Anti-Aliasing
- **MSAA** (Multisample AA): Hardware subpixel edge sampling. Ultra-sharp on forward-rendered geometry (great for VR and stylized forward games), but high bandwidth in deferred pipelines and does not fix interior shader aliasing alone.
- **FXAA** (Fast Approximate AA): Single-pass luma edge blur. Tiny cost (~0.2 ms), blurs fine text/textures; useful fallback for ultra-low-spec or lightweight browser targets.
- **SMAA** (Subpixel Morphological AA): Pattern-matching edge reconstruction with far better sharpness than FXAA; solid lightweight spatial choice.

### Temporal Foundation
Modern AA and upscalers share three mandatory engine inputs:
1. **Jitter**: Sub-pixel camera projection matrix offsets each frame (Halton / R2 sequence) so samples cover different sub-pixel positions across time.
2. **Motion Vectors**: Per-pixel 2D screen-space velocity buffer covering *both* camera movement and dynamic vertex motion (skinned meshes, foliage wind, scrolling conveyors). Missing motion vectors cause severe smearing/ghosting.
3. **Temporal Reprojection**: Looks up the previous frame's accumulated color using **Motion Vectors**, rejects stale disoccluded history via neighborhood color clamping (YCoCg variance clipping), and blends current jittered samples.

### Temporal AA & Super-Resolution Stack
- **TAA (Temporal Anti-Aliasing)**: Accumulates jittered samples over time to eliminate geometric *and* specular/shader aliasing cleanly. Requires careful reactive masks (for water/particles/UI without motion vectors) and subtle post **Sharpening**.
- **TSR (Temporal Super Resolution)**: Engine-native high-quality temporal upscaler reconstructing native-like detail from lower internal render resolutions across all GPU vendors.
- **DLSS** (NVIDIA Deep Learning Super Sampling), **FSR** (AMD FidelityFX Super Resolution), & **XeSS** (Intel Xe Super Sampling): AI/spatiotemporal upscalers rendering the 3D scene at 50%-77% resolution and reconstructing sharp target output, routinely delivering 30%-80% performance gains with equal or cleaner image stability than native TAA.
- **Dynamic Resolution**: Continuously scales internal render resolution per frame based on recent GPU frame time to lock a steady 60/120 FPS through sudden VFX spikes without dropping frames.
- **Frame Generation**: Synthesizes intermediate frames using optical flow + motion vectors + depth to boost visual smoothness (e.g., 60 → 120 FPS). *Important caveat*: Never rely on Frame Generation to mask a low base framerate (< 50–60 FPS) because it adds input latency and introduces UI/fast-motion artifacts; always pair with low-latency input pacing.
