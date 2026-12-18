# A vocabulary of game development terms to feed an AI agent

Notes from 2026-12-18. Two X posts by @ziwenxu_ give long lists of the terms
that make a game feel and look good. The idea behind them: a model can only be
prompted with what you know to name, so the names go into the prompt. The lists
below are the posts' own text, with headings only reformatted; nothing was
added to them.

- List 1, game feel to production quality (fun, interface, performance,
  light, camera, nature, audio), 2026-12-05:
  https://x.com/ziwenxu_/status/2129076297951322265
- List 2, lighting to performance (shadows, reflections, ray tracing,
  materials, atmosphere, nature, animation, VFX, audio, world building),
  2026-12-13:
  https://x.com/ziwenxu_/status/2132028116604178724

## How to use them

This section is my advice, not the posts'.

- Pick the terms that fit the game and put them into a brief for the agent or
  the models, one area at a time, with the picture or number that shows what is
  wrong today. The whole list in one prompt is too long to be of use.
- Treat every term as a question to answer, not as a to-do: "skip" and "not at
  this frame budget" are valid answers.
- The cost of any technique here is unknown until it is benched on the target
  machine.

## A skill to go with them

z-stack, a Claude Code plugin (MIT licence, created 2026-11-16, checked
2026-12-18): https://github.com/duolahypercho/z-stack

- `/z-stack:game-cinematic`: an engine-agnostic lookdev and cinematography
  pass that first analyses the whole game and sorts each technique into needed,
  tune existing or skip, while keeping the frame rate (the part that matches
  these lists).
- `/z-stack:car`: builds a Blender vehicle from a reference image.
- `/z-stack:ambitious`: pushes a small goal into larger, verified steps.
- `/z-stack:evidence`: before and after screenshots of a change.

The plugin is a month old (63 stars when checked); read a skill before
running it, as with any code from the net.

## List 1: game feel to production quality (2026-12-05)

### 1. Game feel

- Coyote time
- Jump buffering
- Input buffering
- Hitstop
- Impact frame
- Screen shake / trauma
- Camera lead / look-ahead
- Camera damping / smoothing
- Acceleration curves
- Deceleration / friction curves
- Air control
- Variable jump height
- Apex hang / gravity modulation
- Fast fall
- Corner correction
- Ledge forgiveness
- Step-up / step offset
- Slope handling
- Animation cancelling
- Animation principles (anticipation, follow-through, overshoot)
- Squash and stretch
- Easing curves
- Root motion
- Motion matching
- Inverse kinematics (IK) / foot planting
- Procedural animation
- Ragdoll / active ragdoll
- Juice
- Feedback layering (sound + visual + haptic)
- Haptics / rumble
- Adaptive triggers
- Aim assist / magnetism
- Input dead zones / response curves
- Turn rate / sensitivity curves
- Readability / telegraphing
- Weight / heft
- Momentum preservation

### 1. Fun and motivation

- Core loop
- Meta loop
- Flow
- Emergence
- Systemic design
- Affordance
- Signifiers
- Discoverability / secrets
- Variable reward
- Intrinsic vs extrinsic motivation
- Mastery curve
- Difficulty curve / pacing
- Rubber-banding (difficulty)
- Risk vs reward
- Meaningful choice
- Player agency
- Player expression
- Sandbox / toybox
- Environmental storytelling
- Ambient life
- Points of interest density
- Weenies / landmarks (navigation magnets)
- Golden path
- Breadcrumbing

### 1. -Onboarding / first-time user experience (FTUE)

- Teach by doing
- Diegetic UI
- Social presence
- Collections / completionism
- Daily rhythm / day-night routines
- Photo mode
- Replayability

### 1. Responsiveness

- Perceived latency
- Optimistic UI
- Graceful degradation
- Progressive enhancement
- Skeleton screens / placeholders
- Instant feedback
- Debounce / throttle
- Prefetching
- Loading masking (corridors, elevators, fades)

### 1. Interface

- Progressive disclosure
- Information scent
- Visual hierarchy
- Gestalt principles
- Fitts's law
- Hick's law
- Recognition over recall
- Consistency / standards
- Mental model
- Wayfinding
- Minimap / compass
- Waypoints / markers
- Contextual prompts
- Focus states / controller navigation
- Readable text at distance (legibility)
- Safe area / overscan
- Accessibility (remapping, subtitles, colour-blind modes, motion comfort)
- Localization

### 1. Responsiveness and multiplayer

- Client-side prediction
- Server reconciliation
- Rubber-banding (network)
- Entity interpolation
- Extrapolation / dead reckoning
- Lag compensation / rewind
- Rollback netcode
- Authoritative server
- Tick rate
- Snapshot compression / delta encoding
- Interest management / relevancy
- Jitter buffer
- Clock synchronization
- Input-to-photon latency
- Bandwidth budget
- Cheat resistance
- Systems correctness
- Liveness
- Deadlock freedom
- Livelock
- Starvation
- Race conditions
- Linearizability
- Serializability
- Eventual consistency
- Idempotency
- Atomicity
- Determinism
- Fixed timestep
- Floating-point determinism
- Large-world coordinates / origin rebasing
- Invariants
- Vacuously true
- Fuzzing
- Property-based testing
- Golden / snapshot tests
- Regression gates

### 1. Performance

- Frame budget
- Frame pacing
- Percentile frame times (p99 / 1 % lows)
- Hitches / stutter
- CPU-bound vs GPU-bound
- Bandwidth-bound / fill-rate-bound
- Draw calls
- State changes
- Instancing / batching
- GPU-driven rendering
- Indirect draws
- LOD (level of detail)
- HLOD
- Impostors
- Culling (frustum, occlusion, distance, small-object)
- Hierarchical Z-buffer (HZB)
- Streaming
- Asset compression (texture, mesh)
- Shader precompilation / pipeline cache
- Shader permutations
- Register pressure / occupancy
- Async compute
- Time slicing / amortization
- Job system / multithreading
- Data-oriented design / cache locality
- Memory pools / allocation-free frames
- Dynamic resolution / upscaling

### 1. Variable rate shading (VRS)

- Profiling / GPU timers
- Overdraw
- Thermal throttling

### 1. Light

- PBR (physically based rendering)
- Linear colour space
- HDR rendering
- Global illumination (GI)
- Multi-bounce GI
- Path tracing
- Ray tracing (hardware ray queries)
- BVH / BLAS / TLAS
- Radiance cache / irradiance cache
- DDGI (dynamic diffuse GI probes)
- Surfels
- Voxel GI
- Screen-space GI (SSGI)
- ReSTIR (DI / GI)
- Importance sampling
- Next-event estimation
- Russian roulette
- Light probes / reflection probes
- Image-based lighting (IBL)
- Area lights
- Photometric lights / IES profiles
- Light clustering / tiled lighting
- Emissive surfaces
- Caustics
- Physically based sun and sky intensity

### 1. Shadows and darkness

- Shadow maps
- Cascaded shadow maps
- Virtual shadow maps
- Ray-traced shadows
- PCF / PCSS soft shadows
- Contact shadows
- Shadow bias / acne / peter-panning
- Ambient occlusion (SSAO / GTAO / RTAO)
- Specular occlusion
- Bent normals
- Capsule shadows (characters)

### 1. Materials and surfaces

- BRDF
- GGX / microfacet model
- Multi-scatter / energy compensation
- Clear coat
- Sheen
- Anisotropy
- Subsurface scattering (SSS)
- Translucency / transmission
- Thin-film interference
- Fresnel
- Roughness / metalness workflow
- Normal mapping
- Parallax occlusion mapping (POM)
- Displacement / tessellation
- Detail maps
- Triplanar mapping
- Texture bombing / anti-tiling
- Decals
- Weathering / wear masks
- Wetness / puddles
- Snow / dust accumulation
- Texel density
- Virtual texturing
- Scanned / photogrammetry materials
- Material layering / blending

### 1. Reflections

- Screen-space reflections (SSR)
- Ray-traced reflections
- Planar reflections
- Reflection probes / box projection
- Glossy reflections
- Hybrid reflections (screen-space + ray traced + probe fallback)

### 1. Sky, air and water

- Physically based sky / atmospheric scattering
- Aerial perspective
- Volumetric fog / froxels
- God rays / light shafts
- Volumetric clouds
- Participating media
- Height fog
- Rain / rain streaks / splashes
- FFT ocean
- Foam / whitecaps
- Shoreline wetness
- Underwater scattering / absorption
- Refraction

### 1. Camera

- Tone mapping (ACES / AgX)
- Exposure / eye adaptation
- Colour grading / LUT
- White balance
- Physical camera (aperture, shutter, ISO)
- Depth of field / bokeh
- Motion blur
- Bloom / glare
- Lens flare
- Chromatic aberration
- Vignetting
- Film grain / sensor noise
- Lens distortion
- Halation
- Image stability
- TAA (temporal anti-aliasing)
- TAAU / temporal upscaling
- MSAA / FXAA / SMAA
- Ghosting
- Disocclusion
- Motion vectors
- Denoising (SVGF / a-trous)
- Specular aliasing
- Mip mapping
- Anisotropic filtering
- Temporal stability / flicker
- Blue noise / dithering

### 1. Geometry and detail

- Virtualized geometry / meshlets
- Mesh shaders
- Alpha to coverage
- Alpha testing vs alpha blending
- Order-independent transparency
- Hair and fur strands
- Cloth simulation
- Skinning / blend shapes
- Silhouette detail
- Bevelled edges / edge wear

### 1. Nature

- Foliage translucency
- Wind animation (trunk, branch, leaf)
- Grass blades
- Procedural scattering
- Biome / ecotope rules
- Tree growth models (space colonization, L-systems)
- Leaf litter
- Terrain blending (objects into ground)
- Erosion / hydrology

### 1. Audio

- Spatial audio / HRTF
- Occlusion / obstruction
- Reverb zones / convolution reverb
- Doppler effect
- Ambience beds
- Randomized variation (pitch, volume)
- Audio LOD
- Adaptive / dynamic music
- Sound priority / voice limiting

### 1. Production and quality

- Kill switches / feature flags
- A/B captures
- Blind review
- Reference matching (photo targets)
- Look development
- Telemetry / heatmaps
- Playtesting
- Crash reporting
- Bisecting regressions
- Visual regression testing

## List 2: lighting to performance (2026-12-13)

### 2. Lighting

- Global Illumination (GI)
- Real-time GI
- Baked GI
- Lightmaps
- Light Probes
- Irradiance Volumes
- DDGI (Dynamic Diffuse Global Illumination)
- Radiance Cache
- Surfel GI
- Voxel GI (VXGI)
- Screen-Space GI (SSGI)
- Lumen-style Hybrid GI
- Multi-Bounce Indirect Light
- Color Bleeding
- Sky Light
- Skylight Occlusion
- Bent Normals
- Spherical Harmonics (SH) Lighting
- Image-Based Lighting (IBL)
- HDRI Environment Lighting
- Physical Sun & Sky
- Directional Light
- Point / Spot / Rect / Area Lights
- LTC Area Lights
- IES Light Profiles
- Light Functions / Gobos / Cookies
- Emissive Lighting
- Practical Lights
- Motivated Lighting
- Three-Point Lighting
- Rim Light
- Bounce Card / Fill Light
- Light Portals
- Clustered Forward / Deferred Lighting
- Tiled Lighting
- Many-Light Sampling
- ReSTIR
- MegaLights-style Stochastic Lighting
- Light Leaking Prevention
- Physically Based Light Units (Lux, Lumens, Candela)
- Kelvin Color Temperature
- Time-of-Day Lighting

### 2. Shadows & Occlusion

- Shadow Maps
- Cascaded Shadow Maps (CSM)
- Cascade Blending
- Virtual Shadow Maps
- PCF Soft Shadows
- PCSS (Percentage-Closer Soft Shadows)
- Contact Shadows
- Screen-Space Shadows
- Distance Field Shadows
- Capsule Shadows
- Ray-Traced Shadows
- Cloud Shadows
- Shadow Bias / Slope Bias
- Ambient Occlusion (AO)
- SSAO
- HBAO+
- GTAO
- Ray-Traced AO (RTAO)
- Distance Field AO
- Baked AO
- Specular Occlusion
- Micro-Shadowing
- Horizon-Based Occlusion

### 2. Reflections

- Screen-Space Reflections (SSR)
- Hi-Z SSR
- Reflection Probes
- Reflection Captures
- Box-Projected / Parallax-Corrected Cubemaps
- Planar Reflections
- Ray-Traced Reflections
- Hybrid Reflections (SSR + RT Fallback)
- Stochastic SSR
- Glossy Reflections
- Fresnel
- Specular Highlights
- Specular Anti-Aliasing

### 2. Ray Tracing & Path Tracing

- Hardware Ray Tracing
- Ray Queries / Inline Ray Tracing
- BVH (Bounding Volume Hierarchy)
- TLAS / BLAS
- RT Global Illumination (RTGI)
- RT Reflections
- RT Shadows
- RT Translucency
- RT Caustics
- Path Tracing
- Denoising
- SVGF / Temporal Denoiser
- NRD-style Denoising
- Importance Sampling
- Blue Noise Sampling

### 2. Materials & Surfaces

- PBR (Physically Based Rendering)
- Metallic / Roughness Workflow
- Albedo / Base Color
- Normal Maps
- Detail Normal Maps
- Roughness Maps
- Height Maps
- Parallax Occlusion Mapping (POM)
- Displacement
- Tessellation
- Micro-Displacement
- Triplanar Mapping
- Layered Materials
- Material Blending
- Vertex Color Blending
- Height-Based Blending
- Clear Coat
- Anisotropy
- Sheen
- Thin-Film Iridescence
- Subsurface Scattering (SSS)
- Screen-Space Subsurface Scattering
- Translucency
- Two-Sided Foliage Shading
- Transmission
- Multi-Scatter Energy Compensation
- GGX / Microfacet BRDF
- Detail Textures
- Texture Atlases
- Trim Sheets
- Tileable Textures
- Texture Bombing / Anti-Tiling
- Stochastic Texturing
- Decals
- Deferred Decals
- Mesh Decals
- Wear & Tear / Edge Wear
- Weathering
- Grime / Dirt Masks
- Curvature Maps
- Wetness / Rain Puddles
- Snow Accumulation
- Moss / Age Layers
- Procedural Materials

### 2. Geometry & Detail

- Level of Detail (LOD)
- HLOD (Hierarchical LOD)
- Virtual Geometry (Nanite-style)
- Meshlets / Cluster Culling
- GPU-Driven Rendering
- Indirect Draw
- Instancing
- Hierarchical Instanced Meshes
- Impostors
- Octahedral Impostors
- Billboards
- Mesh Simplification
- Bevel / Chamfer Edges
- Weighted Normals
- Smoothing Groups
- Silhouette Detail
- Kitbashing
- Modular Assets
- Frustum Culling
- Occlusion Culling
- Hi-Z Occlusion
- Distance Culling
- Streaming
- Virtual Texturing
- Runtime Virtual Texturing
- Mipmapping
- Texture Streaming

### 2. Atmosphere & Sky

- Physical Sky Atmosphere
- Rayleigh Scattering
- Mie Scattering
- Aerial Perspective
- Height Fog
- Exponential Height Fog
- Volumetric Fog
- Froxel Fog
- God Rays / Light Shafts
- Crepuscular Rays
- Volumetric Clouds
- Cloud Shadows
- Sky Dome
- Star Field / Night Sky
- Moonlight
- Weather System
- Rain / Snow Particles
- Wind System
- Dust / Haze
- Heat Shimmer

### 2. Water

- FFT Ocean
- Gerstner Waves
- Water Caustics
- Underwater Fog
- Refraction
- Foam
- Shoreline Waves
- Flow Maps
- Depth-Based Water Color
- Water Reflections
- Wet Surfaces
- Ripples

### 2. Foliage & Nature

- Foliage Wind Animation
- Vertex Wind
- Pivot Painter
- Grass Instancing
- Grass Interaction
- Tree Impostors
- Foliage Translucency
- Leaf Backlighting
- Alpha-to-Coverage
- Dithered LOD Transition
- Procedural Scattering
- Biome Rules
- Ground Cover
- Rocks & Debris Scattering
- Terrain Blending
- Landscape Layers

### 2. Post-Processing & Camera

- HDR Rendering
- Tone Mapping
- ACES
- Filmic Tone Curve
- AgX
- Color Grading
- LUTs
- Auto-Exposure / Eye Adaptation
- EV100 Exposure
- Local Exposure
- Bloom
- Lens Flare
- Anamorphic Flare
- Depth of Field (DoF)
- Bokeh
- Motion Blur
- Per-Object Motion Blur
- Chromatic Aberration
- Vignette
- Film Grain
- Lens Distortion
- Sharpening
- Physical Camera (Aperture, Shutter, ISO)
- Cine Camera
- Focal Length / Sensor Size
- Camera Shake
- White Balance

### 2. Anti-Aliasing & Upscaling

- TAA (Temporal Anti-Aliasing)
- TSR (Temporal Super Resolution)
- DLSS
- FSR
- XeSS
- MSAA
- FXAA
- SMAA
- Temporal Reprojection
- Jitter
- Motion Vectors
- Dynamic Resolution
- Frame Generation

### 2. Animation & Characters

- Skeletal Animation
- Control Rig
- IK (Inverse Kinematics)
- Full-Body IK
- Foot IK / Foot Placement
- Motion Matching
- Animation Blending
- Blend Spaces
- State Machines
- Root Motion
- Motion Warping
- Procedural Animation
- Additive Animation
- Ragdoll
- Physical Animation
- Cloth Simulation
- Hair / Groom
- Strand Hair
- Facial Animation
- Blend Shapes / Morph Targets
- Eye Shading
- Skin Shading
- Secondary Motion
- Retargeting

### 2. VFX & Physics

- Particle Systems
- GPU Particles
- Niagara-style VFX
- Flipbook Textures
- Soft Particles
- Fluid Simulation
- Smoke / Fire Simulation
- Destruction
- Fracture
- Rigid Body Physics
- Vehicle Physics
- Soft Body
- Debris
- Impact Effects
- Screen-Space Effects

### 2. Game Feel

- Hit Stop
- Screen Shake
- Camera Lag / Smoothing
- Camera Look-Ahead
- Coyote Time
- Input Buffering
- Animation Canceling
- Juice
- Haptics / Rumble
- Responsive Controls
- Easing Curves
- Squash & Stretch
- Anticipation
- Follow-Through

### 2. Audio

- Spatial Audio
- HRTF
- Occlusion / Obstruction
- Reverb Zones
- Convolution Reverb
- Ambisonics
- Procedural Audio
- Adaptive Music
- Dynamic Mixing
- Footstep Surface Detection
- Doppler Effect
- Ambient Soundscapes

### 2. World Building

- World Partition / Streaming
- Open World Streaming
- Procedural Content Generation (PCG)
- Data Layers
- Level Instances
- Landscape Sculpting
- Spline Tools
- Road Generation
- Set Dressing
- Environmental Storytelling
- Composition
- Leading Lines
- Value Hierarchy
- Color Scripting
- Silhouette Readability
- Scale Reference
- Clutter / Props

### 2. Performance

- Frame Budget
- GPU Profiling
- Draw Call Batching
- Async Compute
- Shader Caching
- PSO Precaching
- Variable Rate Shading
- Overdraw Reduction
- Memory Streaming
- Bindless Rendering
- Render Graph

