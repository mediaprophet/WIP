# Zero-CSS VibeScript + Etalon GPU UI, Full-GPU Vector Compute & Offline `.p64` Sanctuary Architecture

**Copyright (c) 2026 Timothy Charles Holborn**  
**License:** Attribution-NonCommercial-NoDerivatives 4.0 International (`CC BY-NC-ND 4.0`) + Permissive Commons (`PC-PAYDOWN-1.0`)

---

## 1. Zero-CSS VibeScript UI, Vector, Typography & Tri-Target 3D Standard Library

`qualiaDB/crates/vibe/src/stdlib_v2/ui_vec_surface.rs` and `qualiaDB/crates/vibescript-abi/src/ui_vec_sdk.rs` provide the native Zero-CSS UI and vector graphics substrate across the Webizen habitat:

- **Declarative Namespaces (`ui.*`, `vec.*`, `type.*`, `surface.*`, `scene3d.*`):** Replaces CSS stylesheets and static browser DOM styling with checked VibeScript layout trees (`etalon_render::ui_canvas::ZeroHeapUiLayoutTree` up to `MAX_UI_NODES = 256`), Flexbox/Grid/Spring constraints, 2D/3D vector paths, boolean geometry, Oklab/spectral gradients, and live `.10d` v2 (`HOLO` `0x0306`) viewports.
- **Tri-Target 3D Backend Negotiation (`TargetProfileMask::ALL_TRI_TARGET_3D`):** Compiles identical VibeScript UI and 3D scene descriptions across:
  1. **Native Desktop & Appliance GPUs** (`Vulkan`, `DX12`, `Metal` via `etalon`);
  2. **Browser WebGPU WASM** (`Rgba16Float` HDR linear `CIE 1931 XYZ -> Rec.2020 -> AgX`);
  3. **Mobile & Compatibility WebGL2 WASM** (`etalon-render::prism_webgl2`, `#version 300 es`, `<= 14` texture units).

## 2. Full-GPU `vello` Compute Renderer & `Q42EMF64` HUD Substrate

- **Full-GPU Compute Vector Pipeline (`vector-compute-renderer` & `vector-compute-shaders` in `hypermedia-production`):** Replaces CPU-strip `vello-hybrid` rasterization with full-GPU compute path tiling, flattening, coarse/fine rasterization, and 16-bit HDR (`Rgba16Float`) story/chart/karaoke/CMYK overlays composited directly through `aether_native::EtalonVectorDelegate`.
- **Declarative `.vibe` Shell Chrome (`webizen-os-shell`):** Home Sanctuary (`home-vibe-ui.vibe`), custom frameless `34px` `WindowTitlebar`, `HaloBar` (`shell-chrome.vibe`), and `GlobalContextOrb` evaluate directly onto `EtalonEmfUiSubstrate` (`Q42EMF64` 64-byte `EmfFieldCell` + 96-byte `HolographicNodeGpu`), preserving Parley + AccessKit accessibility, native OS IME, and 3D animated `HoloGlyphIcon`s.

## 3. Universal 32-Script Font/Language Ontology & Personalisation Studio

- **32 Bundled SIL OFL-1.1 Fonts (`vendor/fonts/`, `13px` Base) & 32-Script / 50+ World & Indigenous Language N3 Ontology:** Full UAX #9 BiDi (`LTR`/`RTL`), CJK, Indic, Arabic Kashida, and First Nations orthography support across Parley text shaping and GPU MSDF glyph atlases (`VEC-17`).
- **10 Studio Themes & Clean Mode:** Ships 10 IP-clean studio themes bridged live into `PoetWorkbench`, "Make It Yours" Personalisation Studio (`~/.webizen/personalisation.json`), and ontological N3 multi-register (`Plain | Novice | Technical | Minimal`) Help tooltips.

## 4. 100% Offline `.p64` Sanctuary AI & Local PCM Voice Activity Detection (`0` Bytes Egress)

- **Modular `.p64` Model Registry (`P64ModelRegistry`, `P64MicroProfile`, `TinyAssetMicroP64`):** Enforces fail-closed `ARCH_GEMMA4` architecture guards, ABAC capability leases, and `.q42` semantic graph grounding inside the local Sanctuary vault without cloud telemetry.
- **Local 16 kHz PCM Voice Assistant (`local_voice_assistant.rs`):** Deterministic RMS/dBFS/zero-crossing-rate Voice Activity Detection and local speech pipeline operating with zero external network egress.
