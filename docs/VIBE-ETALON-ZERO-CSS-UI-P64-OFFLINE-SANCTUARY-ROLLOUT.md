# Zero-CSS VibeScript + Etalon GPU UI, Full-GPU Vector Compute, Tri-Target 3D & Offline `.p64` Sanctuary Architecture (`2026-12-08` – `2026-12-13`)

**Copyright (c) 2026 Timothy Charles Holborn**  
**License:** Attribution-NonCommercial-NoDerivatives 4.0 International (`CC BY-NC-ND 4.0`) + Permissive Commons (`PC-PAYDOWN-1.0`)

---

## 1. Zero-CSS VibeScript UI, Vector, Typography & Tri-Target 3D Standard Library

Historically, desktop and cross-platform UI shells inherited HTML/CSS stylesheets and SVG DOM nodes, introducing Stylo selector cascade overhead, Taffy negative-line grid fragility, CPU-bound strip rasterization (`vello-hybrid`), and a split authoring model between application logic and visual surfaces.

`qualiaDB/crates/vibe/src/stdlib_v2/ui_vec_surface.rs` and `qualiaDB/crates/vibescript-abi/src/ui_vec_sdk.rs` replace CSS stylesheets and static SVG with **VibeScript-authored, Etalon GPU-rendered UI, vector, typography, shader, and tri-target 3D surfaces**, while preserving **Parley** world-language text shaping, **AccessKit** screen-reader accessibility, and native OS **IME** input:

| Legacy Web Layer | Replaced By (QualiaDB / Etalon / VibeScript Native) | Verified Owner & Implementation |
|---|---|---|
| CSS Box / Flex / Grid / Transitions | `ui.*` (`ui.theme`, `ui.box`, `ui.row`, `ui.col`, `ui.grid`, `ui.state`, `ui.spring`, `ui.solve`) → Etalon `ZeroHeapUiLayoutTree` (`MAX_UI_NODES = 256`) + `ZeroHeapUiCanvas` | `qualiaDB/crates/vibe/src/stdlib_v2/ui_vec_surface.rs`, `qualiaDB/crates/vibescript-abi/src/ui_vec_sdk.rs`, `webizen-ua-os/src/vibe_etalon_ui.rs` |
| SVG Paths / Booleans / Gradients | `vec.*` (`vec.circle`, `vec.rect`, `vec.path`, `vec.polygon`, `vec.boolean`, `vec.gradient`, `vec.to_svg`) → `hypermedia.locus` + `anyrender::Scene` (`kurbo` / `peniko`) | `vibe/src/stdlib_v2/ui_vec_surface.rs`, `webizen-os-shell/src/components/vibe_etalon_renderer.rs` |
| CSS `@font-face` / `direction` | `type.*` (`type.resolve_stack`, `type.measure`) + 32-script / 50+ language N3 ontology + `vendor/fonts/` SIL OFL-1.1 font loader (`13px` base at `100%`) + GPU MSDF glyph atlases (`VEC-17`) | `webizen-os-shell/src/state/font_library.rs`, `vendor/fonts/` |
| CSS Shaders / Canvas / WebGL hacks | `surface.*` & `scene3d.*` (`surface.shader_fill`, `surface.viewport_10d`, `surface.diegetic_quad`, `scene3d.camera`, `scene3d.light`, `scene3d.instance_pga`, `scene3d.backend_profile`) | `vibescript-abi/src/effects.rs` (`TargetProfileMask::ALL_TRI_TARGET_3D`), `etalon-render::prism_webgl2` |
| `vello-hybrid` (CPU strip rasterizer) | Full-GPU **`vello`** compute shader renderer (`vector-compute-renderer` + `vector-compute-shaders` + `vector-gpu-render-adapter` on Etalon Vulkan/DX12/Metal) | `webizen-os-shell/Cargo.toml`, `Aether/packages/native` |

### Tri-Target 3D Coverage (`TargetProfileMask::ALL_TRI_TARGET_3D`)
- **`TargetProfileMask`** (`qualiaDB/crates/vibescript-abi/src/effects.rs`) explicitly declares `NATIVE_DESKTOP`, `GPU_COMPUTE`, `WEBGPU_WASM`, `WEBGL2_WASM`, and `ALL_TRI_TARGET_3D`.
- **`scene3d.backend_profile`** negotiates identical VibeScript UI and 3D `.10d` v2 (`HOLO` `0x0306`) descriptions across:
  1. **Native Desktop & Appliance GPUs (`native-vulkan`, `native-dx12`, `native-metal`)**: Full WGSL compute + `< 32`-step `.10d` v2 `HOLO` raymarching via Prism SPIR-V / HLSL / MSL.
  2. **Browser WebGPU WASM (`webgpu-wasm`)**: Validated WGSL compute & `Rgba16Float` HDR linear `CIE 1931 XYZ -> Rec.2020 -> AgX` rendering.
  3. **Mobile & Compatibility WebGL2 WASM (`webgl2-wasm`)**: Prism-translated GLSL ES 3.00 (`etalon-render::prism_webgl2`, `#version 300 es`, `<= 14` texture units) with fragment-shader fallback where compute shaders are unavailable.

---

## 2. Full-GPU `vello` Compute Renderer, `Q42EMF64` HUD Substrate & `.vibe` Shell Chrome

- **Full-GPU Compute Vector Pipeline (`vector-compute-renderer` & `vector-compute-shaders` in `hypermedia-production`):** Replaces CPU-strip `vello-hybrid` rasterization with full-GPU compute path tiling, flattening, coarse/fine rasterization, and 16-bit HDR (`Rgba16Float`) story/chart/karaoke/CMYK overlays composited directly through `aether_native::EtalonVectorDelegate`.
- **Declarative `.vibe` Shell Chrome (`webizen-os-shell/assets/`):**
  - `home-vibe-ui.vibe`: Calm, zero-jargon offline Home Sanctuary layout solved via `vibe::eval_cell` → Etalon `ZeroHeapUiLayoutTree` → `ZeroHeapUiCanvas`.
  - `shell-chrome.vibe`: Declarative frameless `34px` `WindowTitlebar`, left `HaloBar` rail sections, 8-petal `GlobalContextOrb` radial layout, and footer motto evaluating onto `EtalonEmfUiSubstrate` (`Q42EMF64` 64-byte `EmfFieldCell` + 96-byte `HolographicNodeGpu`).
- **GPU `EtalonVectorDelegate` Rendering (`src/components/vibe_etalon_renderer.rs`):**
  - `VibeEtalonCanvasDelegate` and `VibeChromeBarDelegate` paint backdrop, ambient harmonic rings, solved rounded cards, accent hairlines, hover highlights, and keyboard focus rings directly into `anyrender::Scene` with zero CSS gradients or box shadows.
  - Transparent AccessKit + Parley text overlays sit 1:1 over GPU-painted targets for screen readers, `Tab`/`Enter`/`Escape` keyboard navigation, and native OS IME (`WindowEvent::Ime`).
- **Performance & Responsiveness Overhaul:**
  - Removed per-pointer-event `arm_window_commands` / `bridge.sync_from_state` mutex/allocation stalls (`app.rs`), cached `compile_vibe_ui_to_etalon` by `(vw, vh, preset, corner_px)` (`vibe_etalon_surface.rs`), eliminated VirtualDOM re-renders on hover/focus by updating GPU snapshot state directly, and replaced negative-line CSS Grid on `.shell` / `.stage-wrap` with explicit 3-band Flexbox framing (`shell.css`).
  - Restored full GPU-animated 3D **`HoloGlyphIcon`** widgets (`holo_glyph.rs`: `EtalonVectorWidget` + `etalon-vibe` 10D→3D projection + Verlet spring-damper kinetics).

---

## 3. 100% Offline Human-Rights Sanctuary, `.p64` Modular Model Library & Local Voice (`0` Bytes Egress)

- **Modular `.p64` Model Library (`qualia-core-db/src/inference/p64_model_library.rs`):**
  - Retires `.gguf` as a primary runtime format in favor of page-aligned `.p64` containers (`P64ModelRegistry::with_builtin_families()`, `P64ModelFamily`, `P64MicroProfile` for tiny `.p64` biosphere/fauna/asset micro-containers).
  - Restored the `ARCH_GEMMA4` generic-decode fail-closed guard in both `etalon-model/src/inference/hyperparams.rs` (`77/77` tests passed) and `qualia-core-db/src/inference/gguf_sharder/hyperparams.rs`.
- **LLM Package Ontology, Local/Remote Switchboard & Fail-Closed ABAC (`core-ontologies/llm-inference-packages.n3`, `webizen-ua-os/src/llm_management.rs`):**
  - Defines 7 ontological inference package classes (including `pkg:TinyAssetMicroP64`), 11 capabilities, and 6 purposes, paired with Local/Remote group master switches, fail-closed ABAC ACLs, and per-vault `.q42` grounding toggles.
  - `invoke_environment_agent` queries `P64ModelRegistry`, probes real `.p64` files on disk (`~/.webizen/models/{model_id}.p64`), runs real offline `.q42`/N3 semantic grounding matches over permitted vaults, and reports honestly when a `.p64` weight file is not yet placed on disk (`0` bytes network egress).
- **Webizen Sentinel Guardianship Harness & Local 16 kHz PCM Voice DSP (`sentinel_harness.rs`, `local_voice_assistant.rs`):**
  - Enforces UN CRC / CRPD guardianship rules, age-appropriate UI directives, and fail-closed hard-mute privacy gates.
  - Local Voice Assistant provides deterministic 16 kHz mono PCM Voice Activity Detection (`evaluate_pcm_vad_frame`: RMS energy, peak dBFS, zero-crossing rate) bound to offline `.q42` grounding with `0` bytes external egress.

---

## 4. Universal 32-Script Font/Language Ontology, Personalisation Studio & Native Poet Bridge

- **32 Bundled SIL OFL-1.1 Fonts (`vendor/fonts/`, `13px` Base) & 32-Script / 50+ World & Indigenous Language N3 Ontology (`src/state/font_library.rs`):** Full UAX #9 BiDi (`LTR`/`RTL`), CJK, Indic, Arabic Kashida, and First Nations orthography support across Parley text shaping and GPU MSDF glyph atlases (`VEC-17`), plus custom BCP-47 adder.
- **"Make It Yours" Personalisation Studio & 10 Studio Themes (`src/state/personalisation.rs`, `src/components/theme_css.rs`):** Live customization of workspace title, footer motto, accents, backdrop atmosphere, glass material, corner geometry, density, and rail placement persisted to `~/.webizen/personalisation.json`, with 10 IP-clean studio themes bridged live into `PoetWorkbench`.
- **Clean Mode & Ontological Multi-Register Help (`src/components/dev_inspector.rs`):** Developer explanations stay hidden by default and surface on demand via a floating ontological N3 container supporting `Plain | Novice | Technical | Minimal` registers and multiple languages.
- **Native Poet & Synth Studio Bridge (`poet`, `src/components/volumes/poet_synth.rs`):** Full `PoetWorkbench` mounted natively (1,186 Synth morphisms, `.hmc` open/verify/edit/repack, 20 modular `.pcon.json` DCC panels, 16 manifolds, `92/92` tests) with the Vibe→Etalon GPU & Tri-Target 3D Studio status bridge.

---

## 5. Verification Summary (`2026-12-10`)

| Crate / Target | Command | Observed Result |
|---|---|---|
| `vibescript-abi` | `cargo test -p vibescript-abi --lib` | **13 passed, 0 failed** (including `tri_target_3d_mask_covers_native_webgpu_and_webgl2`) |
| `vibe` (`ui_vec_surface`) | `cargo test -p vibe --lib ui_vec_surface` | **3 passed, 0 failed** (`ui.grid`/`ui.solve`, `vec.*`/`vec.to_svg`, `type.resolve_stack` RTL, `scene3d.backend_profile` tri-target) |
| `etalon-model` | `cargo test -p etalon-model` | **77 passed, 0 failed** (`ARCH_GEMMA4` fail-closed guard verified) |
| `etalon-inference-kernel` | `cargo test -p etalon-inference-kernel` | **105 passed, 0 failed** |
| `qualia-core-db` (`.p64` library) | `cargo test -p qualia-core-db --lib p64_model_library` | **Passed** |
| `webizen-ua-os` | `cargo test -p webizen-ua-os --lib vibe_etalon_ui` & `local_voice_assistant` | **3 passed, 0 failed** (`home-vibe-ui.vibe`, `shell-chrome.vibe`, offline `.q42` voice + 440 Hz PCM VAD) |
| `webizen-os-shell` | `cargo build --profile webizen-desktop --bin webizen-os-shell` | **Succeeded (0 errors, 0 warnings)** on full-GPU `vello` compute renderer |
