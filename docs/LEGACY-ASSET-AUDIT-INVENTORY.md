# Ecosystem-Wide Legacy Asset Audit Inventory (`WP-SOTA-23`)

**Copyright (c) 2026 Timothy Charles Holborn — CC BY-NC-ND 4.0**  
**Audit Mode:** Read-only forensic scan across all 20 mounted repositories under `/home/antigravity/mediaprophet/*`, `/home/antigravity/intenteco/*`, and `/home/antigravity/qualia-poiesis/*` (excluding `target/`, `target-*/`, `.git/`, `node_modules/`).  
**Date:** 2026-12-20

---

## 1. Executive Summary

| Artifact Class | Scanned | `UP_TO_DATE` | `NEEDS_UPGRADE` (Real Assets) | Preserved Evidence / Fixtures / Primary Texts (Do Not Mutate) |
|---|---:|---:|---:|---:|
| Binary `.10d` containers | 729 | 0 | 524 | 205 (`ecopunk/docs/qa`: 48, `synth/docs/production-core`: 157) |
| Binary `.hmc` bundles | 24 | 0 | 8 | 16 (`ecopunk/docs/qa`: 12, `synth/docs/production-core/evidence`: 4) |
| `.q42.yaml` / `.q42.yml` manifests | 13 | 2 | 4 asset/material + 7 QAP manifests | 0 |
| `.vibe` source scripts | 840 | 836 | 3 (`synth/examples/*.vibe`) | 1 (`qualiaDB/crates/vibe/fixtures/n9_3d_scene.vibe`) |
| `.n3` ontologies & packs | 316 | 304 | 1 (`source-asset-licensing.n3` label review) | 11 (verbatim UN/Commonwealth treaties) |

### Repositories Scanned (20)
- `intenteco/cotter-bend-river`
- `mediaprophet/Aether`, `mediaprophet/WIP`, `mediaprophet/anvil`, `mediaprophet/chora`, `mediaprophet/cooperative-projects`, `mediaprophet/ecopunk`, `mediaprophet/etalon`, `mediaprophet/hypermedia-production`, `mediaprophet/license`, `mediaprophet/poet`, `mediaprophet/qap-compiler`, `mediaprophet/qualiaDB`, `mediaprophet/rust-audit`, `mediaprophet/synth`, `mediaprophet/vibe-script`, `mediaprophet/webizen-browser`, `mediaprophet/webizen-website`, `mediaprophet/wellfair`
- `qualia-poiesis/website`

16 of the 20 repositories contain zero `.10d` or `.hmc` binaries on disk; all 729 `.10d` files and 24 `.hmc` bundles reside in 4 repositories (`intenteco/cotter-bend-river`, `mediaprophet/ecopunk`, `mediaprophet/qualiaDB`, `mediaprophet/synth`).

---

## 2. Binary `.10d` Container Audit (729 Files)

**`UP_TO_DATE` Gate:** Valid `10d\0` header + section table, Holographic Phase-Space (`HOLO` `0x0306`), `MAT5` material section, `MM64` constitutive sidecar, and `MSHL` v2 hierarchical meshlet DAG (`WP-SOTA-14`).

**Result:** `0` `UP_TO_DATE`, `729` `NEEDS_UPGRADE` (`524` real authored/published assets + `205` historical QA evidence/smoke fixtures).
- `HOLO` (`0x0306`): present in **224** files, missing in **505** files.
- Materials: **274** carry `MAT4`, **0** carry `MAT1`–`MAT3`, **0** carry `MAT5`, **455** have no `Materials` section (raw geometry/LOD/heightfield/baseline outputs).
- Constitutive `.m64`/`.emf` (`MM64`): **0 / 729**.
- Meshlet DAG (`MSHL` v1 / v2 or `CDAG`): **0 / 729**.
- Malformed / bare-header `.10d`: **1** file (`mediaprophet/ecopunk/assets/terrain/talbingo_heightfield.10d`, `16,480 B`, `section_table_offset=0, section_count=0`).

### `.10d` Breakdown by Repository & Directory

| Repository & Directory | Role | Count | `HOLO 0x0306` | `MAT4` | `MAT5` | `MM64` | `MSHL v2` | Status & Missing Sections |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `intenteco/cotter-bend-river/dist/` (root 3 + `lods/` 9 + `variants/` 3) | Real asset | 15 | 14 | 11 | 0 | 0 | 0 | `NEEDS_UPGRADE` — all 15 lack `MAT5`, `MM64`, `MSHL v2`; `dist/variants/catchment-600m-water.10d` also lacks `HOLO 0x0306`; 4 older `cotter-bend-river-lod{1,2}*.10d` lack `Materials` |
| `mediaprophet/ecopunk/assets/models` | Real asset | 128 | 6 | 16 | 0 | 0 | 0 | `NEEDS_UPGRADE` — 122 lack `HOLO 0x0306`, 112 lack `Materials`, 16 at `MAT4`, all 128 lack `MAT5`, `MM64`, `MSHL v2` |
| `mediaprophet/ecopunk/assets/demo-rebuild-2026-10-29` | Real asset | 41 | 0 | 41 | 0 | 0 | 0 | `NEEDS_UPGRADE` — all 41 lack `HOLO 0x0306`, `MAT5`, `MM64`, `MSHL v2` |
| `mediaprophet/ecopunk/assets/terrain` | Real asset | 14 | 0 | 13 | 0 | 0 | 0 | `NEEDS_UPGRADE` — all 14 lack `HOLO 0x0306`, `MAT5`, `MM64`, `MSHL v2`; `talbingo_heightfield.10d` has empty section table (`off=0, cnt=0`) |
| `mediaprophet/ecopunk/assets/production-studies` | Real asset | 3 | 0 | 3 | 0 | 0 | 0 | `NEEDS_UPGRADE` — lack `HOLO 0x0306`, `MAT5`, `MM64`, `MSHL v2` |
| `mediaprophet/ecopunk/assets/reference` | Real asset | 1 | 0 | 1 | 0 | 0 | 0 | `NEEDS_UPGRADE` — lacks `HOLO 0x0306`, `MAT5`, `MM64`, `MSHL v2` |
| `mediaprophet/qualiaDB/docs/assets-stream` | Published stream | 261 | 143 | 76 | 0 | 0 | 0 | `NEEDS_UPGRADE` — 118 lack `HOLO 0x0306`, 185 lack `Materials`, 76 at `MAT4`, all 261 lack `MAT5`, `MM64`, `MSHL v2` |
| `mediaprophet/qualiaDB/docs/playground` | Published demo | 61 | 61 | 61 | 0 | 0 | 0 | `NEEDS_UPGRADE` — all 61 have `HOLO` + `MAT4`, lack `MAT5`, `MM64`, `MSHL v2` |
| `mediaprophet/ecopunk/docs/qa` | Historical QA evidence | 48 | 0 | 48 | 0 | 0 | 0 | **DO NOT MUTATE** (historical QA snapshots; all 48 lack `HOLO`, `MAT5`, `MM64`, `MSHL v2`) |
| `mediaprophet/synth/docs/production-core` | Historical evidence & smoke fixture | 157 | 0 | 4 | 0 | 0 | 0 | **DO NOT MUTATE** (includes `evidence/attributed-handoff-smoke/fixture.10d` + tracer evidence) |

### Exact `intenteco/cotter-bend-river` `.10d` File Table (15 Files)

| File | Header | `HOLO 0x0306` | Material | `MM64` | `MSHL` | Size (B) |
|---|---|---|---|---|---|---:|
| `intenteco/cotter-bend-river/dist/cotter-bend-river.10d` | v2 | Yes | `MAT4` | No | None | 982,656 |
| `intenteco/cotter-bend-river/dist/cotter-bend-river-pbr.10d` | v2 | Yes | `MAT4` | No | None | 982,656 |
| `intenteco/cotter-bend-river/dist/cotter-bend-river-hero-bend.10d` | v2 | Yes | `MAT4` | No | None | 103,296 |
| `intenteco/cotter-bend-river/dist/lods/lod0.10d` | v2 | Yes | `MAT4` | No | None | 1,094,912 |
| `intenteco/cotter-bend-river/dist/lods/lod1.10d` | v2 | Yes | `MAT4` | No | None | 591,104 |
| `intenteco/cotter-bend-river/dist/lods/lod2.10d` | v2 | Yes | `MAT4` | No | None | 437,632 |
| `intenteco/cotter-bend-river/dist/lods/cotter-bend-river-lod0.10d` | v2 | Yes | `MAT4` | No | None | 916,288 |
| `intenteco/cotter-bend-river/dist/lods/cotter-bend-river-lod0-a472b6161d43.10d` | v2 | Yes | `MAT4` | No | None | 916,288 |
| `intenteco/cotter-bend-river/dist/lods/cotter-bend-river-lod1.10d` | v2 | Yes | None | No | None | 404,480 |
| `intenteco/cotter-bend-river/dist/lods/cotter-bend-river-lod1-d19f322b1104.10d` | v2 | Yes | None | No | None | 404,480 |
| `intenteco/cotter-bend-river/dist/lods/cotter-bend-river-lod2.10d` | v2 | Yes | None | No | None | 309,184 |
| `intenteco/cotter-bend-river/dist/lods/cotter-bend-river-lod2-63001a085d6d.10d` | v2 | Yes | None | No | None | 309,184 |
| `intenteco/cotter-bend-river/dist/variants/aa2993454a4e8728c7b7c5f974c6449379814e05d25b6ac885b16d2c3deec783.10d` | v2 | Yes | `MAT4` | No | None | 361,856 |
| `intenteco/cotter-bend-river/dist/variants/catchment-600m-water.10d` | v2 | **No** | `MAT4` | No | None | 352,728 |
| `intenteco/cotter-bend-river/dist/variants/cotter-river-gis-f031820d7b10.10d` | v2 | Yes | `MAT4` | No | None | 370,752 |

---

## 3. Binary `.hmc` Bundle Audit (24 Files)

**`UP_TO_DATE` Gate:** Canonical `QBDL` v1 magic (not legacy `PK\x03\x04` ZIP), `BUNDLE_FLAG_PAGE_ALIGN_4096` (`flags == 1`), header-discoverable `manifest/ontological_index.cborld`, and content-addressed `textures/svt/*.ktx2` or `textures/exr/*.exr` entries.

**Summary:**
- Legacy `PK\x03\x04` ZIP `.hmc` bundles on disk: **0 / 24** (all 24 are `QBDL` v1).
- `QBDL` v1 `flags == 1` (4 KB page-aligned): **1 / 24** (`intenteco/cotter-bend-river/dist/cotter-bend-river.hmc`).
- `QBDL` v1 `flags == 0` (64 B aligned, unaligned for 4 KB mmap): **23 / 24**.
- `manifest/ontological_index.cborld` present: **0 / 24**.
- `textures/svt/*.ktx2`, `textures/exr/*.exr`, or `materials/dag/*.json` present: **0 / 24**.
- `textures/sha256/*` present: **5 / 24** (`cotter-bend-river.hmc`: 12, `ecopunk-east-coast.hmc`: 4, 3 `ecopunk/docs/qa/.../image-*.hmc`: 3 each).

### Real Authored / Published `.hmc` Bundles (`8` Files — `NEEDS_UPGRADE`)

| # | Path | Format & Flags | Entries | `ontological_index` | `svt` / `exr` / `dag` | `sha256` Tex | Missing |
|---:|---|---|---:|---|---|---:|---|
| 1 | `intenteco/cotter-bend-river/dist/cotter-bend-river.hmc` | `QBDL` v1, `flags=1` (4 KB) | 38 | No | 0 / 0 / 0 | 12 | `manifest/ontological_index.cborld`, `textures/svt` or `exr`, `materials/dag`, `MAT5`+`MM64`+`MSHL v2` on 6 embedded `.10d` |
| 2 | `intenteco/cotter-bend-river/dist/variants/lush-woodland-water.hmc` | `QBDL` v1, `flags=0` | 3 | No | 0 / 0 / 0 | 0 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr`, embedded `.10d` upgrades |
| 3 | `mediaprophet/ecopunk/assets/models/corymbia-aparrerinja/corymbia-aparrerinja.hmc` | `QBDL` v1, `flags=0` | 41 | No | 0 / 0 / 0 | 0 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr` |
| 4 | `mediaprophet/ecopunk/assets/packs/ecopunk-east-coast.hmc` | `QBDL` v1, `flags=0` | 45 | No | 0 / 0 / 0 | 4 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr` |
| 5 | `mediaprophet/ecopunk/assets/production-studies/eucalypt-spray-r1/revisions/2026-10-29/eucalypt-spray.hmc` | `QBDL` v1, `flags=0` | 11 | No | 0 / 0 / 0 | 0 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr` |
| 6 | `mediaprophet/ecopunk/assets/reference/community-grounds-growing-station/outputs/round1-film-006/hmc/growing-station.hmc` | `QBDL` v1, `flags=0` | 7 | No | 0 / 0 / 0 | 0 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr` |
| 7 | `mediaprophet/qualiaDB/docs/playground/anatomy-female.hmc` | `QBDL` v1, `flags=0` | 22 | No | 0 / 0 / 0 | 0 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr` |
| 8 | `mediaprophet/qualiaDB/docs/playground/anatomy-male.hmc` | `QBDL` v1, `flags=0` | 18 | No | 0 / 0 / 0 | 0 | `flags=1` (4 KB), `ontological_index.cborld`, `svt`/`exr` |

### Historical QA Evidence & Smoke Fixtures (`16` Files — **DO NOT MUTATE**)

All 16 are `QBDL` v1, `flags=0`, without `ontological_index.cborld` or `svt`/`exr` — retained as immutable historical evidence / smoke-test artifacts:
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-25/batch-6/rounds/round2/evidence/baseline/growing-station.hmc`
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-26/image-completion/gpu-attempt-1/image-child-resaved-gpu.hmc`
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-26/image-completion/gpu-attempt-1/image-completed.hmc`
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-26/image-completion/gpu-attempt-1/image-saved-gpu.hmc`
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-26/round9/actual-budget/reference-output/diagnostic-equipment.hmc`
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-26/round9/final/reference-output/diagnostic-equipment.hmc`
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-27/round6-produced-assets/community-grounds-growing-station/{cartoon,film,open_world_game}/hmc/growing-station.hmc` (3 files)
- `mediaprophet/ecopunk/docs/qa/implementation-2026-10-27/round6-produced-assets/corymbia-aparrerinja/{cartoon,film,open_world_game}/hmc/corymbia-aparrerinja.hmc` (3 files)
- `mediaprophet/synth/docs/production-core/evidence/attributed-handoff-smoke/fixture.hmc` (explicit smoke fixture)
- `mediaprophet/synth/docs/production-core/evidence/joined-tracer-01/production-{1,2,3}.hmc` (3 files)

---

## 4. Manifests, Ontologies & Scene Specs Audit (`1,169` Files)

Scanned `13` `.q42.yaml/.yml`, `840` `.vibe`, and `316` `.n3` files (plus auxiliary `*.yaml`/`*.yml`/`*.json` scan for `payload_key` / `twin_family_manifest`).

### 4.1 Legacy `payload_key` (Without `parcel_key`)
- **0** occurrences in `.q42.yaml/.yml`, `.n3`, or `.vibe` files across all 20 repositories.
- *(Only auxiliary JSON match: `mediaprophet/WIP/docs/sota-render-work-packets.json`, which documents the migration contract itself.)*

### 4.2 Legacy `"digital twin"` / `twin_family_manifest` on Living Organisms/Taxa
- **0** occurrences applied to living organisms, species, or taxa.
- **3** verified non-living `EngineeredTwin` references (clean — no violation):
  - `mediaprophet/qualiaDB/core-ontologies/physical-anchor-custody.n3` (L58: `Profile A Fabrication & Digital Twin Anchor (Anchor128)`)
  - `mediaprophet/webizen-website/data/ewm/packs/qualiadb-showcase/qualiadb-showcase.n3` (L114–115: off-grid solar & thermal hardware station)
  - `mediaprophet/webizen-website/data/ewm/packs/qualiadb-showcase/qualiadb-showcase.vibe` (L14, L61: off-grid camper solar/LiFePO4/inverter station)

### 4.3 Prohibited `"sovereign"` / `"self-sovereign"` Vocabulary
- **3 real authored `.vibe` files (`NEEDS_UPGRADE`):**
  - `mediaprophet/synth/examples/swamp_wallaby.vibe` — L554 (`author: "Synth Sovereign Asset & Ontology Studio"`)
  - `mediaprophet/synth/examples/tray_environment.vibe` — L157, L158, L171 (`Sovereign Software Architecture`, `Synth Sovereign Asset & Ontology Studio`, `Sovereign Runtime`)
  - `mediaprophet/synth/examples/quality/fauna.vibe` — L554 (`author: "Synth Sovereign Asset & Ontology Studio"`)
- **11 verbatim international-law primary texts (**DO NOT MUTATE**):**
  - `mediaprophet/qualiaDB/core-ontologies/regional/commonwealth-charter.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/convention-rights-persons-disabilities.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/declaration-granting-independence-colonial-countries-and-peoples.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/declaration-race-and-racial-prejudice.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/declaration-right-development.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/declaration-rights-persons-belonging-national-or-ethnic.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/general-assembly-resolution-1803-xvii-14-december-1962-permanent.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/international-convention-against-recruitment-use-financing-and.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/united-nations-millennium-declaration.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/universal-declaration-eradication-hunger-and-malnutrition.n3`
  - `mediaprophet/qualiaDB/core-ontologies/un-instruments/vienna-declaration-and-programme-action.n3`

### 4.4 Legacy `"3D Asset"` / `"3D Scene"` Labels
- **1 ontology file for review (`Track A/C` — `core-ontologies/`):**
  - `mediaprophet/qualiaDB/core-ontologies/source-asset-licensing.n3` (L15, L30, L31, L142, L151, L156, L162 — labels describing converted external `.glb`/`.obj`/`.stl` files; coordinate with ontology track before editing).
- **1 intentional test fixture (**DO NOT MUTATE**):**
  - `mediaprophet/qualiaDB/crates/vibe/fixtures/n9_3d_scene.vibe` (L1: `// VibeScript 0.1 — 3D scene fixture`).

### 4.5 `.q42.yaml` / `.q42.yml` `PC-PAYDOWN-1.0` & `M0–M3` Maturity Coverage (`13` Files)

| Path | Category | `PC-PAYDOWN-1.0` | `M0–M3` Maturity | Status |
|---|---|---|---|---|
| `mediaprophet/ecopunk/materials/hero_materials_m64_spectral.q42.yaml` | Material/Asset | Yes | Yes | `UP_TO_DATE` |
| `mediaprophet/ecopunk/vertical_slice/phase3_reference_vertical_slice.q42.yaml` | Vertical Slice | Yes | Yes | `UP_TO_DATE` |
| `mediaprophet/ecopunk/materials/procedural_dag_and_qac_profiles.q42.yaml` | Material/Asset | Yes | No | `NEEDS_UPGRADE` (add `M0–M3`) |
| `mediaprophet/ecopunk/manifest.q42.yaml` | Environment/Asset | No | No | `NEEDS_UPGRADE` (add `PC-PAYDOWN-1.0` + `M0–M3`) |
| `mediaprophet/ecopunk/data/catalogs/east_coast_study_sites.q42.yaml` | Study Catalog | No | No | `NEEDS_UPGRADE` (add `PC-PAYDOWN-1.0` + `M0–M3`) |
| `intenteco/cotter-bend-river/manifest.q42.yaml` | Environment/Asset | No | No | `NEEDS_UPGRADE` (add `PC-PAYDOWN-1.0` + `M0–M3`) |
| `mediaprophet/poet/qap.q42.yaml` | QAP App Package | No | No | `NEEDS_UPGRADE` (QAP ODRL/maturity review) |
| `mediaprophet/poet/vibe/pcon_sound_spatial_hrtf.pcon.q42.yaml` | PCON Module | No | No | `NEEDS_UPGRADE` (add `PC-PAYDOWN-1.0` + `M0–M3`) |
| `mediaprophet/qap-compiler/examples/iot-robotics-headless-qap/qap.q42.yaml` | QAP Example | No | No | `NEEDS_UPGRADE` (QAP ODRL/maturity review) |
| `mediaprophet/qap-compiler/examples/iot-shop-signage-display-qap/qap.q42.yaml` | QAP Example | No | No | `NEEDS_UPGRADE` (QAP ODRL/maturity review) |
| `mediaprophet/qap-compiler/examples/reference-qap/qap.q42.yaml` | QAP Example | No | No | `NEEDS_UPGRADE` (QAP ODRL/maturity review) |
| `mediaprophet/webizen-browser/qaps/personalisation-starter/manifest.q42.yaml` | QAP Starter | No | No | `NEEDS_UPGRADE` (QAP ODRL/maturity review) |
| `mediaprophet/webizen-browser/qaps/social-web-starter/manifest.q42.yaml` | QAP Starter | No | No | `NEEDS_UPGRADE` (QAP ODRL/maturity review) |

---

## 5. Actionable Migration Plan by Repository (`WP-SOTA-23`)

| Priority | Repository | Real Authored Targets to Migrate | Preserved Fixtures / Evidence (**Do Not Mutate**) | Concrete Upgrade Actions |
|---:|---|---|---|---|
| **P1** | `intenteco/cotter-bend-river` | `15` `.10d`, `2` `.hmc`, `1` `manifest.q42.yaml` | `0` | Re-cook `cotter-bend-river.vibe` via `synth` with `MAT5` + `MM64` + `MSHL v2` + `HOLO 0x0306` (including `catchment-600m-water.10d`), re-pack both `.hmc` bundles with `flags=1` (4 KB) + `manifest/ontological_index.cborld` + `textures/svt/*.ktx2` / `textures/exr/*.exr` / `materials/dag/*.json`, and add `PC-PAYDOWN-1.0` + honest `M0`–`M3` maturity to `manifest.q42.yaml`. |
| **P1** | `mediaprophet/synth` | `3` `.vibe` examples (`swamp_wallaby.vibe`, `tray_environment.vibe`, `quality/fauna.vibe`) | `157` `.10d` + `4` `.hmc` under `docs/production-core/evidence/` | Replace prohibited `"Sovereign"` wording in the 3 `.vibe` examples with human-rights / human-agency vocabulary; leave `docs/production-core/evidence/**` untouched as historical/smoke fixtures. |
| **P2** | `mediaprophet/ecopunk` | `187` `.10d`, `4` `.hmc`, `3` `.q42.yaml` (`manifest.q42.yaml`, `east_coast_study_sites.q42.yaml`, `procedural_dag_and_qac_profiles.q42.yaml`) | `48` `.10d` + `12` `.hmc` under `docs/qa/` | Batch-upgrade `assets/**` `.10d` containers (`HOLO 0x0306` + `MAT5` + `MM64` + `MSHL v2`; repair/rebuild `assets/terrain/talbingo_heightfield.10d` bare header), re-pack the 4 production `.hmc` bundles to `flags=1` (4 KB) + `ontological_index.cborld` + `svt`/`exr`, and add `PC-PAYDOWN-1.0` + `M0–M3` to the 3 `.q42.yaml` files. |
| **P2** | `mediaprophet/qualiaDB` | `322` `.10d` + `2` `.hmc` (`docs/assets-stream/**`, `docs/playground/**`); review `core-ontologies/source-asset-licensing.n3` (Track A/C) | `1` `.vibe` fixture (`crates/vibe/fixtures/n9_3d_scene.vibe`), `11` verbatim UN/Commonwealth `.n3` treaty texts | Batch-upgrade `docs/assets-stream/` and `docs/playground/` `.10d` + `anatomy-{female,male}.hmc` to `HOLO 0x0306` + `MAT5` + `MM64` + `MSHL v2` + `flags=1` + `ontological_index.cborld`; never touch `n9_3d_scene.vibe` or verbatim UN/Commonwealth treaty files. |
| **P3** | `mediaprophet/poet`, `qap-compiler`, `webizen-browser` | `7` QAP/PCON `.q42.yaml` manifests | `0` | Add `PC-PAYDOWN-1.0` ODRL reference and `maturity_tier` (`M0`–`M3`) during QAP schema alignment. |
| **Clean** | Remaining 13 repos (`Aether`, `WIP`, `anvil`, `chora`, `cooperative-projects`, `etalon`, `hypermedia-production`, `license`, `rust-audit`, `vibe-script`, `webizen-website`, `wellfair`, `qualia-poiesis/website`) | `0` legacy `.10d`/`.hmc`/manifest upgrades required | `3` valid non-living `EngineeredTwin` refs in `webizen-website` | No binary asset migration needed. |
