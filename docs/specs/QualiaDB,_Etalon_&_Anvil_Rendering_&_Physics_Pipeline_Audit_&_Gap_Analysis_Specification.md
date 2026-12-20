# **QualiaDB, Etalon & Anvil Rendering & Physics Pipeline Audit & Gap Analysis Specification**

Codebase Inspection Protocol, Legacy-CG Anti-Pattern Detection, and Remediation Matrix for Compute-Driven Cohort Physics, Spectral .emf Transport, and .hmc Streaming

* Author / Steward: Timothy Charles Holborn (Web Civics)  
* Date: December 2026  
* Status: Normative Engineering Audit & Gap-Analysis Specification (v1.3 — Aligned with Nomenclature & Lexicon v1.9: Correlated Wind Multi-Physics & Hierarchical "Puppeteer" Instructive Direction)  
* Target Repositories & Runtimes: etalon (wgpu/WGSL compute & wave-field fork), anvil (hardware capability, attestation & routing), qualiadb (.q42 nquins, logic & verify-graph), qualia-poiesis (Biosphere & Techne Characterized Forms), Poet (human-first authoring & assistive supports), and Synth (agent-assisted synthesis)  
* License Notice: Copyright (c) 2026 Timothy Charles Holborn. Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0), aligned with mediaprophet/license finite-recoupment commercial licensing (free for natural persons). All implementations must preserve human agency, human dignity, and international human rights instruments.

# **1\. Purpose: Why General Game-Engine Rendering Pipelines Fail QualiaDB Synthesis**

Traditional Computer Graphics (CG) engines and stock wgpu scene renderers were designed around 1990s–2010s hardware constraints: scarce arithmetic compute paired with static asset pipelines. Consequently, general game engines rely on memory-heavy perceptual illusions:

* Baking surface appearance into 8-bit HEX / sRGB albedo textures (Rgba8UnormSrgb) instead of modeling electromagnetic wave-matter interaction (.emf). Crucially, legacy PBR and game shaders violate conservation of energy by discarding the absorbed fraction of incident light (α(λ) \= 1 − ρ(λ) − τ(λ)), leaving a black car or black water container at the exact same static temperature as a white one.  
* Streaming gigabytes of blind triangle vertex buffers (.glb / .obj) that suffer ontological amnesia once uploaded to VRAM—forgetting what a branch of 15–25 mm diameter, a bird's primary flight-feather tract, a muscle belly, or a load-bearing bridge member actually is.  
* Faking natural motion (such as wind in foliage) via arbitrary vertex-shader sine waves, baked Vertex Animation Textures (VATs), or 4-slot rigid pivot textures completely detached from fluid pressure troughs, structural mechanics, and .qac acoustics.

Modern consumer hardware (from workstation/laptop GPUs such as RTX-class silicon and integrated NPUs down to modern mobile chipsets routed via Anvil) exhibits the inverse capability profile: devices are rich in parallel ALU/compute throughput and constrained primarily by VRAM capacity and PCIe/memory bus bandwidth. Evaluating compact mathematical, allometric, and constitutive physical formulas directly on GPU compute shaders over semantically addressable cohorts is both higher-fidelity and substantially lighter on memory than pre-baked polygon pipelines.

## **Architectural Identity & Terminology Standards**

In alignment with Lexicon v1.6, this specification strictly enforces:

* Human-Centric Systems: All interfaces, authoring tools, and telemetry must prioritize human comprehension, physiological safety, and calm perception.  
* Disambiguated Identity Framework: The ambiguous label "identity" is strictly partitioned across its four formal classes under the Entity Identity System (EIS):  
  1. Cryptographic Agent Keypair (signing, ledger provenance, session attestation).  
  2. Natural Person Human Rights Subject (dignity, personal privacy, international human rights instruments).  
  3. Characterized Persona / Pseudonym (role-bounded interaction contexts).  
  4. Ontological Meronymic Entity (a persistent record, Characterized Form STEM-E, or Characterized Place STEP in qualiadb).  
* Record Structure: Canonical records are represented as nquins (.q42 format). General abstractions like owl:Thing are rejected in favor of verified domain ontological typing.

## **How to Use This Document**

This specification serves as an executable audit checklist and gap-analysis blueprint for human systems architects and repository-auditing software agents. An auditor inspecting etalon, anvil, qualiadb, Poet, and Synth must walk through Sections 3 through 6, test each subsystem against the Legacy CG Red Flags and Target Architectural Contracts, assign a Gap Status (G0–G3), and emit a prioritized engineering remediation plan.

# **2\. Audit Scoring Rubric (G0 through G3)**

To keep gap assessments objective across crates and shader modules, every audited capability is scored on a four-tier engineering readiness scale (avoiding unverified percentage claims):

* G0 — Legacy CG Fallback / Missing: Subsystem currently relies on traditional game-engine shortcuts (e.g., sRGB/HEX color strings, unindexed .glb triangle meshes, CPU-per-object draw loops, keyframed/sine-wave vertex offsets, or missing .q42 cohort links). Requires structural replacement.  
* G1 — Structural Scaffold Present: Binary container structs (\#\[repr(C)\] for .10d, .m64, .emf, .qac, .hmc) or RDFS/SHACL schemas exist in Rust, but the active etalon render/compute loop still converts data down to flat legacy meshes/textures prior to GPU execution.  
* G2 — GPU Compute-Functional (Uncalibrated): Data stays GPU-resident in storage buffers (var\<storage, read\_write\>), compute shaders evaluate cohort formulas and .emf transport directly, and CPU round-trips are avoided, but specialist SemanticInstrument hooks, assistive authoring UI in Poet, or empirical M2/M3 validation gates remain incomplete.  
* G3 — Production-Compliant & Verified: End-to-end compliance across .hmc Ontological Indexing, Anvil capability routing, Etalon compute-to-render pipelines, VibeScript cohort controls, .qac acoustic coupling, and verify-graph / SHACL maturity checks.

# **3\. Ten-Subsystem Technical Audit Matrix & Inspection Probes**

## **Subsystem 1: Full-Spectrum Electromagnetic Wave-State (.emf) & Fauna/Sensor Horizons vs. Human-Only Optical/HEX Assumptions**

Target Principle: .emf models the entire Maxwellian electromagnetic continuum—never collapsing .emf down to human visible optics (\~380–780 nm) alone. A compliant .emf pipeline (using 8-component field-state / 2 × vec4 potential, vector, Stokes polarization, and parameterized frequency/wavelength bands) spans:

1. Quasi-Static, Geomagnetic & Bio-Electric Bands (0 Hz – ELF/VLF): Earth geomagnetic inclination/intensity vectors (μT) and weak aquatic/terrestrial bio-electric potentials (nV·cm⁻¹) perceived by magnetoreceptive and electroreceptive fauna (migratory birds, bees, salmon, elasmobranchs) and captured by 3-axis magnetometers.

2. Radio, Positioning & Radar Bands (kHz – 300 GHz): GNSS multi-band carrier phase, BLE, 5G, Wi-Fi Channel State Information (CSI), Ultra-Wideband (UWB) impulse radar, and mmWave backscatter—captured directly by modern smartphone and field-device radios.  
3. Infrared & Thermal Bands (THz / LWIR / MWIR / NIR): Blackbody thermal emission, canopy evapotranspiration cooling, and near-infrared foliar health (perceived by pit vipers, thermoreceptive beetles, and NIR/thermal sensors).  
4. Human Visible & Non-Human Ultraviolet / Polarization Bands (100 nm – 780 nm): Pollinator, avian, and reindeer UVA/UVB perception (e.g., floral nectar guides, avian plumage, and high-voltage powerline UV corona flashes) plus linear/circular polarization (mantis shrimp, insects), alongside human photopic/scotopic tristimulus projection.  
5. High-Energy Structural Imaging (\<10 nm): X-ray and paleobiological/clinical micro-CT attenuation records packaged for internal morphology.

6. Emergent Colour & Closed-Loop .emf ↔ .m64 Conservation (ρ(λ) \+ τ(λ) \+ α(λ) \= 1): Perceived colour, gloss, dispersion, and shading must emerge strictly from how incident .emf waves refract (n(λ) \+ iκ(λ) via Snell/Cauchy/Sellmeier dispersion and Beer-Lambert bulk attenuation), reflect (ρ(λ)), or transmit (τ(λ)). Crucially, the absorbed wave power P\_abs \= ∫ α(λ) · E\_inc(λ) dλ MUST NOT vanish in the shader: it must accumulate into .m64 thermal energy (ΔQ), updating material and contained-fluid temperature (m · c\_p · dT/dt) and driving Kirchhoff/Planck thermal LWIR re-emission (ε(λ, T) \= α(λ, T)).

Codebase Inspection Probes (etalon, qualiadb):

7. Search Rust structs and WGSL/WESL modules to verify .emf frequency/wavelength descriptors accept arbitrary Hz/nm intervals rather than clamping to \[380.0, 780.0\] nm or hardcoded Rgba8UnormSrgb / \#RRGGBB hex colors.  
8. Check whether the Spatial Lens (SPP) late-stage observer pass accepts selectable FaunaSensoriumProfile and AssistiveCrossSpectrumLens transfer functions (e.g., mapping UV, thermal LWIR, RF/UWB multipath, or geomagnetic inclination into human-perceptible display or .qac sonification streams) rather than hardcoding a single human CIE XYZ \-\> sRGB matrix.  
9. etalon WGSL/WESL shader audit: Inspect surface/volume interaction kernels: when incident radiance is multiplied by reflectance ρ(λ) and transmittance τ(λ), is the residual absorbed power α(λ) · E\_inc(λ) written/accumulated into the entity's .m64 thermal flux buffer, or silently discarded? Check that any Rust/WGSL EmfWaveState or WaveMatterProfile struct uses arbitrary Hz/nm/μm band descriptors (removing any remaining visible-only 380–780 nm assumptions) and stores separate solar-band absorptance (0.3–2.5 μm) vs. thermal LWIR emissivity (\>3–15 μm).

Mandatory Differential Heating Verification Test (Black vs. White Car / Water Container): Place two geometrically and materially identical .m64 containers filled with water (or two identical vehicle body panels) under 1,000 W·m⁻² simulated solar .emf irradiance—one coated with carbon-black pigment (α\_solar ≈ 0.95, ε\_LWIR ≈ 0.95) and one with titanium/zinc-white pigment (α\_solar ≈ 0.18, ε\_LWIR ≈ 0.93). A G2/G3-compliant pipeline must show (a) dark vs. bright visual shading emerging from ρ(λ) reflection, AND (b) the black panel/water container heating up substantially faster in .m64 thermal state (ΔT), conducting heat into the contained water/interior, and emitting stronger Planck LWIR .emf thermal radiance than the white one.

Legacy CG Red Flags (G0 Indicators): Treating .emf solely as a 3-channel RGB shader replacement; discarding polarization, RF/UWB, magnetometer, UV, or thermal bands during .hmc ingestion.

Target Rust / WGSL Contract: GPU storage buffer binding .emf spectral/polarization response curves indexed by .m64 matter ID \+ dynamic state (moisture, temperature, senescence), resolved by an SPP observer-camera spectral response pass.

```
// Contract: Subsystem 1 (Rust FFI & WGSL Layout)
#[repr(C, align(16))]
#[derive(Clone, Copy, Debug, Default, bytemuck::Pod, bytemuck::Zeroable)]
pub struct EmfWaveState {
    pub spectral_radiance: [f32; 8], // 8 parameterized spectral/field wavebands (arbitrary Hz/nm/μm intervals; not clamped to human visible 380-780 nm)
    pub polarization_stokes: [f32; 4], // S0, S1, S2, S3
    pub phase_coherence: f32,
    pub scattering_albedo: f32,
    pub extinction_coeff: f32,
    pub refractive_index_real: f32,
    pub absorbed_power_w_m2: f32, // Absorbed radiative flux accumulating into .m64 thermal state (ΔQ)
}
```

```
struct EmfWaveState {
    spectral_radiance: array<f32, 8>,
    polarization_stokes: vec4<f32>,
    phase_coherence: f32,
    scattering_albedo: f32,
    extinction_coeff: f32,
    refractive_index_real: f32,
    absorbed_power_w_m2: f32,
};

@group(0) @binding(0) var<storage, read_write> matter_emf_table: array<EmfWaveState>;
```

## **Subsystem 2: .10d Parametric & Multi-Scale Morphology vs. Static .glb Vertex Buffers**

Target Principle: Characterized Forms (STEM-E) store compact parametric, allometric, skeletal-kinematic, phyllotactic, or volumetric tensor representations (.10d) expanded or tessellated on-GPU in compute passes (keeping source data in kilobytes/megabytes rather than multi-gigabyte triangle dumps).

Codebase Inspection Probes (etalon, qualia-poiesis):

1. Check asset loaders for .glb / gltf crate dependencies acting as primary runtime formats rather than import-only migration utilities.  
2. Inspect GPU buffer allocations: is geometry uploaded once as static wgpu::BufferUsages::VERTEX triangle soup, or generated/updated inside GPU-resident STORAGE / indirect-draw buffers (draw\_indexed\_indirect / compute meshlet culling)?  
3. Check command encoder lifecycle management to confirm reusable pipelines and zero GPU command-encoder / staging-buffer memory leaks across frames.

Legacy CG Red Flags (G0 Indicators): CPU uploading expanded high-poly triangle arrays over PCIe; popping between 3–4 disconnected static LOD meshes.

Target Rust / WGSL Contract: Two-tier GPU-resident geometry: coarse structural scaffolds \+ procedural/parametric terminal amplification (e.g., phyllotactic leaf/blossom clusters, feather barbules, masonry courses) culled per meshlet/cluster in compute shaders before rasterization or ray query.

## **Subsystem 3: .m64 Matter-64 Constitutive Mechanics (Mass, Rigidity, Anatomy & Moisture)**

Target Principle: Physical behavior derives from 64-byte aligned .m64 records holding real constitutive constants—mass density ρ, Young's modulus E, shear modulus G, moisture/turgor state, thermal capacity, biochemical concentrations (e.g., foliar saponins or volatile oils), musculature tension, or structural load ratings.

Codebase Inspection Probes (etalon, qualiadb):

1. Verify 64-byte cache-line alignment (\#\[repr(C, align(64))\]) on Matter64 structs across Rust and WGSL struct layouts (std430 / storage alignment).  
2. Check whether shader deformation reads E, ρ, and cross-sectional geometry (EI ∝ r⁴), or relies on unitless "stiffness slider" magic numbers (0.0..1.0).  
3. Verify .m64 structs include specific heat capacity c\_p (J·kg⁻¹·K⁻¹), thermal conductivity k (W·m⁻¹·K⁻¹), current temperature T (K), and latent-heat/phase-change or photochemical coupling hooks receiving absorbed .emf flux from Subsystem 1\.

Legacy CG Red Flags (G0 Indicators): Unitless artist fudge-factors disconnected from SI physical units; hollow surfaces with zero wall thickness or mass.

```
// Contract: Subsystem 3 (Rust Memory Layout)
#[repr(C, align(64))]
#[derive(Clone, Copy, Debug, bytemuck::Pod, bytemuck::Zeroable)]
pub struct Matter64Record {
    pub mass_density: f32,            // rho: kg / m^3
    pub youngs_modulus: f32,          // E: Pa
    pub shear_modulus: f32,           // G: Pa
    pub poisson_ratio: f32,           // nu: dimensionless
    pub moisture_turgor_ratio: f32,   // 0.0 (bone dry) - 1.0 (full turgor)
    pub thermal_capacity: f32,        // J / (kg * K)
    pub thermal_conductivity: f32,    // W / (m * K)
    pub yield_strength: f32,          // Pa
    pub biochemical_marker_id: u32,   // Reference to saponin/resin/oil profile
    pub dielectric_permittivity: f32, // Relative eps_r
    pub acoustic_velocity_shear: f32, // m / s
    pub acoustic_velocity_bulk: f32,  // m / s
    pub damping_loss_factor: f32,     // eta: loss factor
    pub porosity: f32,                // Pore volume fraction
    pub reserved_padding: [f32; 2],
}
```

## **Subsystem 4: Addressable Structural Cohorts (qhmc:StructuralCohortSelector) & SIMD Compute Dispatch**

Target Principle: Sub-parts of an entity remain semantically and physically addressable in runtime as cohorts—such as tree branches partitioned by cross-sectional diameter bands (d \> 150 mm trunk/scaffold, d ∈ \[15 mm, 60 mm\] secondary branches, d \< 5 mm terminal twigs/petioles), crown vs. understory foliage clusters, bird flight-feather tracts, or bridge truss cohorts.

Codebase Inspection Probes (etalon, qualiadb):

1. Check whether sub-part hierarchy and physical diameter/trait attributes survive compilation into GPU buffers, or get flattened into a single merged mesh.  
2. Inspect WGSL @compute @workgroup\_size(64) (or subgroup-optimized) kernels to verify cohort-bucketed parallel evaluation without thread divergence.

Legacy CG Red Flags (G0 Indicators): Packing ad-hoc pivot positions into UV2/UV3 texture channels (Pivot Painter style) limited to 4 fixed hierarchy levels and blind to semantic queries.

Target Rust / WGSL Contract: Compact GPU CohortDescriptor table mapping cohort\_id (linked to .q42 nquin URI in qhmc:OntologicalIndex) → contiguous range of parametric element instances \+ shared constitutive/diameter band parameters.

```
// Contract: Subsystem 4 (WGSL Cohort Dispatch)
struct CohortDescriptor {
    instance_offset: u32,
    instance_count: u32,
    diameter_min_m: f32,
    diameter_max_m: f32,
    matter_id: u32,
    flexural_rigidity_ei: f32, // Computed EI proportional to r^4
    structural_damping: f32,
    flags: u32,
};

@group(1) @binding(0) var<storage, read> cohorts: array<CohortDescriptor>;
```

## **Subsystem 5: Correlated Wind Multi-Physics Fields — Aero-Mechanics, Convective/Evaporative Thermal Balance, Particulates, Water Glint & Aero-Acoustics**

Target Principle: Natural animations and field phenomena emerge from a single correlated multi-physics field (u(x, t), P(x, t)) across a Characterized Place (STEP) rather than an isolated vertex-offset shader. Auditors inspect six correlated physical couplings evaluated from the shared atmospheric field:

1. Aero-Structural Cohort Mechanics: Phase-lagged sway, bending moments, and foliar bristle across diameter-grouped branch cohorts (EI ∝ r⁴) and leaf lamina drag/torsion in advecting pressure troughs.  
2. Forced Convective Heat Transfer & Thermal Buoyancy: Coupling local wind velocity u(x, t) into the .m64 Surface Energy Balance (R\_abs − R\_em \= H \+ LE \+ G, where sensible heat flux H \= h\_c(u)·(T\_s − T\_a) cools sun-heated black vs. white panels or water containers faster in a breeze than in still air, while localized hot high-absorptance surfaces drive free convective buoyancy plumes and optical refraction shimmer).  
3. Evaporative & Transpirational Latent Cooling (LE): Moisture advection drying wet .m64 surfaces and accelerating foliar stomatal and water-surface evaporative latent cooling.  
4. Particulate, Seed & Aerosol Advection: Dust, pollen, smoke, sea-spray, and leaf-fall transport coupled synchronously along the shared local streamlines.  
5. Aero-Acoustics (.qac) & Downwind Sound Refraction: Vortex-shedding aeolian whistle, canopy leaf-rustle energy scaling with localized wind shear, and atmospheric wind/temperature gradient refraction of acoustic wave fronts.  
6. Capillary Water-Surface & Canopy .emf Modulation: Wind-driven capillary-gravity water ripples altering polarized Fresnel sun-glint alongside leaf-angle pitch/roll modulating dappled understorey radiance.

Codebase Inspection Probes (etalon):

7. Inspect wind/weather shaders: is wind evaluated as an isolated sin(time) vertex wiggle, or as a unified spatial-temporal vector/scalar field (u(x, t), P(x, t)) simultaneously driving structural cohort drag, sensible heat convection H \= h\_c(u)·(T\_s − T\_a), evaporative latent cooling LE, particulate transport, aero-acoustics (.qac), and Fresnel water glint?  
8. Verify conservation and phase-lag propagation across hierarchical cohorts (trunk sway → secondary branch phase lag → rapid petiole/lamina bristle in pressure troughs) alongside convective cooling rate verification on differential black vs. white solar-heated .m64 test masses.

Legacy CG Red Flags (G0 Indicators): Disconnected wind shaders (e.g., foliage wiggling while dust stays static, water ripples ignore wind direction, and surface temperatures in .m64 remain indifferent to local breeze speed u(x, t)).

```
// Contract: Subsystem 5 (Atmospheric Pressure & Wind Evaluation)
struct FluidPressureField {
    cell_origin: vec4<f32>,
    cell_dimensions: vec4<f32>,
    grid_resolution: vec4<u32>, // Nx, Ny, Nz, padding
};

fn sample_pressure_trough(pos: vec3<f32>, t: f32) -> vec3<f32> {
    // Spatial gradient grad(P) creates localized directional acceleration
    let grad_p = compute_pressure_gradient(pos, t);
    let turbulent_eddy = sample_micro_eddy_octree(pos, t);
    return -(grad_p * 0.5) + turbulent_eddy;
}
```

## **Subsystem 6: Mechanical Acoustics & Vibration (.qac) \+ EMF ↔ Acoustic Transduction Coupling**

Target Principle: Physical sound is a mechanical pressure/shear wave in a material .m64 medium (modeled in .qac across infrasound \<20 Hz, human audible 20 Hz–20 kHz, ultrasound \>20 kHz such as bat/cetacean echolocation and insect stridulation, and substrate/seismic vibration)—distinct from Maxwellian electromagnetic waves (.emf). Sound in .qac emerges from or couples directly to physical state transitions—canopy leaf-on-leaf rustling intensity scaling with localized pressure-trough shear and leaf moisture/dryness, branch creak under bending moment, water turbulence, or stridulation—respecting serene SPP peak-limiting defaults.

Codebase Inspection Probes (etalon):

1. Check whether audio playback triggers static looped .wav/.ogg files independent of cohort kinetic energy, or reads GPU/compute-reduced cohort energy summaries (e.g., foliar flutter energy per octant) to drive .qac modal/granular acoustic synthesis.  
2. Check that when audio travels as an electromagnetic signal (e.g., RF/Bluetooth/5G broadcast, induction-coil/condenser microphone electrical signal, piezoelectric transducer, or photoacoustic/lightning discharge), the pipeline models the conversion explicitly via qrel:transducesWaveBetween (.emf ↔ .qac) rather than conflating RF spectrum records with mechanical air-pressure waves.

Legacy CG Red Flags (G0 Indicators): Hardcoded background MP3 wind loop playing identically even when local pressure troughs calm or canopy foliage drops in winter/drought.

## **Subsystem 7: VibeScript (.vibe) Hierarchical "Puppeteer" Instructive Direction Envelopes (pulse & aura)**

Target Principle: Authors and directors orchestrate physical environments via a reduced-order "Puppeteer / Orchestral Conductor" GPU control architecture. Rather than hand-keyframing thousands of mesh vertices or solving offline DNS CFD, VibeScript issues compact high-level InstructiveDirectionEnvelope commands (e.g., propagating a cold-front pressure trough across a ridge line, holding a leeward terrain-shelter eddy, landing a bird on branch cohorts d ∈ \[10 mm, 20 mm\], or accelerating seasonal senescence). Etalon's reduced-order WGSL compute kernels (qinst:SemanticInstrument boundary-layer wake/Monin-Obukhov operators \+ SIMD cohort solvers) then propagate all six correlated physical, thermal, optical, and acoustic responses on-GPU in real time without CPU thread stalls or per-vertex baking.

Codebase Inspection Probes (vibescript, etalon, Poet):

1. Verify that .vibe scripts can dispatch compact InstructiveDirectionEnvelope descriptors targeting qhmc:StructuralCohortSelector queries, binding aura (ontological/physical state modulation) and pulse (event/excitation triggers) directly to GPU parameter buffers without stalling the render thread or requiring offline DCC baking.

Legacy CG Red Flags (G0 Indicators): Requiring offline DCC re-export (Blender/Maya) or per-vertex baked cache files whenever narrative choreography, cohort behavior, or wind gust direction changes.

## **Subsystem 8: Specialist Semantic Instruments (qinst:SemanticInstrument) & Poet Assistive Supports**

Target Principle: Domain specialists (botanists, physicists, veterinarians, fluid dynamicists, structural engineers, historians) can package verified mathematical trait/phenomenon algorithms as modular Semantic Instruments (qinst:SemanticInstrument) with fair-terms attribution/recoupment (mediaprophet/license), while Poet provides assistive supports guiding human authors.

Codebase Inspection Probes (Poet, Synth, qualiadb, etalon):

1. Check whether phenomenon/trait formulas are hardcoded inside monolithic engine shaders, or modularized via a clean ABI / WGSL module composition boundary (SemanticInstrument manifest \+ parameter schema \+ deterministic test vectors \+ odrl:/prov: metadata).  
2. Check Poet authoring tooling for assistive diagnostics: flagging legacy HEX/mesh fallbacks, suggesting empirical .m64 parameter ranges from reference literature, and displaying M0–M3 maturity requirements.

Legacy CG Red Flags (G0 Indicators): Hardcoded monolithic shaders requiring core engine forks whenever a botanist or physicist contributes a new species or material equation; opaque AI generation overwriting specialist formulas.

## **Subsystem 9: .hmc Ontological Index, Multi-Scale Meronymy & Anvil Tier-0..4 Progressive Streaming**

Target Principle: Every .hmc Chronicle embeds a header-resident qhmc:OntologicalIndex mapping part-whole meronymy (qrel:hasStructuralPart), close-inspection micro-fauna (qrel:hostsMicroOrganism—insects, pollinators, leaf/grass mites), assistive-lens cellular histology (qrel:hasCellularSample), structural cohorts, and 4 KB-aligned chunk offsets for Tier-0 Reference Masters down to Tier-4 Distant Horizon Proxies routed by Anvil.

Codebase Inspection Probes (qualiadb, anvil, etalon):

1. Verify that .hmc reader/streamer parses qhmc:OntologicalIndex first via HTTP range / mmap / local vault chunk reads without loading the entire file into RAM.  
2. Check Anvil capability negotiation: does it match VRAM, GPU compute tier, thermal/battery budget, and Spatial Lens (SPP) focal distance / Assistive Micro Lens magnification (10² m → 10⁻³ m → 10⁻⁶ m) to uplift smoothly between Tier-4 and Tier-0?  
3. Inspect field-capture ingestion (e.g., Pixel-class smartphone multi-sensor capture rigs, drones, and lab instruments): confirm qhmc:OntologicalIndex records qhmc:WavebandCoverageDescriptor entries documenting every captured .emf band (magnetometer μT, GNSS, UWB, Wi-Fi CSI, NIR/visible/multispectral CMOS, LiDAR/ToF) and .qac mechanical band alongside sensor calibration provenance (prov:wasGeneratedBy).

Legacy CG Red Flags (G0 Indicators): Blocking full-container deserialization into RAM before first frame; inability to package or inspect microscopic cellular strata inside the same .hmc vessel.

## **Subsystem 10: Commons Maturity Honesty (M0–M3), Source Whisper (oa:) & Fiduciary Safety**

Target Principle: Sub-standard or agent-seeded models (M0) are visually and semantically distinguished from human-calibrated benchmarks (M2/M3) so unverified drafts never masquerade as finished truth or invite satire; Source Whisper (oa:Annotation → .q42) remains toggleable; and Spatial Lens (SPP) maintains serene hospitality defaults with instant switching to Page Lens and Map Lens under Webizen.

Codebase Inspection Probes (Poet, etalon, webizen):

1. Verify that SPP viewport renders an unobtrusive maturity & epistemic-confidence indicator (e.g., distinguishing an M0 agent sketch from an M3 specialist-calibrated model, and primary-attested features from inferred ecological fill).  
2. Confirm SHACL validation rejects AI self-certification of M2/M3 tiers.  
3. Confirm instant one-action toggle between Spatial Lens, Page Lens, and Map Lens.

# **4\. GPU Memory vs. Compute Budget & Performance Telemetry Checks**

When executing a live audit on reference hardware (e.g., workstation/laptop discrete GPU such as NVIDIA RTX 5070 via Vulkan/DX12, integrated laptop GPU, and mobile Pixel-class GPU via Anvil), record the following five engineering metrics:

| Diagnostic Metric | Legacy Game-Engine Anti-Pattern Symptoms | Target Etalon \+ Anvil Compute Profile |
| :---- | :---- | :---- |
| 1\. Geometry Expansion Ratio (VRAM\_rendered / HMC\_param\_bytes) | \~1:1 (multi-GB static vertex buffers copied directly from disk to VRAM) | High procedural/parametric amplification on-GPU from compact .10d \+ cohort descriptors; distant horizon uses Tier-4 compact proxies. |
| 2\. Per-Frame CPU-to-GPU Bus Traffic | Re-uploading deformed vertices or issuing thousands of individual CPU draw calls per tree/branch | Near-zero per-frame geometry upload; CPU updates compact environmental field uniforms & VibeScript aura/pulse deltas; GPU executes draw\_indirect. |
| 3\. Cohort Compute Pass Latency | Heavy CPU physics solver bottlenecking main thread at \< 30 FPS | Vectorized WGSL compute evaluation of branch-diameter & foliage pressure-trough cohorts within interactive frame budget (≤ 2–4 ms target on desktop/laptop GPUs, scaled gracefully by Anvil on mobile). |
| 4\. Resource & Encoder Stability | Monotonically growing RAM/VRAM from unpooled command encoders or leaked staging buffers | Flat steady-state resident memory over multi-hour sessions; pooled encoders and bounded .hmc LRU chunk cache. |
| 5\. Multi-Scale Focal Uplift Continuity | Hard frame hitches or visible mesh popping when zooming from landscape to leaf to cellular Assistive Lens | Asynchronous background chunk streaming via qhmc:OntologicalIndex with smooth continuous cross-scale transition. |

# **5\. Standardized Gap-Analysis Report Template**

When instructing a human systems architect or an audit agent to inspect the repositories against this specification, the output must adhere to the standardized markdown structure below:

```
# QualiaDB / Etalon / Anvil Pipeline Gap Analysis Report
- Audit Date & Commit Hashes: qualiadb@<sha>, etalon@<sha>, anvil@<sha>, qualia-poiesis@<sha>, poet@<sha>
- Auditor: [Human Steward / Assisted by Agent Tool]

## 1. Subsystem Readiness Summary
| # | Subsystem | Current Score (G0–G3) | Key Evidence (Files / Shaders / Structs Inspected) | Legacy CG Shortcut Detected? | Blocking Gap |
|---|---|---|---|---|---|


| 1 | Full-Spectrum .emf, Emergent Colour (Refraction/Reflection) & Absorbed-Energy Conservation | G_ | ... | Yes / No | ... |
| 2 | .10d Parametric Compute vs. .glb Meshes | G_ | ... | Yes / No | ... |

| 3 | .m64 Mechanics (EI ∝ r⁴) & Radiative-Thermal Heating (Black vs. White Container ΔT) | G_ | ... | Yes / No | ... |
| 4 | Structural Cohorts (e.g., Branch Diameter) | G_ | ... | Yes / No | ... |

| 5 | Correlated Wind Multi-Physics (Aero-Cohort + Convective H/LE + Glint + QAC) | G_ | ... | Yes / No | ... |

| 6 | Mechanical .qac (Infra/Audible/Ultra) & EMF↔QAC Transduction | G_ | ... | Yes / No | ... |

| 7 | VibeScript (pulse/aura) Hierarchical 'Puppeteer' Direction Envelopes | G_ | ... | Yes / No | ... |
| 8 | Specialist SemanticInstrument & Poet Assist | G_ | ... | Yes / No | ... |
| 9 | qhmc:OntologicalIndex & Tier-0..4 Stream | G_ | ... | Yes / No | ... |
| 10 | M0–M3 Maturity Honesty & SPP Hospitality | G_ | ... | Yes / No | ... |

## 2. Critical Architectural Divergences & Remediation Plan
1. Immediate De-Legacying Fixes (G0 -> G1/G2): [Exact structs, WGSL shaders, and loaders to refactor]
2. Cohort & SemanticInstrument ABI Implementation: [Trait signatures, WGSL bindings, and SHACL checks]
3. Anvil Progressive Streaming & Multi-Scale Index Verification: [Chunk alignment, Assistive Micro Lens uplift tests]
4. Human-Centric, Fair-Terms & Maturity Safeguards: [Preventing M0 agent drafts from claiming calibrated status; ODRL/prov hooks]
```

# **6\. Recommended Phased Remediation Sequence**

If the audit reveals that current rendering paths still lean on standard wgpu triangle/sRGB game-engine patterns, remediate in five dependency-ordered phases rather than attempting an all-at-once rewrite:

## **Phase 1: Header-First .hmc Ontological Index & M0–M3 Maturity Tagging**

* Scope: qualiadb \+ anvil  
* Implementation: Land qhmc:OntologicalIndex with StructuralCohortSelector descriptors, multi-scale meronymy (hasStructuralPart, hostsMicroOrganism, hasCellularSample), 4 KB-aligned Tier-0..4 byte-offset tables, and mandatory M0–M3 maturity flags so provisional models are honestly labeled from day one. Verify that Anvil reads index blocks ahead of payload streaming.

## **Phase 2: GPU-Resident Cohort Storage Buffers & Compute-to-Render Loop**

* Scope: etalon  
* Implementation: Replace CPU-driven per-mesh vertex uploads with persistent GPU storage buffers (CohortDescriptor \+ .10d parametric records \+ .m64 64-byte aligned matter structs) feeding WGSL @compute deformation/amplification passes and indirect draw/cull pipelines. Ensure command encoders and staging memory pools are bounded.

## **Phase 3: Specialist SemanticInstrument ABI & Reference Vertical Slice**

* Scope: etalon \+ qualia-poiesis  
* Implementation: Implement the modular SemanticInstrument trait/WGSL hook and prove out one complete reference benchmark: a multi-cohort tree (STEM-E) with diameter-grouped branches (EI ∝ r⁴) and foliar saponin chemistry bristling under an advecting atmospheric pressure-trough field while driving .qac rustling energy, alongside verifying forced convective cooling (H \= h\_c(u)·(T\_s − T\_a)) on the differential black vs. white solar-heated container test without CPU readbacks.

## **Phase 4: Full-Spectrum .emf Wave-Matter Resolve, Fauna/Sensor Lens Profiles & Assistive Micro Lens**

* Scope: etalon  
* Implementation: Retire human-only HEX/sRGB assumptions in favor of arbitrary-band .emf wave-state buffers, selectable FaunaSensoriumProfile / cross-spectrum observer lenses, explicit .emf ↔ .qac transduction hooks, and seamless focal uplift down to micro-fauna and cellular histology strata using Anvil multi-scale chunk routing. Pass the Black vs. White Water Container / Vehicle Panel Differential Solar-Heating & LWIR Re-Emission Benchmark to verify closed-loop radiative-thermodynamic energy conservation.

## **Phase 5: VibeScript Cohort Direction & Poet Assistive Authoring Workbench**

* Scope: vibescript \+ Poet  
* Implementation: Expose aura and pulse InstructiveDirectionEnvelope cohort selectors in VibeScript with GPU parameter dispatch, and add assistive authoring panels in Poet (empirical .m64 range helpers, HEX/mesh fallback warnings, Source Whisper anchors via oa:Annotation, and fair-terms mediaprophet/license contributor attribution). Ensure instantaneous one-action switching between Spatial Lens, Page Lens, and Map Lens.

