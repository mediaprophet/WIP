# Collision-Free Local-Agent Handoff & Parallel Execution Contract

- **Date:** 20 December 2026 (`Australia/Sydney`)
- **Cloud Session Scope:** `WP-SOTA-01`..`WP-SOTA-13` and `WP-SOTA-15` (`ACCEPTED` & pushed — `14 / 24` packets complete); `WP-SOTA-12B` and `WP-SOTA-13B` actively in progress right now, followed by `WP-SOTA-14` → `WP-SOTA-16`..`WP-SOTA-22`.
- **Canonical Companion Specs:**
  - Reconciliation Bridge & Frozen ABIs: [`docs/V1.9-V1.3-RECONCILIATION-BRIDGE.md`](V1.9-V1.3-RECONCILIATION-BRIDGE.md)
  - Master Plan (v2.2): [`docs/SOTA-SCALABLE-3D-RENDERING-MASTER-PLAN.md`](SOTA-SCALABLE-3D-RENDERING-MASTER-PLAN.md)
  - Work-Packet Ledger: [`docs/sota-render-work-packets.json`](sota-render-work-packets.json)
  - Archived Normative Specs: [`docs/specs/`](specs/) (`Nomenclature v1.9`, `Machine-Native Lexicon v1.9`, `Rendering & Physics Audit v1.3`)
- **Governance & Vocabulary:** Copyright (c) 2026 Timothy Charles Holborn — `CC BY-NC-ND 4.0` aligned with `mediaprophet/license` (`PC-PAYDOWN-1.0`). Zero `"sovereign"` / `"self-sovereign"`, zero `"owl:Thing"` / `"owl:sameAs"` on living persons, anti-dissociative (`CharacterizedForm` `STEM-E`, `EngineeredTwin` strictly for human-made artifacts, `CharacterizedPlace` `STEP`, `Weave` `CTH`, `SpatialLens` `SPP`, `Chronicle` `HMC`), and non-weaponized engineering terminology (`parcel` / `instruction_bundle` with `#[serde(alias = "payload_key")]`).

---

## 1. Exact Post-Reconciliation Git Baseline Table

All pushed SHAs verified on 20 December 2026 (`Australia/Sydney`) right after closing `WP-SOTA-15` (`ACCEPTED`) and launching `WP-SOTA-12B` & `WP-SOTA-13B`:

| Repository | Active Branch | Pushed HEAD SHA | Local-Only / Unpushed State |
| :--- | :--- | :--- | :--- |
| `mediaprophet/qualiaDB` | `0.0.41.6` | `118ad1ad028e` | Cloud worker actively implementing `WP-SOTA-12B` in `src/render/gpu/**`, `src/container_10d/**`, `tests/sota_optical_probes*` |
| `mediaprophet/etalon` | `0.0.41.6` | `6cd865f44917` | Cloud worker actively implementing `WP-SOTA-12B` in `crates/etalon-render/**` |
| `mediaprophet/hypermedia-production` | `0.0.41.6` | `5877062db496` | Clean (queued for `WP-SOTA-12B` & `WP-SOTA-13B`) |
| `mediaprophet/synth` | `0.0.41.6` | `5ea2bfb140e8` | Clean (queued for `WP-SOTA-13B`) |
| `mediaprophet/anvil` | `0.0.41.6` | `1280ad7640b8` | Cloud worker actively implementing `WP-SOTA-13B` Phase 1 in `crates/anvil-core/src/hmc_streaming.rs` & `crates/anvil-gpu/**` |
| `mediaprophet/poet` | `0.0.41.6` | `f35737286403` | Clean (0 dirty, pushed) |
| `mediaprophet/webizen-browser` | `dual-stack-native-v1` | `f1e519424552` | Clean (0 dirty, pushed) |
| `mediaprophet/Aether` | `wp5-aether-chrome-polish` | `9ae142cb5131` | Clean (0 dirty, pushed) |
| `mediaprophet/WIP` | `main` | *(this commit, parent `9f6ffa7`)* | Pushed with `WP-SOTA-15` `ACCEPTED`, `docs/specs/*`, `V1.9-V1.3-RECONCILIATION-BRIDGE.md`, `DISJOINT-LOCAL-WORK-HANDOFF.md`, updated `sota-render-work-packets.json` & Master Plan v2.2 |
| `mediaprophet/vibe-script` | `main` | `f47d53169269` | Clean (0 dirty, pushed) |
| `mediaprophet/ecopunk` | `main` | `b2592e10cd04` | Clean (0 dirty, pushed) |
| `mediaprophet/license` | `main` | `650e53f2cae2` | Clean (0 dirty, pushed) |
| `mediaprophet/wellfair` | `master` | `2fd6c57bb87d` | Clean (0 dirty, pushed) |
| `mediaprophet/webizen-website` | `main` | `9200686b0127` | Clean (0 dirty, pushed) |
| `mediaprophet/chora` | `main` | `f42e01c686ba` | Clean (MPL-2.0 isolated, 0 dirty, pushed) |
| `mediaprophet/qap-compiler` | `main` | `37df62db04c6` | Clean (0 dirty, pushed) |
| `mediaprophet/cooperative-projects` | `main` | `135d1b07ddb2` | Clean (0 dirty, pushed) |
| `mediaprophet/rust-audit` | `main` | `1d6d706e2f45` | Clean (0 dirty, pushed) |
| `intenteco/cotter-bend-river` | `main` | `9c1e01af7128` (local commit) | 1 local commit ahead of origin (`WP-SOTA-05` PBR re-authoring; HTTP 403 with `mediaprophet` token — local user can push with `intenteco` org write permissions) |
| `qualia-poiesis/website` | `main` | `5f60270fc6e9` | Clean (0 dirty, pushed) |

*(Note: local-only repos `webizen-os-shell`, `webizen-desktop`, `webizen-host`, and `webcivics-ns` are not mounted in this cloud VM and are therefore 100% free for the local agent without any collision risk.)*

---

## 2. Cloud-Agent Locked / Hot-File Ownership Map (**DO NOT TOUCH**)

To guarantee zero merge conflicts while the cloud agent executes `WP-SOTA-12B`, `WP-SOTA-13B`, and `WP-SOTA-14`..`WP-SOTA-22`, the local/peer agent **MUST NOT edit** the following hot zones:

| Repository | Locked Cloud-Agent Paths (DO NOT TOUCH) | Active Packets |
| :--- | :--- | :--- |
| `mediaprophet/etalon` | `crates/etalon-render/**` (all WGSL shaders, `lighting/`, `materials/`, `spectral/`, `texture_codec/`, `bloom/`, `mesh_slab/`, `indirect_cull/`, `terrain/`, `output_adaptation/`), root `Cargo.toml` / `Cargo.lock` | `WP-SOTA-12B`, `14`, `16`, `17`, `21`, `22` |
| `mediaprophet/qualiaDB` | `crates/qualia-core-db/src/render/**`, `crates/qualia-core-db/src/container_10d/**`, `crates/qualia-core-db/src/bundle/**`, `crates/qualia-semantic-library/src/container/**`, `crates/qualia-core-db/tests/sota_optical_probes*`, root `Cargo.toml` / `Cargo.lock` | `WP-SOTA-12B`, `13B`, `14`, `16`, `17`, `20`, `21`, `22` |
| `mediaprophet/hypermedia-production` | `crates/asset-production/**`, `crates/asset-production-vibe/src/manifold_ops/**`, `crates/asset-production-vibe/src/surface_procedural_and_bake/**` | `WP-SOTA-12B`, `13B`, `14`, `19` |
| `mediaprophet/synth` | `src/production/**`, `src/model_validation.rs`, `src/cli.rs` | `WP-SOTA-13B`, `18`, `19`, `20`, `22` |
| `mediaprophet/anvil` | `crates/anvil-core/src/hmc_streaming.rs`, `crates/anvil-gpu/**` (hardware specializer `H0–H6`, `H6MultiDisplay`, `display-rig.q42.yaml`, `Tier-0..4` streaming hooks) | `WP-SOTA-13B`, `17`, `20`, `21` |
| `mediaprophet/ecopunk` | Material library & Phase 3 Reference Vertical Slice assets | `WP-SOTA-19` |
| `mediaprophet/poet`, `mediaprophet/webizen-browser`, `mediaprophet/Aether` | Look-Dev Studio / 3D viewport / Spatial Lens UI integration (safe to read; coordinate before editing `viewport-webizen-3d` or `poet-aether-ui` stage panels) | `WP-SOTA-18`, `22` |
| `mediaprophet/WIP` | `docs/sota-render-work-packets.json` (cloud ledger owner; read-only for local/peer agent) | Ledger tracking |

*(Exception for `qualiaDB/Cargo.toml`: If a local track needs no new workspace crate dependencies, do not touch root `Cargo.toml`/`Cargo.lock` — cloud updates `etalon` git `rev` pins frequently on `0.0.41.6`.)*

---

## 3. Disjoint Work Packages Safe for Parallel Local Execution (Zero Merge-Conflict Risk)

The local agent can immediately execute all four tracks below in parallel with zero overlap against the Cloud hot zones:

### Track A — Ontologies, SHACL / ShEx / N3Logic, 4-Way Identity Firewall (`EIS`) & `PC-PAYDOWN-1.0` License Alignment
- **Owned Paths (100% Disjoint):**
  - `qualiaDB/core-ontologies/**` (add `v19-nomenclature-lexicon.n3`, `v19-bridge.n3`, `v19-shacl-shapes.n3`, `v19-n3logic-rules.n3`, `v19-containers.shex`)
  - `qualiaDB/ontologies/**`, `qualiaDB/shapes/**`
  - `qualiaDB/crates/qualia-core-db/src/modalities/logic/**`
  - `qualiaDB/crates/qualia-client-core/src/directory_user_ontology.rs` & `directory_tests.rs`
  - `qualiaDB/crates/qualia-mcp/src/tools/shacl.rs`
  - `mediaprophet/license/**`
  - `webcivics-ns/**` (local-only repo)
- **Deliverables:**
  1. Author the 15 canonical `https://ns.civics.au/*` vocabularies + `v19-bridge.n3` bridging live `https://ns.webcivics.net/*` and `si:SemanticInstrument` (`qinst:SemanticInstrument rdfs:subClassOf si:SemanticInstrument`) via RDFS / `skos:closeMatch` / `qrel:*` (zero active `owl:sameAs` or `owl:Class` on living persons; keep `owl:Thing` strictly inside `sh:not` guards).
  2. Encode all **12 SHACL shapes** (Lexicon v1.9 §6.1), **9 deterministic N3Logic rules** (§7), and the **ShEx compact container schema** (§6.2, aligned with ADR 0009).
  3. Upgrade `validate_enumerated_identity` and `EnumeratedIdentity` to enforce the **4-way Identity Firewall** (`InalienableHumanNature`, `CohortSamenessAttribute`, `EnumeratedIdentityState` `EIS` requiring $\ge 2$ `IdentifierInstrument`s + $\ge 1$ dataset + `webizen:InformaticsFiduciary` + zero `commercialPlatformOwner`, and `IdentifierInstrument` via `qrel:identifiesViaInstrument`).
  4. Bind `PC-PAYDOWN-1.0` ODRL policies in `mediaprophet/license` cleanly to `CommonsObligation` & `qinst:SemanticInstrument`.
- **Acceptance Tests:** `cargo test -p qualia-core-db --lib modalities::logic`, `cargo test -p qualia-client-core --lib directory`, `cargo test -p qualia-mcp --lib shacl`, plus `pytest` / `paydown_gate.py` checks in `mediaprophet/license` verifying negative tests for `owl:sameAs` person capture, probabilistic AI self-attestation of `M2`/`M3`, and `M2`/`M3` HEX fallbacks.

### Track B — VibeScript Instructive Direction ("Puppeteer") & Cohort Language Surface
- **Owned Paths (100% Disjoint):**
  - `qualiaDB/crates/vibe/**` (AST, parser, typechecker, IR lowering, `animation/`)
  - `mediaprophet/vibe-script/**` (LSP, syntax highlighting, formatter, CLI tooling)
- **Deliverables:**
  1. Add first-class `InstructiveDirectionEnvelope` (`aura` / `pulse`), `StructuralCohortSelector` (`diameter_min_m..diameter_max_m`, `matter_id`, `cohort_id`), and `CorrelatedWindField` constructs to `vibe` AST, typechecker, and binary uniform serializer matching the frozen `#[repr(C)]` `InstructiveDirectionEnvelope` (64 B) and `CohortDescriptor` (32 B) layouts in §4 below.
  2. Decouple legacy `keyframe_blend` (`crates/vibe/src/animation/presets.rs:240`, `families/timeline.rs:23`) into an explicit legacy-compatibility module so `STAGE-6:ACTUATE` defaults to cohort/envelope actuation rather than baked keyframe blending.
  3. Mirror grammar, hover docs, diagnostics (warning on deprecated `"3D asset"` / `"Living Form"` / `"Trueform"` terms), and LSP completions in `mediaprophet/vibe-script`.
- **Acceptance Tests:** `cargo test -p vibe` (round-trip AST → typecheck → 64-byte `InstructiveDirectionEnvelope` binary parcel matching frozen §4 layout) and `vibe-script` test suite.

### Track C — Specialist `qinst:SemanticInstrument` Registry & `si:` ↔ `etalon-wgsl-forge` Bridge
- **Owned Paths (100% Disjoint):**
  - `qualiaDB/crates/qualia-core-db/src/semantic_instruments/**`
  - `etalon/crates/etalon-wgsl-forge/**` (capsule registry & WESL entrypoint manifest binding ONLY — do NOT modify `etalon/crates/etalon-render/**`)
- **Deliverables:**
  1. Upgrade `semantic_instruments/manifest.rs` (`COLLECTABLE_FORMAT_VERSION` `"0.1.0-demo"` → `"1.0.0"`) and `execution/runner.rs` so `qinst:SemanticInstrument` specializes `si:SemanticInstrument`, binding `si:EntryPoint` to Prism-validated WESL/WGSL entry points, enforcing `si:HonestyPolicy` (fail-closed on missing `.m64`/`.emf` constants), verifying deterministic `si:TestManifest` vectors, and recording `odrl:hasPolicy` (`PC-PAYDOWN-1.0`) + `prov:wasAttributedTo`.
  2. Provide reference `qinst:SemanticInstrument` capsules (pure manifest + WESL source + deterministic test vectors, no `etalon-render` edits):
     - Euler-Bernoulli branch-cohort sway (`EI ∝ r^4`),
     - Kirchhoff radiative-thermal balance (`rho + tau + alpha = 1`, `eps_LWIR`),
     - Monin-Obukhov forced convective cooling (`H = h_c(u)(T_s - T_a)`).
- **Acceptance Tests:** `cargo test -p qualia-core-db --lib semantic_instruments` and `cargo test -p etalon-wgsl-forge` verifying deterministic test-vector execution and fail-closed `HonestyPolicy` rejection on incomplete inputs.

### Track D — Fiduciary Surfaces, 9-Stage `qprod:*` Workflow & Multi-Sensor `.hmc` Capture
- **Owned Paths (100% Disjoint):**
  - `webizen-os-shell/**`, `webizen-desktop/**`, `webizen-host/**` (local-only repos)
  - `mediaprophet/wellfair/**`
  - `etalon/crates/etalon-sense*/**` (`etalon-sense-core`, `etalon-sense-ble`, `etalon-sense-camera`, `etalon-sense-cellular`, `etalon-sense-nfc`, `etalon-sense-sdr`, `etalon-sense-wasapi`, `etalon-sense-wifi`, `etalon-sense-windows-sensors`, etc. — 100% disjoint from `etalon-render`!)
- **Deliverables:**
  1. Implement `webizen:InformaticsFiduciary` personal vaults, `qctx:HumanBelongingContinuum` additive UI/storage models (zero blood-quantum or single-box racial fields), `qqualia:*` / `qtool:*` supportive-instrument guardrails (including `disclosedAgentInvolvement` & `PurposeLimitationCharter`), `serene-hospitality-default`, and one-click Page Lens / Map Lens / Spatial Lens controls in `wellfair` and `webizen-*` local shells.
  2. Wire `etalon-sense-*` multi-sensor capture rigs (`qdb:SensorCaptureRigProfile`: 3-axis magnetometer μT, GNSS, UWB, Wi-Fi/BLE/5G CSI, multi-spectral CMOS, barometer, multi-mic `.qac`) to emit 4 KB-aligned `WavebandCoverageDescriptor` records matching the frozen §4 `qhmc:OntologicalIndex` schema (ready to drop directly into `WP-SOTA-13B`'s `QBDL` v1 bundler).
  3. Non-conflicting nomenclature hygiene across `wellfair`, `webizen-os-shell`, `webizen-desktop`, `webizen-host`, and `etalon-sense-*` (retiring `"3D Scene"`, `"3D Asset"`, `"Living World"`, `"Trueform"`, `"sovereign"`, and weaponized terms).
- **Acceptance Tests:** `cargo test` in `etalon-sense-core` / `wellfair` verifying 4 KB-aligned capture chunk descriptors, arbitrary-Hz `WavebandCoverageDescriptor` serialization (including 0 Hz magnetometer, 2.4/5 GHz RF, 300–400 nm UV, LWIR, and >20 kHz ultrasonic `.qac` separated via `qrel:transducesWaveBetween`), and fiduciary guardrail unit tests.

---

## 4. Frozen Cross-Agent Interface Contracts

Both Cloud (`WP-SOTA-12B..22`) and Local (Tracks A–D) compile against the exact frozen contracts defined in [`V1.9-V1.3-RECONCILIATION-BRIDGE.md`](V1.9-V1.3-RECONCILIATION-BRIDGE.md) §6:

1. **Canonical Namespaces:** All 15 v1.9 `https://ns.civics.au/*` IRIs (`qdb:`, `qrel:`, `qctx:`, `qjur:`, `qlex:`, `qqualia:`, `qtool:`, `qprod:`, `qstream:`, `qhmc:`, `qinst:`, `webizen:`, `poiesis:`, `etalon:`, `anvil:`) + `vibe:` (`https://ns.civics.au/vibescript/runtime#`). `qinst:SemanticInstrument rdfs:subClassOf si:SemanticInstrument`. `EIS` = `qdb:EnumeratedIdentityState`. `did:qi` = pairwise relational controller; `did:q42` = canonical entity/taxon/Chronicle anchor.
2. **Frozen `#[repr(C)]` Rust / WGSL Structs (Exact Byte Sizes & Alignment):**
   - `Matter64Record`: `#[repr(C, align(64))]`, **64 bytes** (`mass_density`, `youngs_modulus`, `shear_modulus`, `poisson_ratio`, `moisture_turgor_ratio`, `thermal_capacity`, `thermal_conductivity`, `yield_strength`, `biochemical_marker_id`, `dielectric_permittivity`, `acoustic_velocity_shear`, `acoustic_velocity_bulk`, `damping_loss_factor`, `porosity`, `temperature_k`, `thermal_emissivity_lwir`).
   - `EmfWaveState`: `#[repr(C, align(16))]`, **80 bytes** (`spectral_radiance: [f32; 8]`, `polarization_stokes: [f32; 4]`, `phase_coherence`, `scattering_albedo`, `extinction_coeff`, `refractive_index_real`, `absorbed_power_w_m2`, `solar_band_absorptance`, `thermal_lwir_emissivity`, `waveband_profile_id: u32`).
   - `CohortDescriptor`: `#[repr(C, align(16))]`, **32 bytes** (`instance_offset: u32`, `instance_count: u32`, `diameter_min_m: f32`, `diameter_max_m: f32`, `matter_id: u32`, `flexural_rigidity_ei: f32`, `structural_damping: f32`, `flags: u32`).
   - `FluidPressureField`: `#[repr(C, align(16))]`, **48 bytes** (`cell_origin: [f32; 4]`, `cell_dimensions: [f32; 4]`, `grid_resolution: [u32; 4]`).
   - `InstructiveDirectionEnvelope`: `#[repr(C, align(16))]`, **64 bytes** (`origin_and_radius: [f32; 4]`, `wind_vector_and_gust: [f32; 4]`, `time_bounds_and_phase: [f32; 4]`, `cohort_mask_and_flags: [u32; 4]`).
3. **Frozen `qhmc:OntologicalIndex` CBOR-LD Contract:**
   - Sole canonical `.hmc` container: `QBDL` v1 (`BUNDLE_MAGIC = b"QBDL"`, `BUNDLE_FLAG_PAGE_ALIGN_4096 = 0x0001`).
   - Entry key: `"manifest/ontological_index.cborld"` (`kind = "ontological_index"`), 4 KB-aligned.
   - Map fields: `"@context"`, `"schema_version"` (`1`), `"chronicle_did"`, `"maturity_tier"` (`"M0".."M3"`), `"attested_solely_by_probabilistic_agent"`, `"uses_legacy_hex_color_fallback"`, `"entities"`, `"meronymy_links"`, `"tier_chunk_table"`, `"structural_cohorts"`, `"waveband_coverage"`, `"transduction_links"`.
   - ABI-safe non-weaponized alias rule: `"parcel_key"` with `#[serde(alias = "payload_key")]`.

---

## 5. Cloud Agent Next Step

- **`WP-SOTA-01`..`13` and `WP-SOTA-15`** are **100% `ACCEPTED` and pushed** (`14 / 24` packets complete: `etalon@6cd865f44917`, `qualiaDB@118ad1ad028e`, `hypermedia-production@5877062db496`, `synth@5ea2bfb140e8`, `WIP@main`).
- **Actively executing now in parallel:**
  1. **`WP-SOTA-12B`** (Closed-Loop `.emf` ↔ `.m64` Radiative-Thermal Conservation + Differential Black vs. White Solar-Heating Probe)
  2. **`WP-SOTA-13B`** (Phase 1 active in `anvil`, Phase 2 next in `qualiaDB/src/bundle`, `qualia-semantic-library/src/container`, `hypermedia-production`, `synth`: Header-Discoverable `qhmc:OntologicalIndex`, Multi-Scale Meronymy, `Tier-0..4` Chunk Table, Full-Spectrum `WavebandCoverageDescriptor`, `M0–M3` Fail-Closed Gate, deprecating ZIP `.hmc` writer)
- **Next queued in strict dependency order:**
  3. **`WP-SOTA-14`** (`MSHL` v2 Watertight Meshlet Cluster DAG + `cohort_id: u32` + GPU `CohortDescriptor` $EI \propto r^4$ compute pass — **strictly gated until `WP-SOTA-13B` lands**)
  4. **`WP-SOTA-16`..`WP-SOTA-22`** (Correlated Wind 6-coupling multi-physics, `FaunaSensoriumProfile`, `Anvil` parity, Poet/Webizen multi-lens Look-Dev, 30+ Matter-64 materials + Phase 3 Reference Vertical Slice, `H6MultiDisplay` multi-GPU/networked rigs).
