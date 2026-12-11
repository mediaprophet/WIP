# Webizen Native Product, Directory, Commons & `:4242` Bridge — Sequenced Build Kick-Off Plan

**Document ID:** `PLAN-WEBIZEN-NATIVE-BUILD-KICKOFF-2026-12-03`  
**Companion Specification:** [`NATIVE-PRODUCT-ONTOLOGY-COMMONS-AND-DIRECTORY-SPEC.md`](./NATIVE-PRODUCT-ONTOLOGY-COMMONS-AND-DIRECTORY-SPEC.md)  
**Status:** Implemented, Pin-Aligned & Qualified Across Waves 0–4 (`WP-NP-01` .. `WP-NP-11`, `2026-12-04`) + Extended in [`EMF-FIRST-ETALON-003-COLAB-AND-CLIENT-INSTALLERS.md`](./EMF-FIRST-ETALON-003-COLAB-AND-CLIENT-INSTALLERS.md) (`etalon 0.0.3`, `432` Morphisms, Colab Wave v2, WellFair Zero-Heap Atlas & Client-OS Guest Installers, `2026-12-05`)  
**Date:** 2026-12-05 (`Australia/Sydney`, `en-AU`)  
**Copyright (c) 2026 Timothy Charles Holborn**  
**License:** Attribution-NonCommercial-NoDerivatives 4.0 International (`CC BY-NC-ND 4.0`)

---

## 1. Complete Chat-History Requirements Traceability Matrix (Turns 1–15)

Every requirement articulated from the opening turn of this design session through build kick-off is explicitly mapped below to its owning work packet(s), prerequisite ordering, and verification gate so earlier foundational requirements are never overshadowed by later additions:

| Turn | Core User Requirement (Full Session Audit) | Owning Packet(s) | Hard Ordering / Runtime Gate |
| :--- | :--- | :--- | :--- |
| **Turn 1A** | **Downloadable Desktop & Mobile Native Product** (retiring Tauri/WebView2 as destination; honouring Dual-SKU `Guest Shell` + `/opt/webizen` Debian 13 `Trixie` Appliance overlay & Three-Ring Licence Fence, plus native Mobile Android/iOS/Debian `arm64`/AVF `pKVM` + companion pairing). | `WP-NP-07`, `WP-NP-08`, `WP-NP-09`, `WP-NP-11` | `WP-NP-11` smoke-tests downloadable Desktop & Mobile artefacts with zero `libwebkit2gtk`/Wry runtime requirement on primary path. |
| **Turn 1B** | **Incorporate Synth (`400` → `432` morphisms) Alongside Browser & Core Qaps** (`Poet`, `WellFair`, `Cooperative Projects`, Three-Mode Browser with isolated `MPL-2.0` `chora-worker`) without swallowing standalone Synth `:8787+`. | `WP-NP-08`, `WP-NP-09`, `WP-NP-11`, `WP-10` | In-process `webizen-ua-os` `432`-morphism workbench + bundled `synth.exe`/`synth-mcp.exe` in Client-OS Guest Installers + `:8787+` service discovery; `E0` MPL ring-fence verified in `WP-NP-09`. |
| **Turn 1C** | **`webizen.au` & Online Environments Use Local Native Engine Rather Than WASM/WebGL** whenever local product is present. | `WP-NP-06`, `WP-NP-08` | `world-host` decoupled from `wasm32`-only gate; native execution bypasses WASM/WebGL completely when local host/`:4242` is active. |
| **Turn 1D** | **Social & Relational Directory MUST Work BEFORE End-User Asset Creation** (asset creation, attribution, co-creation & sharing permissions work *via* social relations, connecting people and non-person entities). | `WP-NP-04` → `WP-NP-05` & `WP-NP-07` → `WP-NP-08` | **Hard Prerequisite Gate:** `WP-NP-04` precedes `WP-NP-05`/`WP-NP-08`; hosted Synth/Poet fails closed with onboarding prompt until Sanctuary Principal + Directory relation/scope exists. |
| **Turn 1E** | **Multi-Entity Relational Directory (Not Simply an Addressbook, Illustratively Rich Like AD/LDAP Yet Fundamentally Different):** Connects natural persons, groups/households, organisations/coops/schools/clinics, `agent:software`, paired IoT/devices, places/ecosystems, agreements & projects via pairwise `did:qi` Two-Category Connection Ceremonies (`StrangerZeroPriorHistory` vs. `ClaimedPriorConnection`) and offline store-and-forward (`webizen-hostd` / Pocket Co-Signer). | `WP-NP-01`, `WP-NP-04`, `WP-NP-07` | Round-trip `.q42` + two-instance pairwise ceremony tests across both `Entity` and `Agent` subjects. |
| **Turn 2A** | **Qualia Network Protocols (`QDNF`), Pre-Billing Usage Metering & Permissive Commons Semantic Engine Running on Native Setup:** Live `SocialWebNet` WireGuard, Nym bearer, `Q-CDN`, $O(1)$ `NQuin` `QPolicy` DNS; 5 orthogonal meters (`EnergyJoules`, `TimeSeconds`, `TypedCompute`, `ByteTime`, `NetBytes` with `Unknown != 0` & zero automatic debt); 42 MiB `SlgArena` `WebizenSentinel` delivering `permissive-commons.n3` rules (`PermissiveRoutingLane` `0b00..0b11`). | `WP-NP-03`, `WP-NP-07`, `WP-NP-11` | Replace `services/daemon.rs` sleep stubs; `/health` & integration tests prove live `QDNF`, non-zero meters, and `QPolicy` lane enforcement on `:4242` boot. |
| **Turn 2B** | **Define Semantic Tokens / Ontological Currencies & Pre-Funded Credit Rules:** 6 disjoint CBOR-LD (`0xD9 0x05 0x01`) + `COSE_Sign1` + `NQuin48` classes bound to `.q42` SHACL/N3, plus `ProviderAllocationCredit` (`ReturnToProvider`, `CarryForward`, `DelegateToCommonsPool`, zero overdraft). | `WP-NP-01`, `WP-NP-02`, `WP-NP-07` | SHACL unit-conflation firewalls in `ontological-currencies.n3` + integer `div_round_bankers` ledger tests (`GATE-S3`). |
| **Turn 3** | **Online Systems Run in WASM / WebGPU-or-WebGL2 If and Only If No Local Native System Is Running on Port `:4242`:** Applies across `webizen.au`, online Poet, and online Thoughtware Galaxy (`ENV-05`/`ENV-06` disconnect/recovery safe). | `WP-NP-03`, `WP-NP-06`, `WP-NP-10` | Scoped `127.0.0.1:4242` origin/capability probe (`REQ-HOST-008`); automated fallback & reconnect tests. |
| **Turn 4** | **User-Organised Directory (Starter Suggestions + Semantic Instruments + Personal Ontology, Never AD/LDAP Lock-In):** Remove `builtin: true` locked categories; provide dismissible/renameable `dir:Proposed` starter suggestions, `si:InstrumentPackage` (`collect != activate`) mounting, and custom Personal Ontology (`.q42` + `Q42LEX` + SKOS/N3 lenses). | `WP-NP-04`, `WP-NP-07` | Test discarding 100% of starter suggestions and organising entries solely via Personal Ontology + activated Semantic Instruments. |
| **Turn 5** | **Top-Level Ontology Triad (`Entities`, `Agents`, `Guardianship Relations`):** Co-primary RDFS + SHACL root (zero `owl:Thing` on living beings/human relations) with 4 disjoint `GuardianshipRelation` regimes. | `WP-NP-01`, `WP-NP-04`, `WP-NP-10` | `synth_compile_q42` + `qualia-core-db` startup ontology loader & SHACL disjointness verification (`GATE-S4`). |
| **Turn 6** | **Historical `FOAF` Lineage & `agent:software`:** Preserve operational utility of `foaf:Agent` / `prov:Agent` (specifically `agent:software` / `prov:SoftwareAgent` / `values:ArtificialAgent`) via loss-aware `skos:closeMatch` while quarantining obsolete FOAF 0.1 terms at `qualia-solid-bridge` and grounding human dignity in `self:MoralFrame`. | `WP-NP-01`, `WP-NP-02` | `top-level-entity-agent-guardianship.n3` + `license-rights.n3` SHACL checks ensuring `agent:software` never holds `self:Dignity`. |
| **Turn 7** | **Compositional `Entity` Layer for `agent:software` & Plural Principals (`EntityContextStack`):** Attach `1..N` Principals alongside contextual/institutional `Entity` semantics (`School`, `Business`, `Clinic`, `Cooperative`, plural `Jurisdiction`s) with human-rights precedence & paraconsistent `0x30` conflict holding. | `WP-NP-01`, `WP-NP-02`, `WP-NP-05`, `WP-NP-10` | Multi-principal + multi-entity ABAC & paraconsistent `OP_CONTRADICTION` (`0x30`) unit tests in `qualia-cooperative-core`. |
| **Turn 8A** | **"My Agents" Provenance & Full Construct Cost History (Including Unemployed Attempts):** Human creator = Principal; compute/tokens/subscriptions/energy = purchased supply `Entity` inputs; AI tools (`Antigravity`, `Grok`, `Codex`, `Colab`) = contracted `"my agents"` (`values:actsFor` Principal, zero OpenAI/Google/vendor authorship claim); `.qar` construct history rolls up both employed and exploratory/unemployed R&D costs. | `WP-NP-02`, `WP-NP-05` | `.10d`/`.hmc` `PROV` + `CBLD` + `.qar` lineage tests verifying non-vendor Principal attribution and unemployed-iteration cost inclusion. |
| **Turn 8B** | **Dual Commercial Licensing Regimes & Multi-Decade `FoundationalBootstrappingTranche`:** Regime A (`SelfExtinguishingCommonsProfile`: `$0` natural persons, legal personalities pay labour + time + compute/AI + humanitarian-ICT multiplier until discharged into **community works** via Stage 9 with `Pool Funded != Contributor Paid`) vs. Regime B (`OngoingCommercialRoyaltyProfile`: perpetual commercial fees gated on `WellfairFairnessRightsReview`); `FoundationalBootstrappingTranche` records decades of foundational works/costs for Timothy Charles Holborn & collaborators paid down by **legal personalities**. | `WP-NP-01`, `WP-NP-02`, `WP-NP-05`, `WP-NP-07` | `qualia-cooperative-core` & `coop-ledger` tests proving single-counted foundational tranche pay-down by `values:LegalPerson` and `GATE-S5` payout separation. |
| **Turn 9** | **Group Works, Defined Projects & Civics Topic / Law / Public-Service-Pattern Inquiries:** `WorkScopeKind::{DefinedProject, GroupWork, TopicOrServicePatternInquiry}` enabling communities (**civics**) to illustrate where laws or public-sector service patterns (e.g., *addressing homelessness*) fail lived reality, captured into actionable build documentation. | `WP-NP-02`, `WP-NP-07`, `WP-NP-10` | End-to-end homelessness / service-pattern inquiry test linking `coop-ledger`, Poet CML, Thoughtware Galaxy `0x30` arcs, and Synth twin refs. |
| **Turns 10–12** | **Flagship "Thoughtware Galaxy" Ontology Studio (Much Better Than Protégé) + `VirtualEntity` / `VirtualProperty` + Full UTF & Semantic Definition of Unrecorded Words/Terms:** Optimistic Synth-crafted 3D/10D studio exposing 40+ QualiaDB modalities, `VirtualEntity`/`VirtualProperty` over `[q,v,w,x,y,z,t,α,μ,σ]`, full UTF-8/UTF-16/UAX #9 BiDi/HarfBuzz, and `Q42LEX` v4 intensional/multi-modal definition of unrecorded words/neologisms/Indigenous terms with live Gazetteer/CML activation. | `WP-NP-10`, `WP-NP-07` | Mint unrecorded multi-script/multi-modal term into `Q42LEX` v4, query `VirtualEntity` + `VirtualProperty` in Thoughtware Galaxy, export `QECP` PDF & `si:InstrumentPackage`. |
| **Turn 13** | **Anvil-Selected Fastest Native Backend (`Vulkan`, `CUDA`, `Metal`, `DX12`, `NPU`) — Never Run in WASM Unless Necessary Due to Lack of Local Runtime:** Hardware routing via Anvil `NodeProfile64` (`.np64`) + `anvil_bind.rs` + `etalon-wgsl-forge` roofline/bandit. | `WP-NP-06`, `WP-NP-08`, `WP-NP-10`, `WP-NP-11` | Native backend selection tests + `:4242` runtime bypass verification ensuring zero WASM execution when local runtime is installed. |
| **Turns 14–15** | **Cost/Performance Agent Routing, Active Lead-Supervisor Code Review/Remediation & Full Chat-History Plan Completeness:** Tiered `flash_lite`/`flash`/`pro` subagent assignment, line-by-line supervisor inspection & direct fixes, and complete Turn 1–15 plan traceability. | All (`WP-NP-01` .. `WP-NP-11`) | Enforced by §2 Execution & Safety Rules and `GATE-S1..S6` supervisor sign-off receipts. |

---

## 2. Execution & Safety Rules for Build Agents

1. **Disjoint Write Ownership & Single Cargo Coordinator:** Parallel implementation workers own disjoint file sets. One coordinator per workspace runs `cargo check` / `cargo test` using dedicated `--target-dir` paths so concurrent builds never contend on Cargo locks.
2. **Live Synth MCP Safety:** Never build into `C:\github\synth\target` or `C:\github\synth\target-studio` and never terminate live `synth-mcp.exe` or port `8800` processes. Use `C:\github\synth\target-prod` or an isolated `--target-dir`.
3. **Chora Ring-Fence (`MPL-2.0`):** Keep `C:\github\chora` (`webizen-WWW-engine`) strictly isolated in its own workspace and sibling worker process. Zero `qualia-*` or `webizen-*` crates may be added to `chora`.
4. **Honest Evidence Discipline (`agent-accountability.n3`):** Distinguish source edits, `cargo check`, executed unit/integration tests, and live GPU/window/network runtime verification. Never claim completion without citing the executed command and actual result.
5. **Strict Human-Rights Nomenclature:** Pass `validate_human_centric_nomenclature` with zero prohibited citizen-ideology or banned terms (`GATE-S4`), using **human rights**, **human dignity**, **human agency**, **natural person**, **moral and material interests of the author**, **selfhood / Sanctuary**, and **Permissive Commons**. Enforce RDFS + SHACL Non-`owl:Thing` rules for living beings and human relations.
6. **File-Size, Zero-Heap & Integer Math Hygiene (`qualiaDB/AGENTS.md` §0-A, §0-B & `GATE-S1..S6`):** Keep every newly created or refactored `.rs` file strictly `< 500` lines (`< 360` lines in `poet_host/invoke/**`), zero `Vec`/`String`/`Box` in `AllocationClass::HotZeroHeap` kernels, integer minor-unit (`i64`/`i128`) + basis-point (`u32`) `div_round_bankers` financial arithmetic, and zero `rusqlite`/`todo!()`/`unimplemented!()`.
7. **Cost/Performance Model Selection & Independent Lead-Supervisor Review:**
   - **`flash_lite`:** Fast forensic scans (line counts `< 500`, nomenclature checks, zero-stub/zero-SQLite audits).
   - **`flash`:** Well-bounded declarative N3/SHACL authoring, schema/DTO extensions, and UI wiring (`WP-NP-01`, `WP-NP-04`, `WP-NP-05`, `WP-NP-07`).
   - **`pro`:** Complex multi-principal/paraconsistent Rust engines, async `:4242` `QDNF`/metering daemons, cross-target Anvil `Vulkan`/`CUDA`/`Metal` vs. WASM decoupling, `chora-worker` MPL isolation, and the 10D Thoughtware Galaxy + `Q42LEX` v4 UTF Unrecorded-Term Studio (`WP-NP-02`, `WP-NP-03`, `WP-NP-06`, `WP-NP-08`, `WP-NP-09`, `WP-NP-10`).
   - **Lead Supervisor (`inherit`):** Reviews every subagent diff line-by-line, directly fixes any subtle architectural, UX, or edge-case defects so product quality never suffers, runs isolated serial `cargo check` / `cargo test` verification, and signs off `GATE-S1..S6` before advancing waves.

---

## 3. Dependency Wave Overview (Enforcing Social Directory Before End-User Asset Creation)

```mermaid
flowchart TD
    subgraph Wave0["Wave 0: Ontologies & Core Contracts (qualiaDB)"]
        WP01["WP-NP-01: Top-Level Entity · Agent (FOAF/agent:software) · Guardianship\n& Ontological Currencies (core-ontologies/*.n3)"]
        WP02["WP-NP-02: Multi-Principal + EntityContext AgencyDelegation,\nCivics Topic Scopes & FoundationalBootstrappingTranche"]
    end

    subgraph Wave1["Wave 1: Native :4242 Daemon, Metering & User-Organised Directory"]
        WP03["WP-NP-03: Native :4242 Daemon Boot — Live QDNF,\n5 Orthogonal Usage Meters & Permissive Commons Gate"]
        WP04["WP-NP-04: User-Organised .q42 Relational Directory Engine\n(Pairwise Connection + Suggestions + Instruments + Personal Ontology)"]
    end

    subgraph Wave2["Wave 2: Directory-Gated Synth Provenance, Thoughtware Galaxy & :4242 Bridge"]
        WP05["WP-NP-05: Directory-Gated 'My Agents' Asset Provenance,\n.qar Cost Lineage & Dual Licensing Regimes in Synth / Hypermedia"]
        WP06["WP-NP-06: Decouple world-host & Wire :4242 Probe\n(Anvil Vulkan/CUDA/Metal/DX12 <-> No-Runtime WASM Fallback)"]
        WP10["WP-NP-10: Flagship 'Thoughtware Galaxy' Ontology Studio\n(Virtual Entities/Properties + UTF Unrecorded Terms + 40 Modalities)"]
    end

    subgraph Wave3["Wave 3: Desktop/Mobile OS-Shell Integration & Dual-SKU / Mobile Installers"]
        WP07["WP-NP-07: Wire Real .q42 Directory, SocialWebNet\n& Topic/Project Commons UI into webizen-os-shell (Prerequisite)"]
        WP08["WP-NP-08: Directory-Gated 400-Morphism Synth & Anvil Native GPU\nwebizen.au Surface in webizen-os-shell"]
        WP09["WP-NP-09: Chora Worker MPL Fence (E0) & Interactive\nOld-Web Browser Qualification"]
        WP11["WP-NP-11: Dual-SKU Desktop (Guest + Trixie Overlay) & Mobile\nPackaging, Etalon Pin Alignment & Runtime Receipt"]
    end

    WP01 --> WP02
    WP01 --> WP03
    WP02 --> WP04
    WP02 --> WP05
    WP04 --> WP05
    WP01 --> WP10
    WP03 --> WP06
    WP03 --> WP10
    WP04 --> WP07
    WP07 --> WP08
    WP05 --> WP08
    WP06 --> WP08
    WP07 --> WP11
    WP08 --> WP11
    WP09 --> WP11
    WP10 --> WP11
```

---

## 4. Detailed Work-Packet Register (`WP-NP-01` – `WP-NP-11`)

### `WP-NP-01` — Top-Level `Entity` · `Agent` · `Guardianship` Ontology & `ontological-currencies.n3`
- **Repository:** `C:\github\qualiaDB`
- **Owned Paths:**
  - `core-ontologies/top-level-entity-agent-guardianship.n3` *(new)*
  - `core-ontologies/ontological-currencies.n3` *(new)*
  - `core-ontologies/directory.n3` *(update `dir:party` / `dir:subject` to span `Entity` + `Agent`, preserve `dir:Proposed`)*
  - `core-ontologies/permissive-commons.n3` *(add Regime A `pc:SelfExtinguishingCommonsProfile` vs. Regime B `pc:OngoingCommercialRoyaltyProfile`, ratify `pc:CollectivePool`)*
  - `core-ontologies/license-rights.n3` *(reconcile `owl:Class` artifact/agent declarations to `rdfs:Class` + `sh:NodeShape` aligned with `prov:SoftwareAgent` / `values:ArtificialAgent`)*
- **Deliverables:**
  1. Define RDFS + SHACL shapes for `Entity` (world subjects + institutional/contextual frames: `School`, `Business`, `Clinic`, `Cooperative`, `Jurisdiction`, plus `VirtualEntity` / `VirtualProperty`), `Agent` (`NaturalPerson` grounded in `self:MoralFrame`, `LegalPerson`, `ArtificialAgent` / `agent:software` preserving operational `foaf:Agent` / `prov:Agent` lineage via loss-aware `skos:closeMatch` while keeping legacy FOAF 0.1 quarantined at `qualia-solid-bridge`), and the 4 disjoint `GuardianshipRelation` regimes (`HumanSupportedAgencyGuardianship`, `EcologicalAndCulturalCustodianship`, `CollectiveFiduciaryStewardship`, `InstrumentalApparatusGuardianship`).
  2. Define the 6 disjoint Ontological Currency / Semantic Token classes (`oc:ResourceObservationUnit`, `oc:ContributionProvenanceUnit`, `oc:FiniteRecoveryShare`, `oc:ProviderAllocationCredit`, `oc:ScopedEntitlementVoucher`, `oc:FiduciarySettlementUnit`) with SHACL unit-conflation firewalls and pre-funded `ProviderAllocationCredit` reconciliation (`ReturnToProvider`, `CarryForward`, `DelegateToCommonsPool`, zero overdraft).
- **Verification Gate:** Compile all modified/new `.n3` files into `.q42` via `qualia-cli` / `synth_compile_q42` with zero parser or SHACL errors; run startup ontology loader tests in `qualia-core-db`.

---

### `WP-NP-02` — Multi-Principal + `Entity` Context Delegation, Civics Topic Scopes & `FoundationalBootstrappingTranche`
- **Repositories:** `C:\github\qualiaDB` (`crates/qualia-cooperative-core`) and `C:\github\cooperative-projects` (`crates/coop-ledger`)
- **Owned Paths:**
  - `qualiaDB/crates/qualia-cooperative-core/src/agency_delegation.rs` *(and `< 500`-line submodules)*
  - `qualiaDB/crates/qualia-cooperative-core/src/projects.rs`
  - `qualiaDB/crates/qualia-cooperative-core/src/contribution_lifecycle.rs`
  - `cooperative-projects/crates/coop-ledger/src/lib.rs`
- **Deliverables:**
  1. Extend `AgencyDelegation` (preserving serde backward compatibility for existing records) to support `principals: Vec<PrincipalBinding>` (`1..N`) and `entity_contexts: Vec<EntityContextBinding>` (School, Business, Clinic, Cooperative, plural Jurisdictions) with fail-closed ABAC + paraconsistent `OP_CONTRADICTION` (`0x30`) conflict flagging.
  2. Add `WorkScopeKind::{DefinedProject, GroupWork, TopicOrServicePatternInquiry}` so community **civics** inquiries (e.g., *addressing homelessness*, statutory/welfare service pattern reviews) are first-class work containers alongside software/asset projects and group works.
  3. Add `FoundationalBootstrappingTranche` (multi-year/multi-decade underlying works and costs for Timothy Charles Holborn and collaborators, paid down via commercial licensing from `values:LegalPerson` incorporated entities) + `"My Agents"` `ContractedAgentSupplyRecord` (binding Principal `did:qi`, contracted `agent:software` instrument ref with zero OpenAI/Codex/Google/vendor authorship claim, provider compute/subscription/token/energy cost inputs, and `.qar` construct history covering **both employed and exploratory/unemployed R&D attempts**) feeding Stage 6–9 obligations, plus Regime A (`SelfExtinguishingCommonsProfile`) vs. Regime B (`OngoingCommercialRoyaltyProfile`) licensing profile tags.
- **Verification Gate:** `cargo test -p qualia-cooperative-core` and `cargo test -p coop-ledger` covering multi-principal/multi-entity evaluation, single-counted foundational pool pay-down by legal personalities, unemployed `.qar` R&D cost roll-up, `Pool Funded != Contributor Paid`, and civics topic inquiry contribution tracking.

---

### `WP-NP-03` — Native `:4242` Daemon Boot: Live `QDNF`, 5 Usage Meters & Permissive Commons Gate
- **Repository:** `C:\github\qualiaDB`
- **Owned Paths:**
  - `crates/qualia-core-db/src/services/daemon.rs` *(and `< 500`-line `daemon_qdnf_meters.rs`)*
  - `crates/qualia-core-db/src/services/webizen_server.rs`
  - `crates/qualia-core-db/src/net/qdnf/economics/`
- **Deliverables:**
  1. Replace the placeholder `tokio::time::sleep` tasks in `services/daemon.rs` on `127.0.0.1:4242` with actual initialization of the `QDNF` endpoint/session manager (`SocialWebNet` WireGuard + `SocialQdnfLink` + Nym bearer + `Q-CDN` byte-range seeder + $O(1)$ `NQuin` `QPolicy` DNS) immediately upon native environment setup.
  2. Wire the 5 orthogonal `MeterKind` counters (`EnergyJoules`, `TimeSeconds`, `TypedCompute`, `ByteTime`, `NetBytes`) into `:4242` request/query/eval/transfer execution, persisting append-only pre-billing `ResourceAccount` `.q42j` records (`ObservationQuality::Unknown != 0`, zero automatic personal debt).
  3. Enforce `PermissiveRoutingLane` (`0b00..0b11`) + 42 MiB `SlgArena` `WebizenSentinel` `QPolicy` admission delivering `permissive-commons.n3` semantic rules on `:4242` routes, exposing `/health` capability metadata (`qdnf_active`, `meters_active`, `permissive_commons_sentinel_active`) and scoped origin/session pairing for online systems (`webizen.au`, online Poet, online Thoughtware Galaxy, and local `.qap` hosts).
- **Verification Gate:** Integration test booting `:4242` on an ephemeral loopback port, verifying live QDNF session handshake, non-zero `TypedCompute`/`NetBytes`/`TimeSeconds` meter recording on `/eval` and `/query`, `Personal`/`Humanitarian` `$0` exemption vs. `Corporate` recovery quote, and unauthorized-origin rejection.

---

### `WP-NP-04` — User-Organised `.q42` Relational Directory Engine (Pairwise Connection + Suggestions + Semantic Instruments + Personal Ontology)
- **Repositories:** `C:\github\qualiaDB` (`crates/qualia-client-core`) and `C:\github\cooperative-projects` (`crates/coop-wallet-directory-chat`)
- **Owned Paths:**
  - `qualiaDB/crates/qualia-client-core/src/directory.rs` *(split into `< 500`-line submodules)*
  - `cooperative-projects/crates/coop-wallet-directory-chat/src/directory_and_agreements.rs`
- **Deliverables:**
  1. Remove hardcoded `builtin: true` AD/LDAP-style locked category assumptions; migrate `DirectoryCategory` / `VerifiedDirectoryEntry` to `.q42`-backed `NQuin48` + `Q42LEX` storage supporting both **`Entity`** (people, groups, schools/businesses/coops, paired IoT/devices, places/ecosystems, agreements, projects/topics) and **`Agent`** (`NaturalPerson`, `LegalPerson`, `agent:software`) subjects plus **`GuardianshipRelation`** and **`spc:SocialRelation`** links.
  2. Preserve and expose Two-Category Pairwise Connection Ceremonies (`StrangerZeroPriorHistory` vs. `ClaimedPriorConnection`), contextual `did:qi` `EnumeratedIdentity` (`KD-20` noisy-OR `< 1.0`), and offline store-and-forward (`webizen-hostd` / Pocket Co-Signer) metadata, plus a reusable **`DirectoryAssetReadinessGate`** verifying an active Sanctuary Principal + Directory relationship/scope before user asset creation (`Turn 1D`).
  3. Implement `dir:Proposed` starter suggestions (accept/attest, rename in any Unicode script, merge, or delete completely), mounting/unmounting of `si:SemanticInstrument` directory packs (`collect != activate`), and user-authored **Personal Ontology** concepts (`skos:Concept` hierarchies, `self:Facet`s, and custom N3 directory lenses).
- **Verification Gate:** Unit and `.q42` round-trip tests proving a user can discard 100% of starter suggestions, organise entries via a custom Personal Ontology + an activated Semantic Instrument, complete pairwise connection & `GuardianshipRelation` attachment across human, device, and river `Entity` subjects, gate user asset creation until Directory context is established, and enforce `spc:PersistenceClass` rules on relationship exit.

---

### `WP-NP-05` — Directory-Gated "My Agents" Provenance, `.qar` Cost Lineage & Licensing Regimes in Synth / Hypermedia
- **Prerequisites:** `WP-NP-02` and **`WP-NP-04` (Directory Readiness Gate)**
- **Repositories:** `C:\github\hypermedia-production` and `C:\github\synth`
- **Owned Paths:**
  - `hypermedia-production/crates/asset-production/src/compile_10d.rs` *(and `< 500`-line provenance submodule)*
  - `synth/src/host.rs`, `synth/src/changelog_licensing.rs`
- **Deliverables:**
  1. Extend `.10d` / `.hmc` `ProvenanceSection` (`PROV`) and `SymbolicRdfCborLdPayload` (`CBLD`) metadata so sealed assets bind:
     - Principal `did:qi` (`NaturalPerson` author/steward) + Directory social/organisational relation context,
     - Contracted `agent:software` `"My Agents"` session receipt (`values:actsFor` Principal, non-vendor attribution firewall) + AI/compute/token/subscription supply input references,
     - Metered creation resource readings (`EnergyJoules`, `TimeSeconds`, `TypedCompute`) + `.qar` construct history digest rolling up **both employed and exploratory/unemployed R&D iterations**,
     - Parent `WorkScope` (`DefinedProject`, `GroupWork`, `TopicOrServicePatternInquiry`, or `FoundationalBootstrappingTranche`), and
     - Licensing regime (`SelfExtinguishingCommonsProfile` vs. `OngoingCommercialRoyaltyProfile` with `WellfairFairnessRightsReview` ref).
  2. Enforce `DirectoryAssetReadinessGate` fail-closed when sealing non-scratch user assets in hosted mode (`Turn 1D`).
- **Verification Gate:** `synth_produce_present` / `compile_10d` tests verifying fail-closed rejection when Directory context is missing, deterministic `HOLO` (`0x0306`) + `PROV` + `CBLD` sealing once Directory context is provided, and `synth_verify_outputs` pass with full Principal + `"My Agents"` + `.qar` cost triples.

---

### `WP-NP-06` — Decouple `world-host` & Wire `:4242` Native-First Routing (Anvil `Vulkan`/`CUDA`/`Metal`/`DX12` ↔ No-Runtime WASM Fallback)
- **Repository:** `C:\github\webizen-website`
- **Owned Paths:**
  - `native/world-host/Cargo.toml`
  - `native/world-host/src/`
  - `site/runtime/` *(shared `:4242` discovery & session adapter)*
- **Deliverables:**
  1. Split `native/world-host` so `src/runtime/*` (`QualiaPortal` + `etalon-render` + `.q42` observer-path & `.hmc`/`.10d`/`.m64` streaming) compiles natively (`x86_64` / `aarch64`)—routing via **Anvil** (`NodeProfile64` `.np64`, `anvil-gpu`) + **Etalon** (`etalon-wgsl-forge` roofline & `bandit.rs` selector) to whichever accelerator is fastest on the host (**`Vulkan`**, **`CUDA`** `cuda_lane`, **`Metal`**, **`DX12`**, or **`NPU`**)—while keeping `wasm-bindgen` / `web-sys` inside a thin fallback `wasm_entry` module.
  2. Add the `127.0.0.1:4242` discovery, scoped capability pairing, and `ENV-06` disconnect/recovery client to `webizen-website`:
     - **Local `:4242` / native shell present & authorized** → run natively on the Anvil-selected accelerator (**never in WASM**).
     - **No local native runtime present on `:4242`** → fall back cleanly to browser **WASM + WebGPU/WebGL2**.
- **Verification Gate:** Both native host `cargo test` (exercising Anvil adapter/backend selection) and `cargo check --target wasm32-unknown-unknown` pass on `world-host`; runtime test confirms WASM is bypassed whenever `:4242` / native shell is live and used strictly as the no-local-runtime fallback.

---

### `WP-NP-07` — Wire Real `.q42` Directory, `SocialWebNet` & Topic/Project Commons into `webizen-os-shell` (Prerequisite to End-User Asset Creation)
- **Prerequisites:** `WP-NP-03` and `WP-NP-04` (must complete before enabling `WP-NP-08` user asset authoring)
- **Repository:** `C:\github\webizenai\webizen-os-shell`
- **Owned Paths:**
  - `crates/webizen-ua-os/Cargo.toml`, `crates/webizen-ua-os/src/` (directory/commons host adapters)
  - `src/components/volumes/communications.rs`, `src/components/volumes/projects.rs`, `src/components/volumes/wallet.rs`
- **Deliverables:**
  1. Replace the `Vec<String>` placeholder in `DirectoryVolume` (`communications.rs`) with the real `.q42` User-Organised Directory (`WP-NP-04`), supporting `Entity` + `Agent` + `GuardianshipRelation` cards, Two-Category Pairwise Connection Ceremonies (`StrangerZeroPriorHistory` / `ClaimedPriorConnection`), `dir:Proposed` suggestion curation, Personal Ontology lens creation, Semantic Instrument activation (`collect != activate`), and live two-node `did:qi` connection over `SocialWebNet` / `:4242`.
  2. Surface `DefinedProject`, `GroupWork`, `TopicOrServicePatternInquiry` (including the *addressing homelessness* / public-service-pattern workspace linking Poet CML & WellFair), `FoundationalBootstrappingTranche` pay-down status, live `:4242` usage meters, `ProviderAllocationCredit` balances, and the 6 Ontological Currency classes in `ProjectsVolume` and `WalletVolume`.
- **Verification Gate:** Two local `webizen-os-shell` / `:4242` instances complete a real pairwise relationship ceremony, persist custom Personal Ontology views across restart, and inspect metered `.q42j` resource & foundational obligation records.

---

### `WP-NP-08` — Directory-Gated 400-Morphism Synth & Anvil-Selected Native GPU `webizen.au` Surface in `webizen-os-shell`
- **Prerequisites:** **`WP-NP-07` (Social & Relational Directory Working)**, `WP-NP-05`, and `WP-NP-06`
- **Repository:** `C:\github\webizenai\webizen-os-shell`
- **Owned Paths:**
  - `crates/webizen-ua-os/src/poet_synth.rs`
  - `src/components/volumes/poet_synth.rs`, `src/components/volumes/browser.rs`, `src/components/viewports.rs`
- **Deliverables:**
  1. Upgrade `poet_synth.rs` from the legacy `150` constant to the full `400`-morphism `hypermedia-production` catalog (plus `:8787+` standalone Synth service discovery without swallowing standalone Synth), **enforcing the Turn 1D Directory-First Gate** so creating/sealing user `.vibe` / `.10d` / `.hmc` assets requires an active Sanctuary Principal + Directory relationship/scope and automatically binds `"My Agents"` provenance, `.qar` construct cost lineage, and `:4242` resource meters.
  2. Mount the decoupled native `world-host` (`WP-NP-06`) inside `BrowserVolume` (`NativeQualiaWeb` mode) so navigating to `webizen.au` renders directly on the **Anvil-selected fastest native backend** (**`Vulkan`**, **`CUDA`** compute/inference lane, **`Metal`**, or **`DX12`** via `EtalonSurfaceWidget`) with zero WASM or WebGL involvement.
- **Verification Gate:** Live UAT run verifying (a) user asset creation prompts for Directory setup if uninitialised, (b) once Directory relation/scope is active, seals a Directory-attributed `.hmc` asset with verified `HOLO` (`0x0306`) + `PROV` + `CBLD` sections, and (c) opens `webizen.au` scene bundles natively on the Anvil-selected GPU backend.

---

### `WP-NP-09` — Old-Web Browser Worker MPL Ring-Fence (`E0`) & Interactive Qualification
- **Repositories:** `C:\github\Aether` and `C:\github\chora`
- **Owned Paths:**
  - `Aether/packages/chora-worker`, `Aether/packages/chora-client`, `Aether/packages/chora-bridge-protocol`
- **Deliverables:**
  1. Close the `E0` three-ring license-boundary leak (`chora-worker` built strictly from the Ring C `MPL-2.0` engine side while `aether-chora-client` / `aether-chora-bridge-protocol` remain Ring B `CC BY-NC-ND 4.0` on the Aether side of the pipe).
  2. Qualify interactive old-web page rendering, pointer/key/IME forwarding, navigation `RouteStamp` invalidation, and OS process containment inside `webizen-os-shell`'s `TraditionalWeb` browser mode.
- **Verification Gate:** Executed multi-process browser tests passing interactive navigation, input, focus/IME, and fail-closed host-capability denial for untrusted web origins.

---

### `WP-NP-10` — Flagship "Thoughtware Galaxy" Ontology Studio, Virtual Entities/Properties & Unrecorded-Term UTF Lexicon
- **Repositories:** `C:\github\poet` (`crates/poet-aether-ui`), `C:\github\qualiaDB` (`crates/qualia-mcp`, `crates/qualia-core-db`), `C:\github\synth`, and `C:\github\webizenai\webizen-os-shell`
- **Owned Paths:**
  - `poet/crates/poet-aether-ui/src/bodies/ontology.rs`, `src/wordnet_q42_ontology.rs`, `src/instrument_bay/`, `src/lexicon_bay/`, `src/investigation_link_analysis.rs` *(and `< 500`-line Thoughtware Galaxy / Unrecorded-Term submodules)*
  - `webizen-os-shell/src/components/volumes/` *(dedicated Thoughtware Galaxy / Ontology Studio launch route alongside Poet)*
- **Deliverables:**
  1. **Synth-Crafted "Thoughtware Galaxy" & Virtual Entities / Properties:** Build an optimistic, luminous 3D/10D **Thoughtware Galaxy** canvas (`etalon-nquin` GPU warp-scan + `.10d` v2 `HOLO` concept stars + `Q42EMF64` directional property filaments + `[q, v, w, x, y, z, t, α, μ, σ]` manifold projection + bijective physical `.10d`/`.m64` twin picking), modeling both stored facts and dynamic **`VirtualEntity`** (intensional query cohorts, counterfactuals, observer lenses) and **`VirtualProperty`** (live N3 entailments, Vibe reactive `cell` lenses, Hohfeldian correlatives, QUDT conversions) constructs without `.q42` bloat.
  2. **End-to-End UTF Internationalisation & Semantic Definition of Unrecorded Words/Terms (`Q42LEX` v4):** Full lossless UTF-8/UTF-16, UAX #9 BiDi (`LTR`/`RTL`), and HarfBuzz script shaping across all scripts, plus an interactive **Unrecorded-Term Studio** (`SemanticModality::{Text, PhoneticSchema, AudioHash, CeremonialVisual}` + `OntologicalGrapheme`) allowing users and communities to define neologisms, lived-experience terms, and First Nations / oral-tradition words intensionally via semantic relations, SHACL/N3 conditions, `TK`/`BC` custodianship guards, and immediate Gazetteer/CML activation—without forcing lossy English dictionary equivalence.
  3. **Interactive 40-Modality & Solver Inspector:** Progressive Everyday-to-Expert modes exposing `ShEx -> N3Logic -> SHACL` (`synth_bioportal` `owl:Thing` pruning), Deontic + Hohfeldian jural correlatives, Paraconsistent (`0x30`) contradiction comparison, Dung argumentation, Pearl `do(...)` causal interventions, LTL/Allen temporal traces, Cellular Sheaf cohomology (`GTOPSHEF`), QUDT dimensional checks, and `spatiotemporal_linguistics` meaning-drift timelines.
  4. **Review, Attestation, Packaging & Native-First `:4242` Projection:** Semantic diff/merge (`ontology_align`), `Proposed -> Reviewed -> Attested` collaborative review preserving contested views, 1-click `si:InstrumentPackage` manufacture with Synth `.10d` badges, and `QECP` `%PDF-1.7` enquiry export—running natively on the **Anvil-selected fastest hardware backend (`Vulkan`, `CUDA`, `Metal`, or `DX12`)** when local runtime/`:4242` is present, and falling back to WASM/WebGPU-or-WebGL2 only when no local runtime is running.
- **Verification Gate:** End-to-end tests + live window UAT minting an unrecorded multilingual/multi-modal term into `Q42LEX` v4 (verified via Gazetteer + CML recognition), evaluating a `VirtualEntity` + `VirtualProperty` civics enquiry in the Thoughtware Galaxy (with paraconsistent `0x30` arc + linked `.10d` twin pick), sealing a `.q42` vault + `si:InstrumentPackage`, and exporting a verified `QECP` PDF report.

---

### `WP-NP-11` — Etalon Pin Alignment & Downloadable Dual-SKU Desktop + Mobile Packaging Qualification
- **Repositories:** `C:\github\Aether`, `C:\github\qualiaDB`, `C:\github\hypermedia-production`, `C:\github\synth`, `C:\github\qap-compiler`, `C:\github\webizenai\webizen-os-shell`
- **Deliverables:**
  1. Align exact `etalon` and `qualiaDB` Git revisions across all shipping Cargo manifests (`Aether`, `hypermedia-production`, `synth`, `qap-compiler`, `poet`, `wellfair`, `cooperative-projects`, `webizen-os-shell`), honouring the Three-Ring Licence Fence (Ring A upstream Device OS, Ring B `CC BY-NC-ND 4.0` User-Agent overlay, Ring C `MPL-2.0` `www-engine-worker`).
  2. Produce and smoke-test downloadable native artefacts across Desktop & Mobile:
     - **Desktop SKU A — Client-OS Guest Shell (`package-client-installers`):** Downloadable Windows (`Webizen-OS-Shell-Setup-0.0.41-x86_64.exe` per-user NSIS installer + `Webizen-OS-Shell-0.0.41-windows-x86_64-portable.zip`), Linux Desktop Guest (`Webizen-OS-Shell-0.0.41-linux-x86_64-guest-installer.sh` + `Webizen-OS-Shell-0.0.41-linux-x86_64-guest.tar.gz`), and macOS (`Webizen-OS-Shell-0.0.41-macos-guest.app.tar.gz`) client-OS installers bundling `webizen-os-shell` + `webizen-hostd` + `qualia-cli` (`:4242` sidecar) + `synth` & `synth-mcp` (`432` morphisms, `SYNTH_INPUT_ROOT` scoped to user storage + `CREATE_NO_WINDOW`) + optional sibling `chora-worker` (zero systemd/hostd baked into Windows Guest exe, zero `libwebkit2gtk`/Wry dependency on primary path) plus optional Windows 11 WSL2 Second-OS Sanctuary appliance (`ext4.vhdx` mount-guarded).
     - **Desktop/Server SKU B — Appliance / User-Agent Overlay (`/opt/webizen` on Unmodified Debian 13 `Trixie`):** `qualiadb.deb`, `webizen-hostd.deb`, and `webizen-os-shell.deb` (`libc6 >= 2.36`, piggyback overlay rather than a Debian fork).
     - **Downloadable Mobile Product:** Native `aether-native` Android/iOS & Debian Mobile `arm64` packages + Android 16 AVF `pKVM` Pocket Co-Signer (`PhonePocketCosignerAndElevator`) + `qualia-mobile-harness` companion pairing & WASM PWA fallback.
- **Verification Gate:** Fresh-install launch receipts on target platforms confirming `:4242` `QDNF` + 5-meter usage accounting + Permissive Commons `WebizenSentinel` active on boot, Anvil-selected native GPU rendering (`Vulkan` / `CUDA` / `Metal` / `DX12` with tested `gpu-cpu-fallback`), Directory-first gate before user asset creation, `.qap`/`.qpkg` package verification (`poet`, `wellfair`, `cooperative-projects`, `Thoughtware Galaxy`), and preserved license/provenance notices.

---

## 5. Aligned Cross-Repository Pin Matrix & Qualification Summary (`2026-12-05`)

All 15 repositories across the root hardware/scripting layer, core GPU/database/UI engines, production studios, pure biosphere content, native applications, and public `webizen.au` exhibition are aligned on unified Git revisions under `mediaprophet/*` and verified 100% green across GitHub Actions:

| Tier | Repository | Branch | Pushed Commit SHA (`2026-12-05`) | Key Scope & Verified CI Runs |
| :--- | :--- | :--- | :--- | :--- |
| **Root** | `anvil` | `main` | `10a0d68b6da66c6caa2eb1c4bc107f11034bf67c` | `NodeProfile64` (`.np64`), fastest native accelerator routing (`Vulkan`, `CUDA`, `Metal`, `DX12`, `NPU`), PQC transport alignment. |
| **Root** | `vibe-script` | `main` (`v0.0.41.3`) | `fad907cc93fc7f21553c9ab3f2a6a78f19ce42aa` | `vibescript-abi` host contracts, `16,384`-item / `8 MiB` SDK manifest bounds for `432` morphisms & `etalon 0.0.3` alignment (CI Runs `47471859161`, `47432704926` & `47432705017` green). |
| **Rights** | `license` | `main` | `7584084e5a9d0a3011554746b5ffd8c46d694f95` | Human-centric rights ontology, CNSA 2.0 `QECP` / `ML-DSA-87` / `ML-KEM-768` schema & generator (`21/21` unittest + GitHub Pages CI passed). |
| **Packaging** | `qap-compiler` | `main` (`v0.0.41`) | `06ac62ef6a0158b50cd5f9961ea77e684953dba0` | `.qap` / `.qar` `QECP` (`Ed25519 + ML-DSA-87`) hybrid post-quantum signing, `--help`/`--version` CLI exit `0`, GitHub Release `v0.0.41` (`10` assets, CI Run `47471835214` green). |
| **UI / Ring B** | `Aether` | `main` (`v0.0.41`) | `341b3fcb276353b3d80d03974444b0e1195a6f96` | Native `Q42EMF64` HUD substrate, `E0` `chora-worker` MPL-2.0 sibling-worker ring-fence, `etalon 0.0.3` (`c8e5e6ad`) & `hypermedia` (`56cf6497`) alignment, Nix `1.99.1` git vendoring, `min-deps` & Playwright (`32/32` jobs in CI Run `47463065419` green). |
| **GPU Root** | `etalon` | `0.0.41.3` (`v0.0.41.5`) | `c8e5e6ad6c983bb93fe8523df65eaca710f9b4ea` | `0.0.3` upgrade: WESL linker, Prism `Layouter`, WebGL2 parity, cross-ISA SIMD codecs, `QuadBvh64` XPBD, sparse $8^3$ TSDF, 2-level `RAY_QUERY` EMF baker & 5-band renderer (`36/36` jobs in CI Run `47429189307` green). |
| **Foundation** | `qualiaDB` | `0.0.41.3` (`v0.0.41.10`) | `ad8945d8c9505e72ce69e95f2c39b8b3ab37d806` *(Cargo rev pin `00cdd3bdfce8e7eb2c80c9b44a509a0a9958d507`)* | `WP-NP-01..04` ontologies/directory/`:4242` `QDNF` & 5 meters, 5-band `etalon 0.0.3` `IMPO` v2 + `VIS_ONLY` gate, zero-heap `zero_heap_sentinel.rs`, GitHub Release `v0.0.41.10` (`22` CLI/Debian/WASM assets, CI Runs `47477321006`, `47477321124`, `47477320995`, `47477320993` green). |
| **Studio** | `hypermedia-production` | `0.0.41.3` (`v0.0.41.7`) | `56cf649759e10efd5b4926e737b1946512b3979b` | `432` morphisms / `1,296` `NQuin48`s (`Provider 0.3.0`), 24-module `biosphere-authoring-forge`, corridor SLGA cutaway & cut-and-fill, Directory-gated `"My Agents"` provenance & `.qar` cost lineage. |
| **Content** | `ecopunk` | `main` (`v0.0.41`) | `1e74fbaa366272106c8bef76667b4a9fdc80f436` | Pure declarative biosphere content & specification repository (`305` flora, `164` fauna, `8` study sites; `crates/` & `Cargo.toml` retired; CI Run `47420839983` green). |
| **Dev Tool** | `synth` | `0.0.41.3` (`v0.0.41.22`) | `0f8f406ecef79d0395e13c0272ba2208c5d8dfd8` | `v0.0.41.22` (`MAX_PAGE = 512`, `8 MiB` MCP, `QualityProfile::Exhibit`, `substrate_compiler.rs`, `synth.colab-wave/v2`, GitHub Release `v0.0.41.22` with `24` signed installer & portable assets, CI Run `47471925712` green). |
| **QApp** | `poet` | `0.0.41-poet-overhaul` | `254891cdc7501e52d846ec8172519668c610ed45` | `WP-NP-10` 10D **Thoughtware Galaxy** Studio, `VirtualEntity`/`VirtualProperty`, `Q42LEX` v4 UTF unrecorded-term lexicon, `QECP` PDF export (CI passed). |
| **QApp** | `wellfair` | `0.0.41-wellfair-native-overhaul` (`v0.0.41`) | `34c30f17fc4e5a4023233e5ea706b98b7246c6c3` | Fiduciary Sanctuary health/welfare vault, `S01`–`S11` offline working-set planner, RK4 `PK/PD` `IOVR` coupling, `120`-packet `atlas-master-ledger.json`, GitHub Release `v0.0.41` (`wellfair.qap`, CI Run `47471851507` green). |
| **QApp** | `cooperative-projects` | `0.0.41-cooperative-projects-overhaul` (`v0.0.41`) | `c3a6c32c4904a750355e43dd7eb89c7b51b72c78` | Multi-principal delegation, civics topic scopes, `FoundationalBootstrappingTranche`, `CE-WP-6` federated BYO-Colab WBS & Sanctuary Staging Quarantine, GitHub Release `v0.0.41` (`cooperative-projects.qap`, CI Run `47471843265` green). |
| **OS Shell** | `webizen-os-shell` | `main` (`v0.0.41`) | `0f64ab1ca4b34b090fbd9d6e880095d8a552c804` | Migrated `origin` & CI onto `mediaprophet/webizen-os-shell`; GitHub Release `v0.0.41` (`31` assets across `SKU A` Windows NSIS `.exe` + `.zip`, macOS `.dmg` + `.app.tar.gz`, Linux `.run`/`.sh`/`.tar.gz` bundling `synth` `v0.0.41.22` & `qualia-cli` `v0.0.41.10`, and `SKU B` `9/9` Debian `.deb`s + `.wsl`/`.tar.zst` rootfs; CI Runs `47481352196` & `47481352150` green). |
| **Public Web** | `webizen-website` | `main` | `f5ad941904bfa0ab7fab23c32dbcce640ba3f80a` | Zero authored JS (100% Rust/WASM + VibeScript `.vibe` + N3/SHACL `.q42` + streamed `.hmc`/`.10d`), unified multi-scale world (Field Studio, Cotter Community Grounds 5-epoch `.hmc` streaming, Solar System Star Taxi), cohesive editorial UI, `:4242` native Anvil elevation, and `13,578,560`-byte (`12.95 MiB`, 47.3% smaller) WASM fallback deployed to `https://webizen.au` (`120/120` EWM tests + `46/46` Rust unit tests passed). |

