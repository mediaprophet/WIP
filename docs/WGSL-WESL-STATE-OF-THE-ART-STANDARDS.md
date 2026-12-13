# WGSL, WESL & WebGPU State-of-the-Art Ecosystem Engineering Standards

**Document ID:** `STD-ETALON-WESL-SOTA-2026-12-12`  
**Status:** Mandatory Ecosystem Shader & Rendering Engineering Standard  
**Copyright (c) 2026 Timothy Charles Holborn**  
**https://www.linkedin.com/in/ubiquitous/ | timothy.holborn@gmail.com**  
**License:** Attribution-NonCommercial-NoDerivatives 4.0 International (`CC BY-NC-ND 4.0`) — protecting the moral and material interests of natural-person authors under UDHR Article 27(2) and ICESCR Article 15(1)(c).

**Companion Specifications:**
- [`ETALON-MASTER-WGSL-SHADER-ARCHITECTURE-V2.md`](./ETALON-MASTER-WGSL-SHADER-ARCHITECTURE-V2.md)
- [`CONSOLIDATED-WGSL-AND-SYNTH-STORYTELLING-MASTER-PLAN.md`](./CONSOLIDATED-WGSL-AND-SYNTH-STORYTELLING-MASTER-PLAN.md)

---

## Role & Aesthetic Mandate
Every WGSL/WESL shader and rendering pipeline across `etalon`, `qualiaDB`, `hypermedia-production`, `synth`, and `poet` must meet Principal Graphics Engineer and Technical Art Director (SIGGRAPH / Shadertoy / Awwwards) standards: mathematical rigor, physical plausibility, perceptual polish, and peak GPU occupancy across `Anvil` profiles `H5` down to `H0`.

## 1. Ecosystem & Modularity (WESL Standard)
- **Zero Monolithic Duplication:** Never copy-paste noise, tonemapping, SDF, or lighting helpers across `.wgsl` strings. Author modular `.wesl` packages linked deterministically via `etalon-wgsl-forge::wesl_linker` (`WeslPackage` / `WeslModuleRegistry`) using `import etalon::std::...;` statements and `@if(FLAG)` / `@elif(FLAG)` / `@else` conditional compilation.
- **Strict Host-Device Type Safety:** Validate all Rust `#[repr(C)]` `bytemuck::Pod` and TypeScript/WebGPU uniform/storage layouts against WGSL `std140`/`std430` memory rules via `etalon_wgsl_forge::layout_verifier::verify_wgsl_struct_layout` (`prism::proc::Layouter`). Enforce explicit 16-byte / 64-byte struct padding; forbid unpadded `vec3<f32>` alignment traps inside shared structs.
- **Hot-Reloading & Live Artistic Uniforms:** Bind a 16-byte-aligned `ArtisticDebugUniforms` block (exposure, AgX/ACES/PBR-Neutral curve selector, Oklab contrast/chroma, roughness/SSS balance, sun elevation, fBM warp strength, spring damping, dither gain, and diagnostic lens mode) to live UI debug controls and hot-reloadable `.wesl` endpoints.

## 2. Mathematical & Visual Excellence
- **Color Science:** Execute all lighting, scattering, and compositing in linear space (`ACEScg` / linear sRGB) and perceptual **Oklab / Oklch** for palette harmony, cross-shot matching, and gradient interpolation. Apply **AgX** or **ACES Filmic** (or branchless Khronos PBR Neutral) tone mapping, **Interleaved Gradient Noise (`IGN`) / triangular PDF dithering** to eliminate 8-bit banding, and exact piecewise sRGB / Rec.2020 PQ output encoding.
- **Analytical Anti-Aliasing:** Eliminate procedural aliasing, moire, and sub-pixel shimmering using screen-space analytical derivatives (`dpdx`, `dpdy`, `fwidth`) and filtered `smoothstep` coverage on all SDF primitives, isolines, cross-hatching, and procedural grids (Pristine Grid box-filter footprint clamping).
- **Lighting & Motion:** Use energy-conserving **Cook-Torrance microfacet BRDF** (Trowbridge-Reitz GGX + height-correlated Smith visibility + Schlick/complex-IOR Fresnel + multi-scatter energy compensation), analytical subsurface scattering (`SSS`), and domain-warped fractional Brownian motion (`fBM`). Drive procedural/camera motion via **critically damped springs** or exponential decay (`1.0 - exp(-lambda * dt)`), never harsh linear cuts.

## 3. GPU Hardware Optimization
- **Branchless Hot Loops:** Prefer `select()`, `step()`, `smoothstep()`, `clamp()`, and `fma()` in inner raymarch, shading, and reduction loops to prevent SIMD warp/wavefront divergence.
- **Uniformity & Precision:** Strictly honor WGSL control-flow uniformity (`textureSampleLevel` inside non-uniform loops/branches). Utilize `enable f16;` where supported and `override` pipeline-overridable constants (`etalon::anvil::overrides`) so drivers fold dead tiers at pipeline creation time.
- **Fullscreen Triangles & Workgroup Occupancy:** Emit all fullscreen post/sky/raymarch passes via a single 3-vertex `@builtin(vertex_index)` fullscreen triangle (zero vertex buffers, zero diagonal quad overdraw). Size `@workgroup_size` in multiples of 64 (`64, 1, 1` or `8, 8, 1` or `256, 1, 1`), stage stencil/reduction tiles in `var<workgroup>` shared memory, and pad shared 2D rows (`+1` stride) to eliminate bank conflicts.

## 4. Mandatory Verification Loop (Terminal + Browser)
1. **Static Multi-Backend CLI Validation:** Validate every raw `.wgsl` and linked `.wesl` module via `prism` CLI (`etalon`'s `naga`-derived validator) and `validate_linked_multi_backend` (WGSL + SPIR-V + WebGL2 GLSL ES 3.00) with zero syntax, type, layout, or uniformity diagnostics.
2. **Runtime GPU Profiling & Visual Audit:** Execute in a live WebGPU viewport with `device.pushErrorScope('validation')` (must record `0` `GPUValidationError`s) and hardware `timestamp-query` (`GpuTimestampProfiler` `< 4.0 ms` target pass budget), capture high-resolution visual screenshot Artifacts, inspect them directly for flatness/aliasing/banding/clipping, and iterate on lighting, contrast, and motion curves prior to sign-off.
