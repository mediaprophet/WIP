# Principal Graphics Architect Implementation Blueprint — `WP-SOTA-21` & `WP-SOTA-22`

**Copyright (c) 2026 Timothy Charles Holborn — CC BY-NC-ND 4.0**  
Target repos: `mediaprophet/anvil` (control-plane landed at `4f41c290`), `mediaprophet/etalon`, `mediaprophet/qualiaDB`, `mediaprophet/synth`, `mediaprophet/webizen-browser`.

---

## 1. Per-Adapter `GpuResidencyContext` & `MultiGpuStrategy` Scheduler (`WP-SOTA-21`)

Build `qualiaDB/crates/qualia-core-db/src/render/gpu/multi_gpu/` reusing `anvil_core::{DisplayRigTopology, MultiGpuStrategy, schedule_split_frame_tiles_vec}` and `net/host_topology.rs` directly:

- **Shared Immutable Host-RAM Master (`Arc<MasterMapping>`):** Map `.hmc`/`.10d` once read-only via `BundleMmap`; store `master_sha256: [u8; 32]`; zero mutable GPU state shared across adapters.
- **Per-Adapter `GpuResidencyContext` (one per `GpuAdapterSpec`, `G >= 1`):** Owns `adapter_index`, `adapter_id`, `hardware_tier`, `device`, `queue`, `AnvilPipelineOverrides::for_display_rig(...)`, `vram_ledger_slice`, adapter-local `PortalGpu`, `ema_gpu_ms: f64`, and `timeline_value: u64`. Hard invariant: never mix GPU handles across adapters.
- **Cross-Adapter Sync & External Surface Share:** `CrossAdapterFence` (timeline semaphore) + `ExternalSurfaceShare` (`VK_KHR_external_memory_fd`/DMA-BUF or `DXGI_SHARED_RESOURCE` native; deterministic CPU-pinned staging blit on single-adapter CI with explicit `simulated_cross_adapter: true` telemetry).
- **Strategies:**
  1. `PerDisplayAffinity`: partition frustums directly to owning adapter; zero cross-adapter pixel traffic.
  2. `CrossAdapterPresent`: primary renders HDR -> timeline signal -> `ExternalSurfaceShare` -> scanout waits & runs `OUT-07`.
  3. `SplitFrameTile`: `schedule_split_frame_tiles_vec` (`1.0 / ema_gpu_ms`, exact `sum(span) == width`) with guard-band crop on composite.
  4. `HeterogeneousOffload`: secondary async compute (`DDGI`/SVT/meshlet/path-trace) producing versioned `epoch` snapshots signaled via timeline value.
  5. **Naive AFR banned fail-closed** (`DisplayRigError::NaiveAfrDisallowed`).

---

## 2. `OUT-07MultiFrustumDisplay` Shader & Uniform ABI (`WP-SOTA-21`)

- Add `OutputAdaptationMode::Out07MultiFrustumDisplay = 6` in `etalon-render/src/output_adaptation.rs` and `const OA_MODE_OUT07_MULTI_FRUSTUM: u32 = 6u;` in `shaders/output_adaptation_out01_06.wgsl` (+ CPU reference parity).
- Keep `OutputAdaptationUniforms` frozen at 128 B; add `MultiFrustumUniforms` (160 B, `10 × vec4`) at `@group(0) @binding(5)`, `u_lut_3d` at `@binding(6)`, `u_warp_map` at `@binding(7)` (`4/14` WebGL2 TUs, `288 B << 16 KiB` UBOs, `0` changes to `mesh.wgsl`).
- **Zero-Cost Direct-View Bypass (`DirectViewMonitor`, bit 0):** Skip `u_warp_map`, edge-blend `pow()`, and black-level lift entirely; apply only overscan UV crop + `rig_exposure_scale` + tonemap + optional 3D LUT + display OETF (`sRGB`/`DCI-P3`/`PQ`/`HLG`).
- **Warped/Blended Surfaces (dome/CAVE/cylinder):** Sample `u_warp_map`, apply linear Rec.2020 smooth edge blend `w = pow(clamp(edge_alpha, 0, 1), gamma)` + `black_level_lift * (1.0 - w)`.
- **Asymmetric Off-Axis Projection:** One shared nodal eye + shared rotation quaternion with per-display asymmetric `OffAxisFrustum` projection (`l, r, b, t, n, f`) + bezel tangent expansion + `5–10%` overscan guard-band.
- **Seam-Safe World-Space Shading:** `disable_per_tile_ssr = true`, `disable_per_tile_vignette = true`, `enable_world_space_gi = true`, `rig_locked_exposure = true`, world-space `world_position` + `sim_time_ns` wave/cloud/shadow seeds.

---

## 3. `K = 1` Zero-Net vs `K > 1` Sync Protocol & `< 1 LSB` Seam Gate (`WP-SOTA-22`)

- **`K == 1`:** Zero sockets, `zero_net_fast_path = true`, `frame_sync_bytes = 0`, `clock_ladder = LocalSwapGroup`.
- **`K > 1`:** Broadcast `anvil_core::FrameSyncPacket` (`134 B <= 2048 B`, magic `b"QFSP"`, trailing `CRC32C`, `qecp_authenticated = true`) over QPR-PQ-1 / CRY-02 QLink QUIC/UDP multicast; replicate immutable Master chunks peer-to-peer via LAN QDNF/CAS keyed by `master_sha256`.
- **2-Stage Exposure Lock:** GPU `ExposureHistogramSummary` -> `reduce_gpu_to_host()` -> `reduce_host_to_coordinator()` (Kahan `f64`) -> `RigExposureLock.rig_exposure_ev` in `FrameSyncPacket`.
- **Sync Ladder & Fault Isolation:** `LocalSwapGroup (K=1)` -> `HardwareGenlock` -> `Ieee1588Ptp` -> `SoftPaceLan`; `StrictGenlock`, `SoftPace`, and `HeadlessTilePool` (`assign_tiles_work_stealing_vec`). Mirror `ClusterSyncTelemetry` under `"cluster_sync"` in `render_pass_trace.json`.

### Quantitative Probe Pass Criteria
- **`seam_2x2`:** `max_seam_delta_linear <= 0.002` AND `< 1.0/255.0` (`max_seam_delta_u8 == 0` dither-off across luminance, shadows, water waves, clouds, reflections).
- **`seam_4x4_multidisplay`:** `max_seam_delta_linear <= 0.002` across all 24 internal edges on `beauty`, `indirect`, and `shadow` AOVs; `|ΔEV| == 0.0`; `frame_sync_bytes == 134`.
- **`multi_gpu_residency_and_strategy`:** Zero cross-adapter handle leaks, `SplitFrameTile` ratio within `±1 px` (`sum(span) == width`), `NaiveAfrDisallowed` fail-closed, `master_sha256` immutable.
- **`multi_gpu_and_networked_topology_scaling`:** Zero hardcoded caps across `N = 1, 2, 3, 6, 16, 100+` frustums; `K=1` zero-net vs `K>1` QECP+CRC32C; dropout reassigns `100%` of tiles; Kahan exposure permutation delta `< 1e-6` EV.
