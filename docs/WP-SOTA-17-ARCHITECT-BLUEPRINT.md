# Principal Graphics Architect Implementation Blueprint — `WP-SOTA-17`

**Copyright (c) 2026 Timothy Charles Holborn — CC BY-NC-ND 4.0**  
Target repos: `mediaprophet/anvil` (control-plane landed at `4f41c290`), `mediaprophet/etalon`, `mediaprophet/qualiaDB`.

---

## 1. Exact Dataflow: `anvil-gpu` -> `Etalon` -> `PortalGpu`

Create a single pure translation layer (`etalon-render/src/anvil_runtime.rs`, feeding `PortalGpu::apply_anvil_profile(&mut self, profile: AnvilHwProfile)` / `apply_anvil_overrides(&mut self, ov: &AnvilPipelineOverrides)`):

1. **Prism Override Constants (`process_overrides`):**
   - Feed `ov.key_value_pairs()` (`18` constants) + `ov.multi_display_key_value_pairs()` (`6` constants) directly into `prism::back::PipelineConstants`.
   - Call `AnvilPipelineOverrides::verify_monotonic_tier_progression()` at startup/test time.
2. **Atomic `PortalGpu::apply_anvil_overrides()` Knob Table (Zero Manual Shader Forks):**
   - `H0` (`WasmWebGl2`): SVT `H0` (`512`, `16 MiB`, `4x4`), meshlet `<= 4.0 px`, `H0H1IblOnly`, CSM `2x1024`, AO/SSR/Fog/MSAA/TAA off, `Out06WebGl2Atlas` (`5u`).
   - `H1` (`MobileWebGpu`): SVT `H1` (`1024`, `32 MiB`, `6x6`), meshlet `<= 4.0 px`, `H0H1IblOnly`, CSM `3x1024`, half-res SSAO, SSR/Fog/MSAA off, `Out01Rec2020Hdr` (`0u`).
   - `H2` (`DesktopIgpu`): SVT `H2` (`2048`, `64 MiB`, `8x8`), meshlet `<= 2.0 px`, `H2H3DdgiSsr`, CSM `4x2048`, half-res GTAO/SSR, Fog `64x36x24`, TAA on, `Out01Rec2020Hdr`.
   - `H3` (`DesktopDgpu`): SVT `H3` (`4096`, `128 MiB`, `12x12`), meshlet `<= 1.0 px`, `H2H3DdgiSsr`, CSM `4x4096`, full GTAO/SSR, Fog `160x90x64`, MSAA 4x opt, TAA on, `Out01Rec2020Hdr`.
   - `H4` (`WorkstationCoop`): SVT `H4` (`8192`, `256 MiB`, `16x16`), meshlet `<= 0.75 px`, `H4H5HardwareRayQuery` (documented `H4H5RtSurfelBvh` on software adapters), CSM `4x4096`, GTAO, RT refl, Fog `160x90x64`, `Out01Rec2020Hdr`.
   - `H5` (`ExhibitionCinema`): SVT `H5` (`16384`, `512 MiB`, `20x20`), meshlet `<= 0.5 px`, `H4H5HardwareRayQuery` / `H4H5RtSurfelBvh`, CSM `4x4096`, GTAO, RT refl + path-trace, Fog `160x90x64`, `Out01Rec2020Hdr`.
   - `H6` (`MultiDisplay`): SVT `H6` (`16384`, `512 MiB`, `20x20`), meshlet `<= 0.5 px`, `H4H5HardwareRayQuery` / `H4H5RtSurfelBvh`, `set_multi_display_seam_safe(true)` (SSR off, vignette off, rig-locked EV), `Out07MultiFrustumDisplay` (`6u`).
   - Record `"anvil_profile"`, `"svt_min_allowed_mip"`, `"meshlet_error_threshold_px"`, `"gi_quality_tier"`, `"output_adaptation_mode"`, and `"fallback_counters"` in `render_pass_trace.json`.
3. **`ETALON_STRICT_NO_FALLBACK=1`:** Fail closed on any silent downgrade or missing required tier pipeline (software-adapter `EXPERIMENTAL_RAY_QUERY -> H4H5RtSurfelBvh` explicitly recorded in trace, never hidden).

---

## 2. Exact Test Design & Acceptance Assertions

1. **`multi_tier_h0_h1_h3_h5_parity` (Single Unmodified `.hmc` Master):**
   - Render one unmodified `.hmc` Master (`MAT5`, 4K–8K SVT pyramid, `MSHL` v2 DAG, GI geometry) at `H0`, `H1`, `H3`, and `H4`/`H5`, saving `beauty`, `lod_heatmap`, and `indirect` AOVs + 4-up parity strip.
   - Assert:
     - Bit-identical Master SHA-256 before and after.
     - SVT monotonic detail: `min_resident_mip(H5) <= min_resident_mip(H3) < min_resident_mip(H1) <= min_resident_mip(H0)` (`400 > 144 > 36 > 16` slots).
     - Meshlet monotonic density: `selected_triangles(H0) <= H1 <= H3 <= H5`, `max_error_px <= {4.0, 4.0, 1.0, 0.5}`, `lod_heatmap` `mean_abs_diff > 0.01`.
     - GI monotonic progression: `H0/H1` IBL-only -> `H3` DDGI bleed `> 0.04` linear -> `H5` RT surfel/BVH (`0` NaN/Inf, `0` `(0,0,0)` dark contact ring).
     - Mean linear luminance coherence across tiers within `±18%`.
     - Pass trace honesty (`H0`/`H1` do not dispatch `H3+` DDGI/froxel passes; `fallback_counters.is_clean()`).
2. **`zero_fallback_enforcement`:**
   - Under `ETALON_STRICT_NO_FALLBACK=1`, inject missing `MAT4`/`MAT5` digest, unresolved texture transcode/upload, non-zero `RenderFallbackCounters`, and missing required SVT/meshlet resource; assert typed `Err` on every failure class and clean pass on positive control.
