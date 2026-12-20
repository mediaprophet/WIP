# Master Systems Plan: State-of-the-Art Scalable Spatiotemporal Synthesis, Rendering & Presentation
**Phone (`H0`/`H1`) to Multi-Screen, Multi-GPU & Networked Large-Format Rigs (`H5`/`H6`) — Zero Master Degradation, First-Principles `.emf`/`.m64`/Cohort Physics, Anti-Half-Done Governance & Cloud/Local Parallel Execution**

- **Document Status:** Master Architecture & Cloud-Assignable Work Specification (v2.2 — Reconciled with Nomenclature/Lexicon v1.9 & Rendering/Physics Pipeline Audit Spec v1.3)
- **Date:** 20 December 2026 (`Australia/Sydney`)
- **Companion Documents:**
  - Work-Packet Ledger: [`docs/sota-render-work-packets.json`](sota-render-work-packets.json) (`WP-SOTA-01`..`WP-SOTA-22`, including `WP-SOTA-12B` & `WP-SOTA-13B`)
  - v1.9 / v1.3 Reconciliation & Frozen Cross-Agent ABIs: [`docs/V1.9-V1.3-RECONCILIATION-BRIDGE.md`](V1.9-V1.3-RECONCILIATION-BRIDGE.md)
  - Disjoint Local-Agent Handoff: [`docs/DISJOINT-LOCAL-WORK-HANDOFF.md`](DISJOINT-LOCAL-WORK-HANDOFF.md)
  - Normative Specs Archive: [`docs/specs/`](specs/)
- **Target Ecosystem Branches:** `0.0.41.6` (`qualiaDB`, `etalon`, `hypermedia-production`, `synth`, `anvil`, `poet`, `webizen-website`), `dual-stack-native-v1` (`webizen-browser`), `wp5-aether-chrome-polish` (`Aether`), `main` (`WIP`, `ecopunk`, `cotter-bend-river`, `vibe-script`, `license`)
- **Governance & Licensing:** Copyright (c) 2026 Timothy Charles Holborn — `CC BY-NC-ND 4.0` aligned with `mediaprophet/license` finite-recoupment commercial licensing (`PC-PAYDOWN-1.0`, free for natural persons); strict MPL-2.0 isolation boundary preserved for `chora`. Human-rights, fiduciary, guardianship, human-agency, anti-dissociative (`STEM-E`/`STEP`/`CTH`/`SPP`/`HMC`/`QCF`), and non-weaponized engineering terminology exclusively.

> **Why This Plan Exists (Grounded in Forensic Code Audit — December 2026)**
> Current 3D renders lag behind Unreal Engine 5 and Blender Cycles/EEVEE for two coupled reasons:
> 1. **Technical gaps in the live renderers:** `webizen-browser` (`dual-stack-native-v1`) samples zero textures, has zero shadows/AO/tone-mapping, and decimates meshes with hole-punching `step_by` skipping; `PortalGpu` (`qualiaDB`/`etalon-render`) runs a single-merged-mesh, single-sun, 2-cascade `<=1024²` shadow, directionless scalar-probe forward renderer; `synth`/`hypermedia-production` drop texture dependencies across chained `.10d` morphisms and collapse multi-part materials during `simplify`.
> 2. **Process failure ("Half-Done Island Modules"):** Significant graphics work (`ibl_cubemap.rs`, `Csm4ShadowUniform`, `cluster_light.wgsl`, `deferred_resolve.wgsl`, `MeshSlabArenaGpu`, `IndirectCullPipelineGpu`, `foliage_lod.wgsl`, `impostor_parallax.rs`, `output_adaptation_out01_06.wgsl`, 256 WESL functions) was written, unit-tested in isolation, and declared complete **without ever being wired into the live frame loop or visually verified against rendered pixels**, while silent fallbacks (`1x1` neutral textures, `pbr_neutral_v1` bloom override, 2D fog labeled "SDFGI") masked broken visuals.
>
> This plan solves **both** the state-of-the-art graphics systems architecture **and** the mechanical anti-half-done verification + higher-level escalation governance required so cloud sessions deliver true production quality.

---

## 1. Non-Negotiable Systems Design Invariants

1. **Master Immutability ("Phone Authors, Any Display Rig Presents"):**
   - The canonical Master (`.hmc` bundle containing `.vibe` recipes, `.q42` semantic graph, `.10d` v2 lossless geometry/meshlet DAG, `.m64` strata, `.emf` spectral fields, procedural Material DAGs, tiled mip-pyramid textures, and `.qac` spatial audio) is **never** downsampled, decimated, or flattened to match the authoring device's GPU.
   - Hardware constraints (`H0`–`H6`) act strictly as **read-only runtime streaming & shader specialization views** over the immutable Master (or provenance-signed derived caches).
2. **One Unified Scene Render Graph (`EtalonSceneGraph`):**
   - `webizen-browser`, `QualiaPortal`, `Poet`, `Synth preview`, multi-monitor/multi-GPU workstations, and networked large-format auditorium/wall/dome rigs all execute **one shared Etalon Scene Render Graph** parameterized by `(AnvilHwProfile, FidelityTier, OutputAdaptationMode, DisplayRigTopology)`.
   - Forked toy renderers (untextured `viewport-webizen-3d`, untextured `previs_gpu.rs`, texture-rejecting `hybrid.rs`) are unified onto `EtalonSceneGraph` or explicitly quarantined as `F0 Diagnostic` (never presented as beauty renders).
3. **Deterministic World-Space First (Seam-Free Across Arbitrary Displays, GPUs & Hosts):**
   - Every time-varying visual effect (water waves, foliage wind, clouds, particles, caustics, animation, Halton/IGN jitter) is a pure function of deterministic `(world_pos, sim_tick_ns, frame_id)` — zero `SystemTime::now()`, zero unseeded RNG, zero per-screen/per-GPU auto-exposure drift across any $N \ge 1$ displays, $G \ge 1$ GPUs, and $K \ge 1$ networked systems.
4. **Zero Silent Fallbacks Under Verification:**
   - Every renderer exposes `ETALON_STRICT_NO_FALLBACK=1`. Under strict mode, any `1x1` neutral texture substitution, unresolved `MAT4`/`MAT5` SHA-256 digest, ignored UV/material section, silent error swallow (`let _ =`), or unplanned tier downgrade **hard-fails the render** with exact diagnostic counts.
5. **No Isolated "Done" Claims:**
   - A graphics feature is **NOT complete** until it is: (a) compiled and Prism-validated, (b) reachable and active inside `EtalonSceneGraph::render_frame`, (c) verified by physical/optical differential probes (not just smoke tests), (d) visually verified via headless rendered beauty + AOV PNG/EXR frames, and (e) signed off by an **independent Verification Agent** (and escalated to a **Principal Architect Agent** on repeated failure or visual shortfall).

---

## 2. End-to-End Architecture: Phone (`H0`) to Arbitrary Multi-Display / Multi-GPU / Networked Rigs (`H6`)

```mermaid
flowchart TD
    subgraph Master["1. Immutable Canonical Master (.hmc / .q42 / .10d v2 / .m64 / .emf / .qac)"]
        M1["Authoring Intent (.vibe recipes, Material DAGs, Scene Graph, N3/Q42 Ontology)"]
        M2["Lossless Geometry Master -> Watertight Meshlet Cluster DAG (MSHL v2, 64-128 tris/cluster)"]
        M3["Surface & Optical Truth (MAT5 BSDF + Procedural DAG + Tiled KTX2/EXR SVT + .emf/.m64)"]
        M4["Kinematics, Ecology & Spatial Audio (SKL2/Morphs, Biome Scatter Rules, .qac Ambisonics/WFS)"]
    end

    subgraph Specialize["2. Anvil Hardware, Multi-GPU & Rig Specializer (H0..H6) + Demand Streamer"]
        S1["Anvil Device & Rig Probe (Per-GPU Caps/VRAM/RAY_QUERY, G GPUs/Host, K Nodes, N Displays)"]
        S2["Frustum & Screen-Error Streamer (Shared Host-RAM CAS -> Per-GPU Visible Meshlets + SVT Tiles)"]
    end

    subgraph Render["3. Single Canonical EtalonSceneGraph (Prism-Validated WGSL/WESL)"]
        R1["Pass 1: GPU Visibility (MeshSlabArena + 2-Phase HZB Occlusion + Meshlet LOD)"]
        R2["Pass 2: Geometry, Terrain & Scatter (Terrain Splat/Triplanar + Foliage/Impostor + GPU PGA Skin)"]
        R3["Pass 3: Lighting, Shadows & GI (Clustered/ReSTIR Lights + CSM4/VSM/RT Shadows + IBL/DDGI/Surfel/PathTrace)"]
        R4["Pass 4: Atmosphere & Water (Sky-Synced Aerial LUT + Froxel Fog + Reflected/Refracted Water)"]
        R5["Pass 5: Optical Camera & Output (CIE XYZ/Rec.2020 -> AgX/PQ -> TAA/MSAA -> OUT-01..07 + Harding < 3Hz)"]
    end

    subgraph Venues["4. Presentation Venues (Zero Re-Authoring, Arbitrary N Displays / G GPUs / K Hosts)"]
        V1["Phone / Browser (H0-H1): 1 screen, 720p-1080p, 512px SVT mips, SH+Sky IBL, 2-CSM"]
        V2["Desktop / Multi-Monitor / Multi-GPU Studio (H2-H6 Local): 1-6+ screens, 1-G GPUs, Zero-Net Fast Path"]
        V3["Networked Multi-Host Walls, CAVEs & Domes (H6-Live): K Nodes x G GPUs -> Arbitrary N Displays, PTP/SoftPace Sync"]
        V4["Distributed Mastered EXR / Audio (H6-Master): Spectral Path Tracing (STU-10) -> Arbitrary Resolution / N-Tile EXR + QAC"]
    end

    Master --> Specialize --> Render
    R5 --> V1
    R5 --> V2
    R5 --> V3
    R5 --> V4
```

---

## 3. Master Asset Architecture (Lossless Across All Authoring Devices)

### 3.1 Geometry: Editable Source + Virtualized Meshlet DAG (`MSHL` v2)
- **Editable Source First:** Parametric `.vibe` geometry, BREP/NURBS/SDF fields, subdivision surfaces, and imported `.glb` assets (with full hierarchy, `JOINTS_0`/`WEIGHTS_0`, animations, morph targets, and multi-UV sets preserved in `qualiaDB/crates/qualia-core-db/src/render/assets/glb.rs`) remain intact.
- **Per-Part Material & Submesh Preservation:**
  - `simplify`, `unwrap_slim`, `compute_mikktspace`, and `compile_10d_pbr` must preserve **every submesh range and material index** (fixing the 47-part → 1-material collapse in `intenteco/cotter-bend-river/source/cotter-bend-river.vibe`).
  - Chained morphisms (`compile_skl2_rig`, `bind_skin_and_morphs`, `compile_ssm1_and_eont_affordances`) must forward `textures` and `material_bindings` verbatim into the output handle so `FilesProducer` writes every referenced `textures/sha256/<digest>` into `.hmc`.
- **Hierarchical Meshlet Cluster DAG (`.10d` `MSHL` v2):**
  - Partition high-res meshes into `64–128` triangle meshlets grouped into a bottom-up simplification DAG with locked boundary vertices (watertight transitions, zero cracks) and exact world-space geometric error `eps_world`.
  - At render time, each GPU computes projected pixel error `eps_px` per cluster group and selects the exact cut matching the tier budget (`<= 4 px` on `H0/H1`, `<= 1 px` on `H3`, `<= 0.5 px` on `H5/H6`).
  - **Result for Multi-Display & Multi-GPU Rigs:** Each GPU / display frustum streams *only* the meshlets intersecting its narrow frustum — enabling everything from multi-monitor desktop workstations to multi-billion-triangle walls, CAVEs, or fulldomes without exceeding any single GPU's VRAM.

### 3.2 Surface & Optical Truth: `MAT5` BSDF + Procedural Material DAG + Sparse Virtual Texturing (SVT)
- **`MAT5` Extended Material Record (backward-compatible superset of `MAT4`):**
  - Core PBR: Linear/Spectral Albedo, MikkTSpace Tangent Normal, Roughness, Metallic, Cavity AO, Emissive.
  - SOTA Optical Layers: **Clearcoat** (`weight`, `roughness`, `normal_scale`), **Subsurface Scattering BSSRDF** (`weight`, `radius_rgb`, `anisotropy`, `thickness_map`), **Sheen** (`color`, `roughness` for velvet/fabric/botanical fuzz), **Anisotropy** (`strength`, `rotation_map` for hair/brushed metal/feathers), **Transmission** (`weight`, `ior`, `attenuation_distance`, `thin_walled`), **Height / Displacement** (`height_map`, `scale`, `bias` for POM on `H2–H3` and displacement on `H4–H6`), plus **Detail Normal/Roughness tiling** at physical world scale (cm-level surface grain).
- **Hybrid Procedural DAG + Tiled SVT Storage inside `.hmc`:**
  - **Procedural Material DAGs** (`hypermedia-production` `surface_procedural_and_bake/material_dag.rs` — Perlin/Simplex/Worley/Voronoi/fBM/warp/erosion/curvature/cavity masks) are stored directly in the Master as compact declarative recipes. Any target device, GPU, or networked render node can cook them at native texel density (`512²` on phone → `4K–16K` for large-format hero close-ups).
  - **Authored / Scanned / Baked Maps** (high-to-low cage bakes from `surface-pbr-studio/src/bake.rs`, photogrammetry, or Colab `Hunyuan3D-2.1` PBR outputs) are stored inside `.hmc` under `textures/svt/<sha256>.ktx2` as **tiled mip-pyramids** (`KTX2` UASTC for fast GPU transcode to BC7/ASTC 4×4–8×8 on `H0–H4`, plus optional 16-bit lossless `OpenEXR` / `.emf` spectral layers for `H5–H6` mastering).
  - **GPU Feedback-Driven Streaming:** The fragment shader writes requested `(texture_id, tile_x, tile_y, mip)` into a compact feedback buffer; the streamer asynchronously pages only visible tiles into the physical GPU atlas.

### 3.3 Mobile-First Authoring Without Degrading the Master
- When a creator opens or edits a world on a phone (`H0`/`H1`):
  - The phone edits the **exact canonical `.vibe` / `.q42` / Material DAG / Scene Graph** (never writing degraded meshes or downsampled PNGs back to the Master).
  - Locally, the viewport streams only coarse meshlets (`<= 4 px`) and mip-tail tiles (`256²–512²`) at smooth interactive frame rates.
  - **Burst Verification / High-Res Bake Offload:** When the creator wants to inspect a 4K cinema proof frame or cook 8K cage/DAG bakes, they can dispatch a signed read-only job to a local desktop peer (over QDNF) or cloud worker (Colab `A1`/`A2` or cloud session) that returns verified preview stills and derived cache artifacts linked by provenance — while the creator's Master remains untouched.

---

## 4. State-of-the-Art Rendering Pipeline & Complete `H0`–`H6` Degradation Matrix

Extending `anvil/crates/anvil-gpu/src/specializer.rs` `AnvilHwProfile` (`H0`–`H5`) with **`H6MultiDisplay`** (topology-agnostic multi-screen, multi-GPU, and networked multi-host presentation — from everyday 2–6 monitor desktops up to arbitrary large-format walls, CAVEs, auditoriums, and domes):

| Pipeline Stage | `H0` WebGL2 / Entry Phone | `H1` Mobile WebGPU | `H2` Desktop iGPU (M-series / APU) | `H3` Discrete Desktop GPU | `H4` Workstation (`RAY_QUERY` / L4) | `H5` Cinema / 4K–8K (`A100`/`H100`) | `H6` Multi-Display / Multi-GPU / Networked Rig (`H6MultiDisplay`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Target Throughput** | 720p–1080p @ 30–60 fps | 1080p @ 60 fps | 1440p @ 60 fps | 4K @ 60 fps | 4K @ 60–120 fps | 4K–8K live / 16K+ offline | **Arbitrary $N \ge 1$ displays across $G \ge 1$ GPUs/host & $K \ge 1$ hosts** (2–6 desktop screens to $N$-panel walls/domes) |
| **Geometry & Culling** | Static LOD2–3; CPU frustum cull | Meshlet DAG (`<= 4 px`); GPU indirect cull | Meshlet DAG (`<= 2 px`); 2-phase HZB cull | Meshlet DAG (`<= 1 px`); `MeshSlabArena` + HZB | Meshlets (`<= 0.75 px`); GPU micro-displacement | Meshlets (`<= 0.5 px`); full displacement | Per-GPU frustum-culled meshlet streaming (`<= 0.5–1 px`) from shared host-RAM Master |
| **Skeletal & Morphs** | GPU 4-bone skinning (max 64 joints) | GPU PGA dual-quat skinning + morphs | GPU PGA skinning + morphs | GPU PGA skinning + morphs + cloth/XPBD | Full PGA + FEM soft-body + hair strands | Full multi-scale `L0`–`L6` rig & continuum | Deterministic `(sim_tick_ns, frame_id)` GPU PGA skinning across all GPUs & hosts |
| **Textures & Materials** | KTX2 ASTC/ETC2 `<= 512²` mips; core PBR | SVT `<= 1K` tiles; PBR + alpha-mask + detail | SVT `<= 2K` tiles; `MAT5` core + POM + clearcoat/SSS | SVT `<= 4K` tiles; full `MAT5` + detail + triplanar | SVT `<= 8K`/UDIM; live DAG cook + full `MAT5` | SVT `<= 16K`/UDIM + 16-bit EXR + `.emf` spectral | Frustum-only SVT tiles per GPU + procedural DAG cooked at each display's native texel density |
| **Direct Lighting** | 1 sun + 4 local point/spot | Clustered Forward+ (32 lights/cell) | Clustered Forward+ (64 lights) + LTC area approx | Clustered / Deferred VisBuffer (256+ lights, LTC area) | Clustered + ReSTIR DI LightTree | Full ReSTIR DI / 4-lane Spectral LightTree | Deterministic world-space Clustered / ReSTIR DI (per-GPU capability-specialized) |
| **Shadows** | 1–2 CSM (`512²–1024²`), 4-tap rotated PCF | 3 CSM (`1024²`), 3×3 PCF + contact shadow | 4 CSM (`2048²`), rotated Poisson PCF + contact | **4 CSM (`2048²–4096²`) / VSM** + PCSS + local atlas | **Hardware RT Shadows (`RAY_QUERY`)** + VSM | Full RT soft area shadows (zero cascade seams) | **RT soft shadows or world-aligned CSM/VSM** (seam-free across adjacent screens) |
| **IBL & Reflections** | SH irradiance + `64²` sky cubemap | Prefiltered sky cubemap (`128²`) + GGX BRDF LUT | Dynamic sky/scene cubemap (`256²`) + half-res SSR | Local reflection probes + full-res SSR + planar water | **Hardware RT Reflections** + cubemap fallback | Multi-bounce RT spectral reflections | **World-space RT reflections + cubemap** (SSR disabled across multi-frustum seams) |
| **Global Illumination & AO** | Probe SH + baked AO map | SH probe grid + half-res 8-tap SSAO | **DDGI probe volume** (low-res) + half-res GTAO | **DDGI / Radiance Cascades** + temporal **GTAO + bent normals** | **RT Surfel GI / ReSTIR GI** + GTAO | Multi-bounce **Spectral Path-Traced GI (`STU-10`)** + SVGF | **World-space DDGI / RT Surfel GI** (live, optional secondary-GPU offload) or **Path-Traced GI** (mastered) |
| **Terrain & Biome Scatter** | 4-layer height-blend terrain; billboards | 4-layer splat + near grass + impostors | 8-layer height-blend + triplanar cliffs + GPU foliage | Full terrain splat + decals + GPU grass/rocks/trees + parallax impostors | + Micro-displacement + dense undergrowth | Full botanical organ hierarchy + SGGX horizon | Deterministically seeded `(world_cell_id)` GPU scatter per frustum |
| **Atmosphere & Water** | Analytic aerial fog + simple wave water | Sky-synced aerial LUT + wave water + cubemap refl | Aerial LUT + height fog + refracted water | **Froxel volumetric fog** + god rays + full `water.wgsl` + SSR | High-res froxel fog + volumetric clouds + RT water | Full 4-lane `.emf` atmospheric & hydro-optics | World-raymarch volumetrics & clouds (zero screen-UV seams across displays) |
| **AA, Color & Output** | FXAA + AgX/PBR-Neutral + sRGB | MSAA 2× or TAA + AgX + bloom | **Catmull-Rom TAA** + AgX + bloom + auto-exp | TAA / MSAA 4× + AgX/ACES + physical bloom + DOF + motion blur + LUT | Temporal upsampling + optical camera + Rec.2020 PQ HDR | Full HDR10/PQ/EXR + `OUT-05` Harding `< 3 Hz` | **Rig-locked hierarchical exposure/LUT + optional 5–10% Overscan** + `OUT-07` bezel/warp/edge-blend |

---

## 5. Topology-Agnostic Multi-Display, Multi-GPU & Networked Multi-Host Architecture (`H6MultiDisplay`)

Most users will run **everyday multi-screen setups (2–6 displays on a single machine, with 1 or more GPUs)**; studios, installations, auditoriums, LED walls, CAVEs, and planetariums scale to **arbitrary $N$ displays across $K$ networked systems**, smaller or larger than 100×4K, with mixed display resolutions, aspect ratios, refresh rates, and heterogeneous GPUs. Never hardcode a fixed display count, resolution, or dome-only assumption.

All configurations share one uniform 3-level hierarchy: **`Rig` → `Host Node (k = 1..K)` → `GPU Adapter (g = 1..G_k)` → `Display / Frustum (n = 1..N)`**.

```mermaid
flowchart LR
    subgraph Control["Control & Sync Plane (In-Process when K=1; QECP/QUIC LAN when K>1)"]
        C["Rig Coordinator (.q42 World State, Live Vibe/Poet Control, Monotonic Clock, 2-Stage Exposure Lock)"]
    end

    Store["Immutable .hmc Master (Shared Host-RAM mmap; P2P LAN QDNF/CAS Replicas when K>1)"]

    subgraph H1["Host 1 (Fast Path: Standalone Multi-Screen / Multi-GPU Workstation)"]
        G1A["GPU 0 (Adapter LUID/UUID): Frustums 1..a, Local GpuResidencyContext"]
        G1B["GPU 1 (Optional 2nd GPU / iGPU): Frustums / Split Tiles / Async DDGI+SVT Offload"]
        G1A <-->|"Timeline Semaphores + DMA-BUF/DXGI/P2P"| G1B
    end

    subgraph HK["Optional Hosts 2..K (Networked Display Nodes or Headless Tile/Bake Workers)"]
        GKA["Node k, GPU 0..G_k: Local GpuResidencyContext, Frustum or Headless Tile Queue"]
    end

    Out["OUT-07MultiFrustumDisplay (Optional Bezel Compensation, Warp Mesh, Edge-Blend, Per-Display 3D LUT)"]
    Sync["Sync Ladder: Local VSync/SwapGroup -> Hardware Genlock -> PTP (IEEE-1588) -> SoftPace LAN"]
    Audio["Spatial Audio Host (.qac Stereo / 5.1 / Ambisonics / WFS -> Arbitrary Speaker Array)"]

    C -->|"K=1: Zero-Copy In-Process | K>1: <=2 KiB FrameSyncPacket"| H1
    C -->|"<=2 KiB FrameSyncPacket (QECP + CRY-02)"| HK
    Store -.->|"Shared mmap (Zero Duplicate RAM)"| H1
    Store -.->|"Content-Addressed Chunk Sync (QDNF/CAS)"| HK
    H1 & HK --> Out --> Sync
    C --> Audio
```

### 5.1 Declarative Display Rig Manifest (`display-rig.q42.yaml`) — Zero Hardcoded Scale
- Decouples physical display, GPU, and host topology from scene assets for **any $N \ge 1$ displays, $G \ge 1$ GPUs/host, and $K \ge 1$ hosts**:
  - **Host & GPU inventory:** Declared or auto-probed hosts (`node_id`, QECP public key, LAN/RDMA endpoint), per-host GPU adapters (`pci_bus_id` / `luid` / `device_uuid`, `AnvilHwProfile`, VRAM budget, `MultiGpuStrategy`), and display-to-GPU wiring.
  - **Per-display optical geometry:** Physical 3D pose & dimensions, bezel compensation (for flat/curved multi-monitor desks and LED walls), asymmetric off-axis frustums or spherical/cylindrical sectors (`OUT-02` + `OUT-07MultiFrustumDisplay`), optional projector geometric warp mesh & soft-edge photometric blend + black-level lift mask (disabled with zero cost on direct-view monitors!), and per-display 3D color calibration LUT + transfer curve (`sRGB` / `DCI-P3` / `Rec.2020 ST-2084 PQ` / `HLG`).
  - **Zero-overhead common case ($K = 1, G = 1, N \in [2..6]$):** Bypasses all networking, serialization, warp meshes, and edge-blending; runs multi-frustum passes in one process against one shared `GpuResidencyContext`.
  - One-click switching between single screen, 2–6 monitor desk rig, dual-GPU studio workstation, curved LED wall, CAVE, or arbitrary large-format dome — **zero edits to the creative Master**.

### 5.2 Multi-GPU Architecture & Implications ($G > 1$ GPUs per Host)
Workstations and large-format render nodes frequently contain multiple GPUs — either homogeneous (dual/quad discrete GPUs) or heterogeneous (discrete RTX/RDNA GPU + integrated GPU driving auxiliary monitors). Etalon enforces strict multi-adapter correctness:
1. **Shared Host-RAM Master, Per-Adapter `GpuResidencyContext`:**
   - Etalon `Device`, `Queue`, `Buffer`, and `Texture` handles are strictly scoped to a single physical GPU adapter (`adapter_id` / LUID / UUID). A resource created on GPU A is **never** bound into a pass on GPU B.
   - The immutable `.hmc` Master, meshlet CPU index, procedural Material DAGs, and SVT compressed tile cache are **memory-mapped once in shared host RAM** (zero CPU RAM duplication across GPUs). Each GPU maintains its own VRAM-local `GpuResidencyContext` (meshlet slab, SVT physical page atlas, IBL cubemap, DDGI probe grid, temporal history) driven by identical deterministic frame seeds.
2. **Four Explicit `MultiGpuStrategy` Modes (Naive AFR Disallowed):**
   - `PerDisplayAffinity` *(default)*: Each GPU renders the display frustum(s) physically wired to its scanout outputs for zero-copy local presentation.
   - `CrossAdapterPresent`: When a lower-tier GPU (e.g., iGPU) drives a secondary monitor while a discrete GPU does the heavy rendering, the primary GPU renders that frustum and transfers the finished surface via explicit cross-adapter **DMA-BUF / DXGI shared handle / Vulkan external memory (`VK_KHR_external_memory`) / PCIe P2P copy** to the scanout GPU.
   - `SplitFrameTile`: For ultra-high-resolution displays or multi-GPU speed scaling on fewer screens than GPUs, dynamically partitions a frustum into screen-space tiles weighted by each GPU's measured `ema_gpu_ms`, with guard-band overlap and borderless composite.
   - `HeterogeneousOffload`: Dedicates the primary GPU to real-time presentation while secondary GPU(s) asynchronously compute **DDGI probe radiance updates, Procedural Material DAG cooking, KTX2/SVT tile transcode, XPBD/continuum simulation, or offline spectral path-tracing tiles**.
   - **Why Naive AFR (Alternate-Frame Rendering) Is Rejected:** AFR breaks temporal state (Catmull-Rom TAA, temporal GTAO, DDGI convergence, motion vectors), duplicates full temporal history across GPUs, and adds multi-frame latency.
3. **Cross-GPU Synchronization & Asymmetric Graceful Downgrade:**
   - Intra-host cross-GPU ordering uses hardware **Timeline Semaphores (`VK_KHR_external_semaphore` / DX12 Shared Fences / Metal `MTLSharedEvent`)** so all GPUs finish and present coherently.
   - Each GPU is independently probed by `Anvil` (`H1`–`H5`): a heterogeneous machine (e.g., `H4` discrete GPU + `H2` secondary GPU) can specialize per-GPU shader cost while locking **world-space lighting, global exposure, white balance, and simulation tick** so adjacent screens never diverge.

### 5.3 Multi-System Networked Architecture & Implications ($K > 1$ Hosts)
When scaling across multiple networked machines (LAN / 10–100 GbE / RDMA / QDNF) — whether driving distributed physical displays or pooling remote machines as headless render/compute nodes:
1. **Strict Control-Plane vs. Data-Plane Separation:**
   - **Control Plane (`<= 2 KiB/frame`):** The Rig Coordinator broadcasts a compact deterministic `FrameSyncPacket` (`frame_id`, `target_present_tai_ns`, `sim_tick_ns`, `rig_root_pga_motor`, `halton_jitter_idx`, `global_exposure_ev`, `global_sun_sky_state`, `scene_mutation_seq`, `qecp_session_mac`) over QUIC / UDP multicast. Display hosts render locally from the content-addressed Master — keeping sync traffic `< 1 Mbps/node` at 60–120 Hz whether $N = 2$ or $N = 200+$.
   - **Data Plane (Content-Addressed P2P Chunk Sync & Optional Tile Return):** Immutable SHA-256 `.hmc`/`.10d`/`.q42`/SVT chunks replicate on demand or pre-warm via peer-to-peer LAN **QDNF / CAS mirror / NVMe-oF** (eliminating a single-host I/O bottleneck as $K$ grows). Only **headless render/compute offload nodes** (`HeadlessTilePool`) stream compressed tile payloads (16-bit EXR / BC7-ASTC SVT / DDGI irradiance updates) back to the presenting host.
2. **Two-Stage Hierarchical Global Exposure & Tone-Map Lock:**
   - **Stage 1 (Intra-Host):** Each GPU computes a `256-bin` luminance histogram (`1 KiB`) and reduces it locally into one host histogram.
   - **Stage 2 (Inter-Host):** Each host sends its `1 KiB` histogram to the Coordinator, which reduces across all $K$ hosts into one unified `(exposure_ev, white_balance_rgb, bloom_threshold)` with smooth temporal EMA + `OUT-05` Harding `< 3 Hz` flash guard, broadcast for `frame_id + 1`. Per-screen/per-GPU auto-exposure is **forbidden** across linked displays.
3. **Seam-Elimination & Clock-Sync Degradation Ladder:**
   - **World-Space Shading Over Screen-Space Shortcuts:** Across multi-frustum boundaries, SSR and screen-Y fog are **disabled** and replaced by **world-space RT reflections + cubemap**, **world-space DDGI / RT Surfel GI**, **RT shadows / world-aligned CSM/VSM**, and **3D world-ray volumetric atmosphere/clouds**.
   - **Optional Overscan Guard-Band (5–10%):** Enabled for warped/edge-blended or seamless-seam frustums so spatial post-passes (bloom, GTAO, DOF, TAA, warp resampling) sample true neighboring radiance before crop/blend.
   - **Clock & Swap Sync Ladder:** Automatically picks the strongest available sync: Hardware Genlock (`Quadro Sync` / `FirePro S400` / `SMPTE ST 2059`) → **IEEE-1588 PTP (`ptp4l`) software swap barrier** → **LAN RTT-calibrated phase lock (`SoftPace`)** for commodity Ethernet multi-machine desks.
4. **Failure Isolation, Straggler Handling & Post-Quantum Security:**
   - **Configurable `ClusterSyncPolicy`:** `StrictGenlock` (wait up to `deadline_ms`, hold last frame cleanly on drop so displays never tear), `SoftPace` (interactive multi-machine studios where a lagging secondary box never stalls the primary workstation), and `HeadlessTilePool` (work-stealing tile queue that automatically reassigns tiles to surviving GPUs/hosts if a networked worker disconnects).
   - **Mutual `QECP` (`Ed25519 + ML-DSA-87`) & `CRY-02` Security:** Every networked host authenticates mutually over encrypted QUIC / `CRY-02` PQ sessions; remote render nodes hold **read-only Master leases** and cannot mutate the creator's Sanctuary Master.
   - **Dual Mode (`H6-Live` & `H6-Master`):** Supports both real-time interactive multi-screen/multi-GPU/networked playback (`H6-Live`) and distributed offline spectral path-traced mastering (`H6-Master` via `STU-10` + `OUT-02`/`OUT-07` + `OUT-05` Harding `< 3 Hz` compliance + `.qac` arbitrary-channel spatial audio).
   - **Telemetry:** `ClusterSyncTelemetry` logs per-GPU frame time, cross-GPU copy latency, per-node RTT, clock skew (`us`), barrier waits, and reassigned tiles into `render_pass_trace.json`.

---

## 6. Anti-Half-Done Verification, Redirect & Higher-Level Escalation Protocol

> **Hard Rule:** No agent may ever again claim "100% complete" based on isolated module compilation, `pub use` re-exports, or passing unit tests while the live viewport stays flat or silently falls back to `1x1` default textures.

### 6.1 Six Mechanical Defenses Against Half-Done Work

| Half-Done Failure Mode | Automated Catch Mechanism | Mandatory Failure Action |
| :--- | :--- | :--- |
| **1. Unwired "Island Modules"** (e.g., `ibl_cubemap.rs`, `cluster_light.wgsl`, `Csm4` written but never called by `PortalGpu`) | **Live-Graph Reachability Check (`G2`):** Automated static + runtime pass-trace manifest (`render_pass_trace.json`) emitted by `EtalonSceneGraph::render_frame` listing every GPU pass actually executed, bound texture/buffer IDs, and draw/dispatch counts. | **AUTO-FAIL** if the packet's claimed pass/shader does not appear with `dispatches > 0` or `draws > 0` in `render_pass_trace.json`. |
| **2. Silent Fallback Masking** (e.g., `resolve_map` binding `1x1` neutral textures, `bloom.wgsl` reverting to `pbr_neutral_v1`, `let _ =` swallowing errors) | **Strict No-Fallback Mode (`ETALON_STRICT_NO_FALLBACK=1`, `G3`):** Telemetry counters (`neutral_texture_fallbacks`, `missing_sha256_digests`, `dropped_materials`, `strided_decimations`, `swallowed_gpu_errors`) must equal **0** on target profile renders. | **HARD ABORT** with exact asset/material/shader location; cannot pass QA. |
| **3. Cargo-Cult Naming / Fake Physics** (e.g., 2D screen-Y fog named "SDFGI froxel", flat 2-color gradient called "IBL") | **Optical & Physical Differential Probes (`G3`):** Mandatory deterministic probe scenes: (a) **Mirror Sphere IBL Probe** (pixel variance & horizon/sun reflection check — fails on flat scalar probes); (b) **Cornell Color-Bleed GI Probe** (occluded white wall next to lit red wall must receive real red bounce luminance delta `> 0.04` linear); (c) **Shadow & Contact Grounding Probe** (occluded shadow luminance ratio + contact shadow continuity); (d) **2×2 Multi-Frustum Seam Probe** (pixel delta along adjacent clipped frustum seams `< 1 LSB` in 8-bit / `< 0.002` linear). | **REJECT & ESCALATE** to Principal Architect if implementation uses a fake shortcut instead of the true physical algorithm. |
| **4. Uninspected "Compiles = Done" Visuals** | **Mandatory Multi-AOV Visual Evidence Bundle (`G4`):** Every visual packet must run a headless render (Mesa Vulkan `lavapipe` on CPU cloud VMs, or native GPU / Colab `A1`/`A2`) producing `beauty.png`, `albedo.png`, `normal.png`, `roughness_metallic.png`, `ao.png`, `shadow.png`, `indirect_gi.png`, and `lod_heatmap.png`, visually inspected via `view_file` by a **separate Verification Agent** (never self-approved by the author!). | **REDIRECT** with exact pixel/AOV defects and required shader/asset fixes. |
| **5. Lossy Master Degradation** (e.g., `simplify` flattening 47 materials to 1, `skl2` dropping `textures`) | **Master Bit-Integrity & Provenance Gate (`G5`):** Inspects compiled `.hmc` / `.10d` binary headers: verifies every `MAT4`/`MAT5` non-zero texture digest exists in `.hmc`, `submesh_material_count >= authored_part_count`, `lod0_tri_count == master_tri_count`, and source `.vibe`/DAG files are intact. | **AUTO-FAIL** before PR/commit. |
| **6. Scope Creep / Hidden Open Gaps** | **Machine-Readable Ledger ([`sota-render-work-packets.json`](sota-render-work-packets.json)):** Every packet tracks `status` (`OPEN` / `IN_PROGRESS` / `QA_REVIEW` / `REDIRECTED` / `ESCALATED` / `ACCEPTED`), `redirect_count`, `evidence_paths`, and `reviewer_verdict`. | No phase can close while any constituent packet is `< ACCEPTED`. |

### 6.2 Three-Tier Agent Governance & Automatic Higher-Level Escalation

```mermaid
flowchart TD
    Pick["Cloud Session Picks Next OPEN Packet from sota-render-work-packets.json"]
    Impl["Tier 1: Implementation Worker (Scoped Packet, Exact Owned Files)"]
    Auto["Automated Gates G1-G3 (Build + Prism + Reachability + Strict No-Fallback + Physics Probes)"]
    QA["Tier 2: Independent Adversarial QA Reviewer (Fresh Subagent, Visual AOV Inspection)"]
    Esc["Tier 3: Principal Graphics Architect Escalation (Strongest Reasoning Model 'pro')"]
    Done["Status = ACCEPTED -> Commit, Push Branch/PR, Update Online Ledger"]

    Pick --> Impl --> Auto
    Auto -->|"Fail"| CheckRetry{"Redirect Count >= 2 or Shortcut Proposed?"}
    Auto -->|"Pass"| QA
    QA -->|"PASS (SOTA Bar Met)"| Done
    QA -->|"REDIRECT (Defect List)"| CheckRetry
    CheckRetry -->|"No (1st Redirect)"| Impl
    CheckRetry -->|"Yes (>= 2 Fails / Visual Shortfall / Cross-Repo ABI)"| Esc
    Esc -->|"Binding Architectural Remediation Directive"| Impl
```

**Mandatory Triggers to Call In the Higher-Level Principal Architect (`pro` / Frontier Model):**
1. **Repeated Failure (`redirect_count >= 2`):** A worker fails automated gates or visual QA twice on the same packet.
2. **Passes Tests, Fails Visual SOTA Bar:** The QA Reviewer inspects rendered `beauty.png` + AOVs and sees flat/plastic shading, harsh shadow aliasing, noise/fireflies, blurry textures, seam discontinuities, or unnatural foliage despite green tests.
3. **Shortcut / Fallback Proposal:** A worker attempts to mark a requirement "N/A", substitute a 2D heuristic for a 3D algorithm, or disable strict-mode checks to get a green build.
4. **Cross-Repo Contract / ABI Change:** Any modification touching binary container layouts (`MAT5`, `MSHL` v2, `.hmc` SVT), Anvil `H0–H6` override constants, multi-GPU residency contracts, or the `H6MultiDisplay` networked sync wire protocol across multiple repositories.

When escalated, the **Principal Architect** must:
- Inspect the rendered PNGs/AOVs + shader/Rust code directly (never rely on worker summaries),
- Write a **Binding Remediation Directive** specifying the exact mathematical model, shader binding layout, pass order, or asset fix,
- Record the directive in the packet's `escalation_log` inside `docs/sota-render-work-packets.json` so the worker executes it without guessing.

---

## 7. Complete Cloud-Assignable Work Packet Breakdown (`WP-SOTA-01` .. `WP-SOTA-22`)

Every packet is sized for **1–2 focused cloud sessions**, has disjoint file ownership, and specifies hard mechanical + visual acceptance criteria. Machine-readable definitions live in [`docs/sota-render-work-packets.json`](sota-render-work-packets.json).

### Phase 1 — Stop the Bleeding: Texture Integrity, Strict Telemetry, Real IBL & Unified Viewport
- **`WP-SOTA-01` (`etalon`, `qualiaDB`):** Strict verification telemetry (`ETALON_STRICT_NO_FALLBACK=1`), `render_pass_trace.json` emitter, AOV dump hooks (`beauty`, `albedo`, `normal`, `orm`, `ao`, `shadow`, `indirect`), and headless Vulkan (`lavapipe`-compatible) probe runner (`mirror_sphere_ibl`, `shadow_grounding`, `cornell_gi`, `seam_2x2`).
- **`WP-SOTA-02` (`hypermedia-production`, `synth`):** Propagate `textures` and material bindings through `compile_skl2_rig`, `bind_skin_and_morphs`, `compile_ssm1_and_eont_affordances`, and `FilesProducer`; preserve multi-part submesh materials across `simplify`, `unwrap_slim`, and `compile_10d_pbr`; remove external-texture rejection in `wave_optics_and_npr_render/hybrid.rs`; make `synth preview` auto-load sibling `.hmc` textures.
- **`WP-SOTA-03` (`etalon`, `qualiaDB`):** Wire `IblCubemapGenerator` (sky/irradiance/5-mip prefiltered specular cubemap + `128²` GGX BRDF LUT) into `mesh.wgsl` and `water.wgsl` inside `PortalGpu::render_internal`; replace flat scalar probes and 2-color water reflection gradient; fix `bloom.wgsl` to honor `OutputTonemapCurve::Agx` + IGN dithering instead of hardcoding `pbr_neutral_v1`.
- **`WP-SOTA-04` (`webizen-browser`):** Unify `viewport-webizen-3d` onto canonical `etalon-render` / `PortalGpu` shaders (real PBR textures, IBL, shadows, AgX + sRGB); delete strided triangle skipping (`step_by`) and `<= 28` placement cap; preserve `MAT4`/`UV01` in `decode_10d_mesh_world_space`.
- **`WP-SOTA-05` (`cotter-bend-river`, `synth`):** Re-author `cotter-bend-river.vibe` with distinct multi-part PBR materials (granite boulders, cobble bars, wet silt, riffles, water) and full `.hmc` textures; verify visually via headless GPU render under `ETALON_STRICT_NO_FALLBACK=1` (0 fallbacks).

### Phase 2 — Real Lighting, Shadows, Terrain Splatting, GPU Scatter & Skeletal Skinning
- **`WP-SOTA-06` (`etalon`, `qualiaDB`):** Wire `ClusterLightPipelineGpu` (`cluster_light.wgsl`) + LTC area lights (rect/disk/sphere) with physical inverse-square falloff into `PortalGpu::render_internal`.
- **`WP-SOTA-07` (`etalon`, `qualiaDB`):** Wire `Csm4ShadowUniform` (4 cascades `2048²–4096²` + rotated Poisson PCSS variable penumbra) and `ShadowAtlasAllocator` (local point/spot shadows) into `PortalGpu` + `mesh.wgsl`.
- **`WP-SOTA-08` (`etalon`, `qualiaDB`):** Upgrade `ao_generate.wgsl` to temporal multi-ring **GTAO + bent normals** + short-range screen-space contact shadow raymarch.
- **`WP-SOTA-09` (`etalon`, `qualiaDB`, `hypermedia-production`):** Add dedicated `terrain.wgsl` (4–8 height-blended PBR splat layers, automatic world-space triplanar cliffs, shoreline wetness modulation, CDLOD tessellation, projected decals).
- **`WP-SOTA-10` (`etalon`, `qualiaDB`):** Replace single `Option<MeshGpu>` with `MeshSlabArenaGpu` + 2-phase HZB `IndirectCullPipelineGpu`; wire deterministic GPU biome scatter (`foliage_lod.wgsl`, rocks/debris, alpha-tested leaf-card trees with hierarchical wind, Band 2 `impostor_parallax.rs`, far-horizon `sggx_microflake.wgsl`).
- **`WP-SOTA-11` (`etalon`, `qualiaDB`):** Wire `JOINTS_0`, `WEIGHTS_0`, morph deltas, and joint motor palette SSBO into `mesh.wgsl` for GPU PGA dual-quaternion skinning; upgrade `glb.rs` to preserve full hierarchies, skeletons, animations, morph targets, and multi-UV sets.

### Phase 3 — SOTA Materials (`MAT5`), Closed-Loop `.emf`/`.m64` Energy Conservation, SVT, `qhmc:OntologicalIndex`, Meshlets + Cohorts (`MSHL` v2), GI & Correlated Multi-Physics Post-Stack
- **`WP-SOTA-12` (`qualiaDB`, `etalon`, `hypermedia-production` — `ACCEPTED`):** Extend `MAT4` → `MAT5` with clearcoat, dual-lobe BSSRDF SSS, Charlie/Neubelt sheen, anisotropic GGX, transmission/IOR + Beer-Lambert, Airy thin-film iridescence, `textureSampleGrad` Steep POM, and Nyquist world-scale micro-detail.
- **`WP-SOTA-12B` (`etalon`, `qualiaDB`, `hypermedia-production`):** Frozen `#[repr(C, align(64))] Matter64Record` + `#[repr(C, align(16))] EmfWaveState` (8 arbitrary wavebands NOT clamped to 380–780 nm, Stokes `[f32; 4]`, `absorbed_power_w_m2`, `solar_band_absorptance`, `thermal_lwir_emissivity`) bound to `MAT5`/`.m64`; closed-loop spectral conservation $\rho(\lambda) + \tau(\lambda) + \alpha(\lambda) = 1$ accumulating absorbed power $P_{\text{abs}}$ into GPU `.m64` thermal energy ($\Delta Q \to \Delta T$) + Kirchhoff LWIR re-emission; verified via **Black vs. White Water Container / Vehicle Panel Differential Solar-Heating Probe** (`1,000 W·m⁻²`).
- **`WP-SOTA-13` (`qualiaDB`, `etalon`, `hypermedia-production`, `synth` — `ACCEPTED`):** Tiled `KTX2` virtual texture pyramids up to `16K`/UDIM + lossless 16-bit `HALF` OpenEXR 2.0 layers inside `.hmc` + true O(1) GPU page-table indirection & mip-feedback streamer (`14/14` WebGL2 TUs preserved) + bounded $O(\text{tile}^2)$ on-demand Procedural Material DAG cooking.
- **`WP-SOTA-13B` (`qualiaDB`, `anvil`, `hypermedia-production`, `synth`):** Header-discoverable `qhmc:OntologicalIndex` (`manifest/ontological_index.cborld`) in canonical `QBDL` v1 (`BUNDLE_FLAG_PAGE_ALIGN_4096`) / `CborLdManifest` via byte-range read (deprecating legacy ZIP `.hmc` writer in `qualia-semantic-library`): multi-scale meronymy (`hasStructuralPart`, `hostsMicroOrganism`, `hasCellularSample`) + `[scale_min_m, scale_max_m]` for Assistive Micro Lens uplift, 5-tier (`Tier-0..4`) 4 KB chunk offset table, `StructuralCohortSelector` directory, full-spectrum `.emf` + `.qac` `WavebandCoverageDescriptor` + `qrel:transducesWaveBetween`, and fail-closed `M0–M3` `CommonsMaturityTier` gate.
- **`WP-SOTA-14` (`qualiaDB`, `etalon`, `hypermedia-production` — depends on `WP-SOTA-10`, `WP-SOTA-13B`):** Watertight `64–128` tri hierarchical meshlet cluster DAG (`MSHL` v2 in `.10d`) preserving lossless `LOD0` + per-meshlet `cohort_id: u32`, GPU `CohortDescriptor` storage buffer ($EI \propto r^4$) + WGSL `@compute @workgroup_size(64)` Euler-Bernoulli cohort deformation pass (zero Pivot Painter UV hacks, zero CPU vertex re-uploads), and GPU screen-error cut (`<= 4 px` `H0/H1` → `<= 0.5 px` `H5/H6`).
- **`WP-SOTA-15` (`etalon`, `qualiaDB`):** True 3D **DDGI** octahedral probe volume + **Hi-Z SSR** (`H2`/`H3`), and hardware `RAY_QUERY` / BVH RT reflections, RT soft shadows, and RT Surfel GI (`H4`/`H5`), replacing fake 2D image-space "SDFGI" (verified via Cornell Color-Bleed GI Probe `> 0.04` linear delta + A/B green causality + zero exterior leak).
- **`WP-SOTA-16` (`etalon`, `qualiaDB` — depends on `WP-SOTA-08`, `WP-SOTA-12B`, `WP-SOTA-14`, `WP-SOTA-15`):** Sub-pixel jittered **Catmull-Rom TAA + CAS sharpening**, optional MSAA 4×, sky-synced aerial LUT, froxel volumetric fog, refracted/reflected water + glass scene refraction, physical DOF, motion blur, auto-exposure, 3D color LUTs, `OUT-05` Harding `< 3 Hz`; **unified GPU `CorrelatedWindField` (`FluidPressureField` $u(x,t), P(x,t)$)** steerable by compact VibeScript `InstructiveDirectionEnvelope` (`aura`/`pulse`) driving all 6 couplings (aero-mechanics, forced convective cooling $H = h_c(u)(T_s - T_a)$ on Black vs. White probe + buoyancy plumes, evaporative latent flux $LE$, particulate advection, GPU-reduced `.qac` aero-acoustics, capillary water Fresnel sun-glint); selectable **`FaunaSensoriumProfile`** & **`AssistiveCrossSpectrumLens`** observer passes; bounded command encoder + staging pools.
- **`WP-SOTA-17` (`anvil`, `etalon`, `qualiaDB`):** End-to-end `anvil-gpu` `H0–H5` specializer wiring + automated side-by-side same-Master visual parity suite (`H0` vs `H1` vs `H3` vs `H4/H5`).

### Phase 4 — Live Authoring Look-Dev, Assistive `M0–M3` Supports, Permissive-Commons Matter-64 Library & Mobile-to-Burst Workflow
- **`WP-SOTA-18` (`poet`, `webizen-browser`, `Aether`, `synth`):** Live zero-rebuild Look-Dev Studio, 1-click `H0`/`H1`/`H3`/`H5`/`H6MultiDisplay` tier emulator, unobtrusive `M0–M3` maturity & epistemic-confidence badges, toggleable `Source Whisper` (`oa:Annotation` → `.q42`), assistive diagnostics (HEX/mesh fallback warnings, `.m64` empirical range helpers, `PC-PAYDOWN-1.0` ODRL attribution), `serene-hospitality-default`, and instant 1-click **Spatial Lens** (incl. **Assistive Micro Lens**) / **Page Lens** / **Map Lens** switching.
- **`WP-SOTA-19` (`ecopunk`, `synth`, `hypermedia-production`):** Canonical library of 30+ procedural DAG + tiled 2K–4K KTX2 + `.emf` spectral materials with calibrated `Matter64Record` constitutive/thermal constants (`rho`, `E`, `G`, `c_p`, `k`, `alpha_solar`, `eps_lwir`), honest `M0–M3` tags, and `PC-PAYDOWN-1.0` ODRL metadata — plus the **Phase 3 Reference Vertical Slice** (multi-cohort tree `STEM-E` under advecting `CorrelatedWindField` driving `.qac` rustle + Black vs. White solar-heated & wind-cooled benchmark with zero CPU readbacks).
- **`WP-SOTA-20` (`synth`, `qualiaDB`, `anvil`):** Read-only Phone (`H0`/`H1`) → QDNF peer / Colab `A1`/`A2` burst render & high-res bake offload returning QECP-signed derived caches referencing the untouched Master SHA-256.

### Phase 5 — Topology-Agnostic Multi-Display, Multi-GPU & Networked Multi-Host Rigs (`H6MultiDisplay`)
- **`WP-SOTA-21` (`anvil`, `etalon`, `qualiaDB`):** `AnvilHwProfile::H6MultiDisplay`, declarative `display-rig.q42.yaml` (`Rig → K Hosts → G GPUs → N Displays` with zero hardcoded scale limits), per-adapter `GpuResidencyContext` over shared host-RAM Master, `MultiGpuStrategy` (`PerDisplayAffinity`, `CrossAdapterPresent` DMA-BUF/DXGI/external-memory, `SplitFrameTile`, `HeterogeneousOffload`; naive AFR disallowed), hardware timeline-semaphore cross-GPU sync, and `OutputAdaptationMode::Out07MultiFrustumDisplay` (zero-overhead single-host multi-monitor fast path, bezel compensation, asymmetric off-axis frustums, optional spherical/cylindrical warp mesh, soft-edge photometric blend + black-level lift, per-display 3D color LUT, optional 5–10% overscan guard-band, and seam-safe world-space shading).
- **`WP-SOTA-22` (`qualiaDB`, `etalon`, `synth`, `webizen-browser`):** Multi-GPU & Networked Multi-Host Coordinator/Node sync protocol (in-process zero-copy fast path for $K=1$; `<= 2 KiB` `FrameSyncPacket` over mutual-`QECP`/`CRY-02` QUIC/UDP multicast + P2P LAN QDNF/CAS Master chunk sync for $K>1$), two-stage hierarchical global exposure reduction (GPU → Host → Coordinator), sync degradation ladder (Local SwapGroup → Hardware Genlock → IEEE-1588 PTP → `SoftPace` LAN) + `HeadlessTilePool` work-stealing fault tolerance, `2×2` & `4×4` multi-frustum seam gate (`< 1 LSB`), arbitrary topology scaling benchmarks (`N = 1, 2, 3, 6, 16, 100+` displays across `1..G` GPUs & `1..K` hosts), and distributed `H6-Master` spectral path-traced (`STU-10` + `OUT-02`/`OUT-07` + `OUT-05` Harding `< 3 Hz` + `.qac` arbitrary-channel spatial audio) EXR/CMAF export.

---

## 8. Running Online in Antigravity Cloud Sessions (Zero Local Power Drain)

### 8.1 Cloud-VM Headless Verification Setup
In Linux cloud devboxes without a discrete physical GPU:
```bash
sudo apt-get update && sudo apt-get install -y mesa-vulkan-drivers vulkan-tools
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.x86_64.json
export ETALON_STRICT_NO_FALLBACK=1
```
Mesa `lavapipe` executes real Vulkan SPIR-V / WGSL shaders headlessly so cloud sessions can compile shaders with `prism`, run `EtalonSceneGraph`, enforce `render_pass_trace.json` + zero-fallback counters + all optical differential probes, and dump real `beauty.png` + AOV PNGs for independent QA visual inspection. Heavy `H4`/`H5`/`H6` `RAY_QUERY` and 4K hero verification runs via GPU CI runners or Colab `A1`/`A2`.

### 8.2 Cloud Session Pickup Prompt
Start a new Antigravity cloud session (optionally using `/goal` or `/teamwork`) with this prompt:

```text
Read mediaprophet/WIP/docs/SOTA-SCALABLE-3D-RENDERING-MASTER-PLAN.md and
mediaprophet/WIP/docs/sota-render-work-packets.json.

Check out the target branches specified in sota-render-work-packets.json, pick the
next unblocked OPEN (or REDIRECTED) work packet in phase order, and execute it
strictly under Section 6 (Anti-Half-Done Verification, Redirect & Higher-Level
Escalation Protocol):

1. Ensure Mesa Vulkan lavapipe is available for headless GPU verification
   (sudo apt-get install -y mesa-vulkan-drivers vulkan-tools if missing).
2. Delegate implementation to a scoped worker subagent limited to the packet's
   target repos and acceptance criteria. Keep all Master assets lossless and
   non-degraded across H0..H6.
3. Run automated gates G1 (cargo check/clippy/prism), G2 (render_pass_trace.json
   live-graph reachability with draws/dispatches > 0), and G3
   (ETALON_STRICT_NO_FALLBACK=1 + all required optical differential probes).
4. Render actual headless beauty + required AOV PNGs and invoke a SEPARATE
   Adversarial QA Reviewer subagent to visually inspect every rendered PNG/AOV
   and audit all acceptance criteria. Never self-approve.
5. If QA redirects twice (redirect_count >= 2), spots a visual SOTA shortfall
   despite green tests, detects any shortcut/stub/fallback proposal, or hits a
   cross-repo ABI/container change, invoke a Principal Graphics Architect subagent
   (Model: "pro") to inspect the code + rendered images and issue a binding
   Remediation Directive before retrying.
6. Only once QA signs off ACCEPTED, record evidence paths/SHAs and verdicts in
   mediaprophet/WIP/docs/sota-render-work-packets.json, commit cleanly (no
   co-author trailers), and push all updated branches to GitHub, then advance to
   the next unblocked packet.
```
