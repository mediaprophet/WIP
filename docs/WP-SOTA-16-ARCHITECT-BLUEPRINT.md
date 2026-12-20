# Principal Graphics Architect Implementation Blueprint — `WP-SOTA-16`

**Copyright (c) 2026 Timothy Charles Holborn — CC BY-NC-ND 4.0**  
Target repos: `mediaprophet/etalon`, `mediaprophet/qualiaDB`.

---

## 1. Exact Pass Order & Render Graph (`render_pass_trace.json` Keys)

Extend `FramePassCounts` (`qualiaDB/.../portal_gpu/verification.rs:780-811`) without breaking existing keys, wiring `render_frame.rs` in this exact order:

1. **Pre-Scene Compute (Single Primary Encoder #1 — after SVT feedback flush):**
   - `wind_field_pass` *(new)* — updates `CorrelatedWindField` 3D grid (`FluidPressureField` 48 B + `InstructiveDirectionEnvelope` 64 B buffer) + advection step for particulates/smoke/pollen.
   - `thermal_emf_pass` *(existing)* — reads wind speed `|u(x,t)|` + ambient `T_a`/`RH` for forced convection `H` and latent flux `LE`; outputs buoyancy `T_s - T_a` into wind grid.
   - `cohort_deform_pass` *(existing, extended)* — reads local `u(x,t)` with phase lag; emits reduced per-cohort flutter kinetic energy into `FlutterEnergyBuffer` (`<= 64 B` fixed-point `u32`).
   - `meshlet_cut_pass`, `ibl_convolve`, `cluster_light_pass`, `ddgi_gi_pass`, `hzb_cull_stats`, `biome_grass_stats` *(existing)* — `biome_grass` reads shared `CorrelatedWindField` instead of two-sine `BiomeWindUniform`.
   - `ao_prepass_draws`, `sun_shadow_pass`, `local_shadow_atlas_pass`, `picking_draws` *(existing)*.
2. **Sky-Synced Aerial Perspective & Froxel Volumetric Fog (`volumetric_fog_pass`, *new*):**
   - Compute pass before opaque HDR scene (`160×90×64` froxels on `H3–H5`, `64×36×24` on `H2`, bypassed on `H0–H1`), using `sun_shadow_csm` + Rayleigh/Mie phase synced to `sky.wgsl` + `atmosphere` extinction.
   - Writes 3D in-scattering + transmittance LUT (`Rgba16Float`) and optional 2D aerial-perspective LUT; consumes wind-advected particulate density + thermal buoyancy plumes.
3. **Opaque HDR Scene (`portal-hdr-scene`):**
   - Optional MSAA 4× resolve target when enabled on `H3–H5` (resolved color + min/depth pre-pass copy before refraction/GI/TAA; off on `H0–H1` and `H6` seam-safe when disallowed).
   - Sky, terrain, indirect slab, biome grass, opaque mesh / meshlet DAG (jittered camera projection when TAA active — unjittered for picking/shadow/SVT).
   - `refraction_pass` *(new, right after opaque + `gi_reflections_pass`)*: copy/downsample opaque HDR scene color (`opaque_scene_copy` mip chain, 4–5 mips via `mip_generate.wgsl`) + depth snapshot.
   - Transmissive & Fluid Draws:
     - `MAT5` glass (`transmission > 0`) runs via a dedicated `refraction_glass.wgsl` pass binding `opaque_scene_copy` + `scene_depth` (keeps `mesh.wgsl` strictly at `14/14` WebGL2 TUs).
     - `water.wgsl` binds `opaque_scene_copy` + `scene_depth` (`<= 6/14` TUs) for refracted underwater bed, Snell/IOR tint, and wind-coupled capillary glint.
   - Volumetric Composite + Particles (`ambient_hdr`): apply froxel transmittance/in-scattering to HDR scene + draw wind/buoyancy-advected pollen/smoke/dust.
4. **Catmull-Rom TAA + Variance Clamp + CAS (`taa_resolve_pass`, upgraded `temporal_resolve.wgsl`):**
   - Upgrade `temporal_resolve.wgsl` from nearest `textureLoad` to 5-tap Jimenez/Filmic Catmull-Rom bicubic history fetch (bilinear clamp sampler at `@binding(8)`, preserving exact existing bindings `0..7`).
   - Keep accumulation strictly in linear CIE 1931 XYZ (`scene_is_cie_xyz` bit 2).
   - Upgrade 5-tap cross box to 3×3 YCoCg/XYZ variance clipping (`gamma = 1.25–1.5`) with disocclusion depth reject + reactive mask (reactive=1.0 on refractive glass, water, rapid particles) + single-pass AMD CAS sharpening (`sharpness in [0, 0.5]`, gated `0` on `H6` seam-safe if border-mismatched).
   - Halton (2,3) 8- or 16-phase sub-pixel jitter applied to projection matrix; unjitter UV before motion-vector evaluation.
5. **Optical Post-Stack (`post_optics_pass`, HDR Linear -> Display):**
   - Exact order: (a) Physical CoC DOF -> (b) Camera + Object Velocity Motion Blur -> (c) Bloom (`bloom.wgsl`, pre-exposure) -> (d) Compute Auto-Exposure Log2-Luminance Histogram (256 bins, `[5%, 95%]` trim, EMA adaptation) -> (e) `FaunaSensoriumProfile` / `AssistiveCrossSpectrumLens` Transfer (operates on linear scene / aux EMF bands before display curve) -> (f) 3D LUT Color Grading (32³ tetrahedral/trilinear) -> (g) `output_adaptation_out01_06.wgsl` (`OUT-01..06`) with `OUT-05` Harding `< 3.0 Hz` (`oa_harding_regulate_rec2020`) strictly last before display OETF, ping-ponging the post-regulated frame into `u_prev_tex`.
   - AOV Bypass: When `aov_mode != Beauty`, bypass volumetric composite, DOF, motion blur, bloom, auto-exposure, LUT, and Harding so diagnostic probes read clean linear AOVs.

---

## 2. Unified `CorrelatedWindField` 6-Coupling Architecture

### Frozen ABIs
- `FluidPressureField` (`#[repr(C, align(16))]`, 48 B): `cell_origin: vec4<f32>` (`xyz` origin m, `w` `ambient_temp_k`), `cell_dimensions: vec4<f32>` (`xyz` cell size m, `w` `relative_humidity [0,1]`), `grid_resolution: vec4<u32>` (`Nx, Ny, Nz, sim_tick_low32`).
- `InstructiveDirectionEnvelope` (`#[repr(C, align(16))]`, 64 B): `origin_and_radius: vec4<f32>`, `wind_vector_and_gust: vec4<f32>` (`xyz` `u(x,t)` m/s, `w` `pressure_trough_pa`), `time_bounds_and_phase: vec4<f32>` (`start_s, duration_s, turbulence_intensity, moisture_flux_bias`), `cohort_mask_and_flags: vec4<u32>` (`target_cohort_id`, `mode: 0=aura|1=pulse`, `instrument_id`, `flags`).

### Zero-Binding-Growth Strategy (`mesh.wgsl` stays at `14/14` TUs)
- Extend `AtmosphereUniform` (`@group(0) @binding(9)`, 32 B -> 96 B) in `mesh.wgsl`, `biome_grass.wgsl`, and `water.wgsl` with `wind_origin_temp`, `wind_dims_rh`, `wind_vel_gust`, `wind_time_press` (0 extra UBOs, 0 extra TUs).
- Compute passes (`wind_field.wgsl`, `thermal_emf.wgsl`, `cohort_deform.wgsl`) bind full `FluidPressureField` (48 B) + `array<InstructiveDirectionEnvelope>` (64 B × max 16) + 3D wind grid (`Nx×Ny×Nz` `vec4<f32>`).
- Replace two-sine `BiomeWindUniform` (`biome_grass.wgsl`) and `sin(time)` wiggle (`mesh.wgsl`) with a shared advected curl/gust helper (`dot(world_pos.xz, u_hat) - |u| * t`).

### 6 Physical Couplings
1. **Cohort Aero-Mechanics (`cohort_deform.wgsl`):** $w_d(s, t) = \tfrac{1}{2} \rho_a C_d D |\mathbf{u}_{\text{rel}}(\mathbf{x}, t - \tau_c)| \mathbf{u}_{\text{rel}}(\mathbf{x}, t - \tau_c)$, phase lag $\tau_c = (\mathbf{x}_c \cdot \hat{\mathbf{u}}) / (|\mathbf{u}| + 0.25)$, feeding $EI = E (\pi / 4) r^4$.
2. **Forced Convective Cooling + Free Thermal Buoyancy (`thermal_emf.wgsl`):** $h_{\text{nat}} = 1.31 |T_s - T_a|^{1/3}$, $h_{\text{forced}} = 5.7 + 3.8 |\mathbf{u}|$, $h_c(u) = \max(h_{\text{min}}, \sqrt{h_{\text{nat}}^2 + h_{\text{forced}}^2})$ clamped `<= 250 W/(m^2*K)`, $H = h_c(u)(T_s - T_a)$; buoyancy $w_{\text{buoy}} = \sqrt{g \max(T_s - T_a, 0) H_{\text{plume}} / T_a}$.
3. **Evaporative / Stomatal Latent Flux (`thermal_emf.wgsl`):** Magnus $e_s(T) = 610.78 \exp(17.27(T-273.15)/((T-273.15)+237.3))$, $r_a(u) = r_{a0}/(1 + k_u |\mathbf{u}|)$, $LE = \max(0, (\rho_a c_{p,a}/\gamma) (e_s(T_s) - \text{RH}\,e_s(T_a)) / (r_a(u) + r_s))$.
4. **Particulate / Pollen / Smoke Advection (`ambient.wgsl`):** Semi-Lagrangian $\mathbf{x}_{t+\Delta t} = \mathbf{x}_t + (\mathbf{u} + w_{\text{buoy}}\hat{\mathbf{y}} + \mathbf{u}_{\text{curl}} - v_{\text{settle}}\hat{\mathbf{y}})\Delta t$.
5. **Foliar Flutter Kinetic Energy -> `.qac` Aero-Acoustic Synthesis (`cohort_deform.wgsl`):** Workgroup reduction of $E_k = \tfrac{1}{2} m_{\text{eff}} |\Delta \boldsymbol{\delta} / \Delta t|^2$ into 64 B `FlutterEnergyBuffer` (`array<atomic<u32>, 16>`) read via persistent 3-slot `MAP_READ` ring (zero static wind loops, zero full-frame readbacks).
6. **Capillary Water Fresnel Sun-Glint (`water.wgsl`):** Cox-Munk $\sigma^2_{\text{along}}(u) = 0.00316 u$, $\sigma^2_{\text{cross}}(u) = 0.003 + 0.00192 u$ driving anisotropic micro-normal amplitude, `water_roughness`, and direct GGX sun-glint.

---

## 3. Observer Lenses, WebGL2 Budgets & Resource Pools

- `ObserverLensMode`: `0` Photopic, `1` Pollinator/Avian UV (`300–400 nm`), `2` Thermal LWIR (`8–14 um`), `3` Stokes Polarization (`DoLP`/`AoLP`), `4` Geomagnetic Inclination, `5` Assistive Cross-Spectrum Lens (arbitrary-Hz `.emf`/`.qac`, CVD-safe Okabe-Ito). Never clamp wavelengths to `380–780 nm`.
- **WebGL2 TUs:** `mesh.wgsl` `14/14` (+0), `biome_grass.wgsl` `7/14`, `water.wgsl` `5/14`, `refraction_glass.wgsl` `4/14`, `temporal_resolve.wgsl` `7/14`, `output_adaptation_out01_06.wgsl` `5/14`.
- **Resource Pools:** Cap at `<= 2` command encoders/frame (`encoder_count_per_frame` telemetry); add persistent 3-slot `ReadbackStagingPool` (`<= 64 KiB` total) for tiny reductions only — zero per-frame `create_buffer` after warmup and zero full-frame CPU readbacks.

---

## 4. Quantitative Probe Pass Criteria

- **`taa_subpixel_convergence`:** Static HF RMSE drops `>= 40%` over 8–16 frames; disocclusion ghosting `< 0.02` linear within 2 frames; linear luminance drift `< 1.0%`; CAS Laplacian sharpness `>= +10%` with overshoot `<= 2%`; `0` NaN/Inf.
- **`volumetric_aerial_sync`:** Far-horizon terrain matches sky horizon within `ΔE < 0.04` linear; sunlit/shadowed froxel ratio `>= 1.25×`; transmittance monotonic; `MAT5` `ior=1.5` glass shifts background `>= 2 px`; `OUT-05` clamps `10 Hz` strobe to `< 3.0 Hz`.
- **`correlated_wind_six_coupling_probe`:** `EI(2r)/EI(r) == 16.0 ± 1e-3` + downstream phase lag; windy Black panel cools `>= 2.0 K` vs calm (`h_c(6) >= 4.0 * h_c(0)`), `w_buoy(Black) > w_buoy(White)`; wet `LE(RH=0.3) > LE(RH=0.85)` and `LE(u=6) > LE(u=0)`; particle centroid moves `> 0.5 m` downwind; 64 B `FlutterEnergyBuffer` `KE(6)/KE(0) >= 10×` driving `.qac` RMS; Cox-Munk `roughness(6) > roughness(0) + 0.04`; `encoder_count <= 2`, `0` static loops, `0` full-frame readbacks.
- **`fauna_sensorium_lens_probe`:** Pairwise L1 diff `>= 0.08` across all 5 modes; UV petal `>= 1.3×` white in UV mode; Black panel `>= 1.25×` White in LWIR mode; Brewster water `DoLP >= 2×` matte floor; `0` NaN/Inf.
