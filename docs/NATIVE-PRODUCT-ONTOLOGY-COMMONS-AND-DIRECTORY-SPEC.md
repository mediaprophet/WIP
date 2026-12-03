# Webizen Native Product, Top-Level Ontology, User-Organised Directory, Ontological Currencies & Bootstrapping Commons Specification

**Document ID:** `SPEC-WEBIZEN-NATIVE-ONTOLOGY-COMMONS-2026-12-03`  
**Status:** Authoritative Cross-Repository Requirements Specification (Build-Ready Baseline)  
**Date:** 2026-12-03 (`Australia/Sydney`, `en-AU`)  
**Copyright (c) 2026 Timothy Charles Holborn**  
**https://www.linkedin.com/in/ubiquitous/ | timothy.holborn@gmail.com**  
**License:** Attribution-NonCommercial-NoDerivatives 4.0 International (`CC BY-NC-ND 4.0`) — see [`LICENSE`](../../qualiaDB/LICENSE) and [`license/`](../../license/README.md) for the interim protection rationale and Cooperative Permissive Commons transition architecture.

---

## 1. Purpose & Product Architecture Overview

This specification consolidates the architectural, ontological, networking, economic, and user-experience requirements needed to bring the downloadable **Webizen Desktop & Mobile Native Product** into working operation alongside **`webizen.au`** and the **Cooperative Projects** bootstrapping ecosystem:

1. **Downloadable Native Desktop & Mobile Environment (`webizen-os-shell` + `.qap` Suite, Dual-SKU + Mobile):**
   - Delivers the native GPU environment built on **Aether Native** (`packages/native` over Blitz + AnyRender + **Anvil-routed Etalon `Vulkan` / `CUDA` / `Metal` / `DX12`** with `gpu-cpu-fallback`), incorporating **Webizen AI Synth** (`400` production morphisms in-process plus `:8787+` standalone service discovery), **Poet**, **Thoughtware Galaxy** (Ontology Studio), **WellFair**, **Cooperative Projects**, and the **Three-Mode Browser** (`TraditionalWeb` isolated Ring C `MPL-2.0` `webizen-WWW-engine` sibling worker, `NativeQualiaWeb`, and `HybridAugmented`).
   - Honours the **Two-SKU / Three-Ring Architecture** ([`00-dual-sku-design.md`](../../webizenai/webizen-os-shell/docs/planning/00-dual-sku-design.md)): **SKU A — Guest Shell** downloadable installer for Windows, macOS, and Linux (+ optional WSL2/Lima Second-OS Sanctuary appliance) and **SKU B — Appliance / User-Agent Overlay** (`/opt/webizen` `qualiadb.deb`, `webizen-hostd.deb`, `webizen-os-shell.deb` piggybacking on unmodified Debian 13 `Trixie`, never a Debian fork), alongside the **Downloadable Mobile Product** (`aether-native` Android/iOS, Debian Mobile `arm64`, Android 16 AVF `pKVM` Pocket Co-Signer, and `qualia-mobile-harness` companion pairing).
   - **Hard Sequencing Prerequisite:** Establishing the user's **Social & Relational Directory** (Sanctuary Principal + pairwise connections / relations across people, groups, organisations, devices, places, and agreements) **precedes and gates** non-scratch end-user asset creation in hosted Synth/Poet. Full Turn 1–15 traceability is maintained in [`NATIVE-PRODUCT-BUILD-KICKOFF-PLAN.md` §1](./NATIVE-PRODUCT-BUILD-KICKOFF-PLAN.md#1-complete-chat-history-requirements-traceability-matrix-turns-115).
2. **Port `:4242` Native-First Execution & Browser WASM Fallback (Anvil-Routed `Vulkan` / `CUDA` / `Metal` / `DX12` vs. No-Runtime WASM):**
   - Whenever a local native runtime (`webizen-os-shell` or `127.0.0.1:4242` daemon) is present, the experience **never runs in WASM**: **Anvil** (`anvil-core` `NodeProfile64` `.np64`, `anvil-gpu`, `anvil-npu`) and **Etalon** (`etalon-agent/src/anvil_bind.rs`, `etalon-wgsl-forge` roofline autotuner & `bandit.rs` kernel selector) automatically select the fastest native hardware backend on that device—**`Vulkan`**, **`CUDA`** (`cuda_lane` PTX / CUDA Graphs for compute/inference/simulation on NVIDIA), **`Metal`** (Apple Silicon macOS/iOS unified memory), **`DX12`**, or **`NPU`**.
   - **WASM + WebGPU / WebGL2 fallback** (`etalon-wasm` + `QualiaPortal`) is used **only** when no local native runtime is installed or reachable on `:4242`, ensuring first-time visitors on `webizen.au` still get an immediate working experience.
3. **Always-On Qualia Network Protocols (`QDNF`), Day-1 Usage Metering & Permissive Commons Rules:**
   - Setting up the native environment starts the real **Qualia Decentralized Network Fabric (`QDNF`)**, the **five orthogonal resource meters** (`EnergyJoules`, `TimeSeconds`, `TypedCompute`, `ByteTime`, `NetBytes`), and the **Permissive Commons semantic rule engine** (`CBOR-LD` → `SHACL` → `N3Logic` → `QPolicy` / 42 MiB `SlgArena` `WebizenSentinel`).
4. **Top-Level Ontology (`Entity` · `Agent` · `GuardianshipRelation`) & User-Organised Relational Directory:**
   - Grounds the entire graph in a unified RDFS + SHACL top-level triad where **living humans carry inherent human dignity** (`self:HumanBeing` / `values:NaturalPerson`, never `owl:Thing`), **`agent:software` instances carry multi-principal and institutional `Entity` context stacks** (School, Business, Clinic, Cooperative, Jurisdiction), and **the Relational Directory is organised by the user** through optional starter suggestions, accepted **Semantic Instruments**, and their own **Personal Ontology**—never locked into fixed vendor/AD/LDAP folder schemas.
5. **Ontological Currencies, AI-Assisted Provenance ("My Agents"), Civics Topic Inquiries & Foundational Bootstrapping:**
   - Defines the **6 non-conflated classes of Ontological Currencies / Semantic Tokens**, binds AI-assisted asset creation (`Antigravity`, `Grok`, `Codex`, `Colab`) as **contracted instruments acting for the human Principal** (with compute/tokens/subscriptions/energy and iterative `.qar` R&D history recorded in the cost base), supports **Projects, Group Works, and Civics Topic / Law / Public-Service-Pattern Inquiries** (such as addressing homelessness), and establishes the **`FoundationalBootstrappingTranche`** so decades of underlying foundational work by Timothy Charles Holborn and contributors are paid down by **legal personalities** (`values:LegalPerson`) on the path to converting bootstrapping works into enduring community commons.

### 1.1 Non-Negotiable Ecosystem Invariants
- **Human-Rights Agreement Vocabulary:** Always use **human rights**, **human dignity**, **human agency**, **natural person**, **moral and material interests of the author** (UDHR Art. 27(2) / ICESCR Art. 15(1)(c)), **selfhood / Sanctuary**, **Guardianship / Stewardship**, and **Permissive Commons** (never anti-human-rights state-appropriation / citizen-ideology terminology). Uses **civics** for people-led work and **civic** for government/parliamentary activity.
- **SHACL-First Non-`owl:Thing` Rule:** Living beings (`self:HumanBeing`, `self:Living`) and human relations use `rdfs:Class` + W3C SHACL/ShEx + N3Logic and **never** subclass `owl:Thing`. Reconcile legacy `owl:Class` declarations in [`license-rights.n3`](../../qualiaDB/core-ontologies/license-rights.n3) to `rdfs:Class` + `sh:NodeShape`.
- **42 MiB Prolog Sentinel, 48-Byte `NQuin48` & No-ASCII Policy:** Reasoning passes stay within the zero-heap 42 MiB `SlgArena`; cold construction uses explicit caller-owned byte budgets (`AllocationClass::ColdBounded`); text uses strict UTF-8/UTF-16 and binary semantic payloads use deterministic W3C CBOR-LD (`0xD9 0x05 0x01`).

---

## 2. Top-Level Ontology: `Entity` · `Agent` · `GuardianshipRelation`

To resolve the current split between the `Agent`-only social ontologies ([`values.n3`](../../qualiaDB/core-ontologies/values.n3), [`agency.n3`](../../qualiaDB/core-ontologies/agency.n3), [`directory.n3`](../../qualiaDB/core-ontologies/directory.n3)) and the `Entity`-only spatial/twin modules ([`entity_ontologies.rs`](../../qualiaDB/crates/qualia-core-db/src/entity_view/entity_ontologies.rs)), the root ontology (`core-ontologies/top-level-entity-agent-guardianship.n3`) establishes three co-primary concepts:

```mermaid
flowchart TD
    subgraph Triad["Top-Level RDFS + SHACL Triad (Non-owl:Thing Moral & Natural Root)"]
        ENT["Entity\n1. Identifiable beings, places, collectives, artefacts & works\n2. Institutional / contextual frames (School, Business, Clinic, Coop, Jurisdiction)"]
        AGT["Agent (FOAF / PROV-O operational lineage, dignity-guarded)\nNaturalPerson · LegalPerson (PublicAuthority / Corporate / Coop) · ArtificialAgent (agent:software)"]
        GRD["GuardianshipRelation\nTime-, scope-, trigger- & duty-bounded care, representation,\ncustodianship, stewardship, or instrumental accountability"]
    end

    AGT -->|"single Guardian or M-of-N Quorum"| GRD
    GRD -->|"cares for / represents / stewards / answers for"| ENT
    ENT -->|"attaches contextual Semantic Instruments & norms to"| AGT
```

### 2.1 `Entity` — Both Identifiable Subjects and Compositional Context Frames
`Entity` serves two essential roles that `values:Agent` alone cannot express:
1. **Identifiable World & Directory Subjects:** Living humans (`self:HumanBeing`), non-human biosphere organisms and ecosystems (`self:Living` / `intenteco`), places/watersheds/land (`AbioticEnvironment`), collectives and institutions (`School`, `Clinic`, `Business`, `Cooperative`, `Jurisdiction`), manufactured devices/vehicles/infrastructure (`ManufacturedProperty` / `qualia-poiesis`), and creative/scientific/legal works (`LiberalArtsWork`, `.hmc`, `.10d`, `.q42`, `SemanticInstrument`, statutory instruments).
2. **Compositional Context Layer for `Agent` Execution (`EntityContextStack`):**
   - When an `agent:software` (`values:ArtificialAgent`) or a human acting in a role performs an operation, its effective rules are **not** reducible to a single owner DID.
   - Every active session or `AgencyDelegation` binds:
     - **`principals: Vec<PrincipalBinding>` (`1..N` Principals):** Supporting plural and co-situated principals (e.g., student + parent/guardian + instructing teacher; co-stewards of a cooperative; author + human collaborator).
     - **`entity_contexts: Vec<EntityContextBinding>` (`0..N` Institutional & Jurisdictional Entities):** Such as a **School** (attaching UN CRC child-safety SHACL shapes, educational scope, zero commercial profiling, humanitarian Permissive Commons exemption), a **Business** (attaching `ActingClass::Corporate` Permissive Commons recovery duties, ABN/GST rules, workplace policies), a **Clinic / Welfare Service** (attaching AHPRA/AASW fiduciary duties and `DutyOfInquiry`), and **plural Jurisdictions** (`jur:Australia` + `jur:AU-VIC`, domicile, physical presence, Indigenous Country, and operator incorporation per [`jurisdiction.n3`](../../qualiaDB/core-ontologies/jurisdiction.n3)).
   - **Precedence & Paraconsistent Safety:** Evaluated via [`modal-junctures.n3`](../../qualiaDB/core-ontologies/modal-junctures.n3) (`mj:bindingWeight` + `OP_DEFEASIBLE_OVERRIDE`) and [`agency.n3`](../../qualiaDB/core-ontologies/agency.n3) (`values:RemedyStrippingFlag`). Non-derogable human-rights baselines always take precedence over commercial `Entity` ToS; genuine norm conflicts between two attached `Entities` raise paraconsistent `OP_CONTRADICTION` (`0x30`) and route to human review (`values:requiresHumanReview true`) rather than silently dropping a duty.

### 2.2 `Agent` — Retaining FOAF / PROV-O Operational Utility Without Personhood Collapse
- Retains the operational insight from `foaf:Agent` and W3C `prov:Agent` (mapped loss-aware at the Solid/RDF boundary via `skos:closeMatch`, never `owl:sameAs` collapse) across three disjoint SHACL-guarded classes:
  1. **`values:NaturalPerson` (`self:HumanBeing`):** Grounded in `self:MoralFrame` / `self:Dignity`—the **only** bearer of inherent human dignity and foundational human rights, even when acting capacity is developing or impaired.
  2. **`values:LegalPerson` (`PublicAuthority` | `CorporatePerson` | `CooperativeEntity`):** Functional juridical/collective capacity, directed by accountable natural persons (`values:controllingMind`), never holding inherent human dignity.
  3. **`values:ArtificialAgent` (`agent:software` / `prov:SoftwareAgent` & automated hardware controllers):** Strictly bounded **instruments** (`agent-accountability.n3` — trust earned only by verified conduct/receipts `values:Verification`, never self-asserted). Rights never flow up to `agent:software`; duties, resource metering, and liability always transpose through its Guardianship/Principal chain.

### 2.3 `GuardianshipRelation` — Four Disjoint SHACL-Guarded Regimes
Elevating `GuardianshipRelation` to the top level unifies authority and care evaluation while SHACL shapes strictly prohibit conflating human care with property ownership:

| Regime Class | Guardian(s) → Subject | Mandatory SHACL & Deontic Rules |
| :--- | :--- | :--- |
| **`grd:HumanSupportedAgencyGuardianship`**<br>(UN CRC, UN CRPD, WellFair) | `NaturalPerson` / `M-of-N` Guardians / Nominated or Multi-Sig Verified Advocate → `NaturalPerson` | **Supported agency, never ownership or warden control.** Subject remains the rights-bearing Principal; monotonic developmental `ControlStage` (`GuardianSole -> CoSigned -> PrincipalSole`); `M-of-N` proxy escrow with protective co-guardian veto ([`guardianship.rs`](../../qualiaDB/crates/wellfare-core/src/guardianship.rs)); `spc:ThirdPartyAnchoredObligation` on separation. |
| **`grd:EcologicalAndCulturalCustodianship`**<br>(`intenteco`, Ecopunk, `TK`/`BC`) | `NaturalPerson` / Traditional Custodians / Community Quorum → Living Species, River/Watershed, Place, or Cultural Commons | **Custodial duty & standing, never commodification.** Grants authorized human/community stewards standing to enforce `TK`/`BC` rules, ecological protections (`OP_OBLIGATE`/`OP_FORBID`), and `BreachRecord` logging on behalf of non-signing living/spatial entities. |
| **`grd:CollectiveFiduciaryStewardship`**<br>(Cooperatives, Permissive Commons) | `M-of-N` `NaturalPerson` Stewards / `controllingMind` → `LegalPerson`, Cooperative Project, Topic Inquiry, or Commons Pool | **Downward human accountability.** Routes audit trails to identifiable natural persons; governs Stage 1–9 contribution lifecycles and Stage 9 `TransitionDecision` readiness. |
| **`grd:InstrumentalApparatusGuardianship`**<br>(`agent:software`, Paired IoT) | `NaturalPerson` (or `LegalPerson` with named `controllingMind`) → `ArtificialAgent`, Paired Device, or Artefact | **Zero accountability vacuum (`AccountabilityVacuumFlag`).** Every `agent:software` or IoT device requires an active guardian/principal binding (`values:actsFor` / `values:guardian`); leases revoke fail-closed; resource consumption bills/meters to the directing principal/context. |

---

## 3. User-Organised Social & Relational Directory (Personal Ontology + Semantic Instruments)

Windows Active Directory and LDAP are illustrative only in the sense that this is a rich **relational directory** rather than a flat phonebook—they are **not** structural exemplars. Vendor-locked `builtin: true` folder schemas in [`qualia-client-core/src/directory.rs`](../../qualiaDB/crates/qualia-client-core/src/directory.rs) and [`directory_and_agreements.rs`](../../cooperative-projects/crates/coop-wallet-directory-chat/src/directory_and_agreements.rs) must be refactored into the **Three-Layer User-Organised Directory**:

1. **Layer 0 — Non-Derogable Sanctuary & Anti-Conflation Floor (Engine Guard Only):**
   - Stores entries natively in the user's Sanctuary `.q42` volume (`NQuin48` + `Q42LEX`), referencing any **`Entity`** or **`Agent`** via contextual pairwise `did:qi` identifiers (`Who-Plane` ≠ `Handle-Plane`), Two-Category Connection Ceremonies (`StrangerZeroPriorHistory` vs. `ClaimedPriorConnection`), `ValuesCredential` human-dignity checks, and 4-class Differentiated Persistence on Exit (`spc:RelationGatedCapability`, `spc:ThirdPartyAnchoredObligation`, `spc:CoOwnedRecord`, `spc:ArtifactAttachedRule`).
   - Imposes **zero** locked UI folders or fixed relationship enums.
2. **Layer 1 — Optional Starter Suggestions (`dir:curationStatus dir:Proposed`):**
   - Seeds gentle, helpful starter suggestions on initial onboarding as mutable `.q42` RDF data (`dir:Proposed`). Users can attest (`dir:Attested`), rename in any language/script (`Q42LEX`), reorganise, merge, or delete any suggestion completely.
3. **Layer 2 — User-Driven Organisation via Semantic Instruments & Personal Ontology:**
   - **Accepted Semantic Instruments (`si:InstrumentPackage`, `collect != activate`):** Collecting and activating a Semantic Instrument (for a cooperative project, clinical care circle, community emergency group, school bridge, `TK`/`BC` custodianship, or IoT device mesh) mounts its concepts, SHACL shapes, and N3 deontic norms into the user's Directory. Deactivating the instrument suspends its active rules while preserving historical records.
   - **Personal Ontology Authoring (Direct & via Poet Studio):** Users define their own relationship concepts, `self:Facet`s, `skos:broader`/`narrower` hierarchies, places, topics, and personal N3 rules in their own vocabulary, rendered as dynamic graph lenses in `webizen-os-shell` and Mobile.
   - **Gating Asset Creation:** Authoring or publishing a `.10d` / `.hmc` / `.q42` work in embedded Synth/Poet resolves its Principal, co-creators, Guardianship/Custodianship ties, `Entity` context, and target sharing scope directly from the user's Directory.

---

## 4. Native `:4242` Network Protocols (`QDNF`), Usage Metering & Permissive Commons Engine

### 4.1 Native `:4242` Boot Contract & Online WASM/WebGL Fallback
1. **Replace Sleep Stubs in `services/daemon.rs`:** Remove the placeholder `tokio::time::sleep` tasks on `127.0.0.1:4242` ([`services/daemon.rs`](../../qualiaDB/crates/qualia-core-db/src/services/daemon.rs)) and boot:
   - Live **`QDNF` Peer & Session Runtime** (`net/qdnf/*`, `p2p/social_qdnf.rs` over userspace WireGuard `SocialWebNet`, $O(1)$ `NQuin` split-horizon `QPolicy` DNS, Nym mixnet bearer, and `Q-CDN` byte-range seeding);
   - Live **5-Meter Resource Accounting Pipeline** (`net/qdnf/economics/meters.rs`); and
   - Live **Permissive Commons Policy & Lane Gate** (`PermissiveRoutingLane` `0b00..0b11` + 42 MiB `SlgArena` `WebizenSentinel`).
2. **Native-First `webizen.au` (`webizen-website`) Execution with Anvil Backend Routing:**
   - Refactor [`webizen-website/native/world-host`](../../webizen-website/native/world-host/Cargo.toml) into a platform-neutral `QualiaPortal` + `etalon-render` core so:
     - **When a local native runtime is present (`webizen-os-shell` or paired `:4242`):** Execution runs natively (never in WASM) on whichever hardware backend **Anvil** (`NodeProfile64` + `anvil_bind.rs`) and **Etalon** (`etalon-wgsl-forge` roofline/bandit selector) determine is fastest on that machine—**`Vulkan`**, **`CUDA`** (`cuda_lane` compute/inference alongside Vulkan/DX12 surface), **`Metal`** (macOS/iOS), or **`DX12`**;
     - **Only when no local native runtime is running:** `webizen.au` falls back to **Browser WASM + WebGPU / WebGL2** (`http://127.0.0.1:4242/health` unreachable or unpaired).

### 4.2 Day-1 Orthogonal Usage Metering (Pre-Billing Readiness)
Every native environment records bounded, privacy-preserving local/peer resource meters from Day 1 into `.q42j` `ResourceAccount` ledgers ([`meters.rs`](../../qualiaDB/crates/qualia-core-db/src/net/qdnf/economics/meters.rs)):
1. `EnergyJoules` ($\text{J}$)
2. `TimeSeconds` ($\text{s}$ — distinct URIs for elapsed duration, device service time, radio airtime, and voluntary human contribution time)
3. `TypedCompute` (pinned Vibe VM fuel, WGSL/inference kernel profile, cryptographic verifications)
4. `ByteTime` (storage/cache byte-seconds)
5. `NetBytes` (QDNF / `Q-CDN` range delivery and relay bytes)

- **Integrity Rules:** Every reading carries `ObservationQuality::{Measured, Estimated, Unknown}`. `Unknown` is **never** encoded or billed as zero. Recording a `ResourceAccount` establishes verifiable usage and `Q-CDN` / compute contribution evidence for future billing and cost-sharing **without** automatically creating a personal debt.

---

## 5. Ontological Currencies & Semantic Tokens (`core-ontologies/ontological-currencies.n3`)

An **Ontological Currency** (represented on the wire and in storage as a **Semantic Token**) is a cryptographically signed **W3C CBOR-LD (`0xD9 0x05 0x01`) + `COSE_Sign1` (`Ed25519 + ML-DSA`) + 48-byte `NQuin48` instrument** bound by cryptographic digest to its governing `.q42` ontology, SHACL shapes, and N3 deontic rules.

To enforce unit safety (`REQ-AGR-004`, `REQ-CREDIT-008..010`), six disjoint classes are defined—none may be summed or converted into another without an explicit, ratified valuation/conversion agreement:

| Ontological Currency Class | Canonical Payload & Unit | Deontic & Lifecycle Semantics |
| :--- | :--- | :--- |
| **1. `oc:ResourceObservationUnit`** | `MeterKind` + integer `coefficient × 10^scale` + `ObservationQuality` + profile digest | Non-monetary physical/compute observation receipt (`J`, `s`, `TypedCompute`, `ByteTime`, `NetBytes`). |
| **2. `oc:ContributionProvenanceUnit`** | Contributor `did:qi` + `WorkScope` ID + effort/resource/R&D lineage + `.qar` evidence refs | Non-tradable moral-rights & contribution lineage record; permanent attribution; feeds `Valuation` only under agreed terms. |
| **3. `oc:FiniteRecoveryShare`** | Project/Foundational Pool ID + beneficiary `did:qi` + bounded target share ($T$) | Self-extinguishing Permissive Commons claim (`S + W + H <= T`). Non-speculative; `Pool Funded != Contributor Paid`; retires when $S + W = T$ and paid out. |
| **4. `oc:ProviderAllocationCredit`** | Provider `did:qi` + period + `authorized_backing` + `UnusedCreditInstruction` | Pre-funded spending/compute/commons allowance; **zero automatic overdraft**; unspent period residuals `ReturnToProvider`, `CarryForward`, or `DelegateToCommonsPool`. |
| **5. `oc:ScopedEntitlementVoucher`** | Purpose ODRL/SHACL scope + Nym SURB or bilateral mutual-credit clearing limit | Confidential humanitarian/welfare vouchers (never creating personal debt) and Directory-scoped cooperative mutual credit. |
| **6. `oc:FiduciarySettlementUnit`** | Currency/asset IRI + minor-unit integer + `TreasuryAccountPurpose` + rail finality state | Real settled value across `OperationalTreasury` ($O$), `ProjectFundingEscrow` ($S$), `RoyaltyAndCompensationPool`, `TaxAndSuperEscrow` (GST/BAS/Super), `BountyEscrow`, and `PersonalSanctuaryVault`. Native `.q42j` / `QualiaPQ-Ledger` primary; optional XEC ALP/SLP, Lightning, XRPL, USDC, ILP-STREAM, or ISO-20022 rail adapters. |

---

## 6. AI-Assisted Provenance ("My Agents"), Civics Topic Scopes, Dual Licensing & Foundational Bootstrapping

### 6.1 "My Agents" — Principal-Contracted AI & Full Construct Cost Lineage
When a human Principal creates code, ontologies, documents, simulations, or `.10d`/`.hmc` hypermedia assets using AI and compute services (`Antigravity`, `Grok`, `Codex`, `Colab Ultra`, local `.p64` inference):
1. **Principal & Author (`values:NaturalPerson`):** Authorship, planning, prompts, selection, verification, and UDHR Art. 27(2) / ICESCR Art. 15(1)(c) moral and material interests belong to the natural-person Principal(s), never to the AI model or vendor.
2. **Compute & AI Service Supply (`Entity`):** Subscriptions, token invoices, GPU bursts, hardware, and electricity are recorded as **purchased input costs** (`ActivityAndResources`) supplied to the Principal.
3. **Contracted `agent:software` Instrument:** Recorded under `grd:InstrumentalApparatusGuardianship` (`values:actsFor` = Principal `did:qi`)—explicitly *work contracted to and done for the Principal*.
4. **Full R&D & Construct History (Including Unemployed Iterations):** Both shipped artefacts and superseded/exploratory attempts preserved in `.qar` bitemporal cold archives link their human effort, tokens, subscriptions, and energy into the work's `ActivityAndResources` cost base, accurately capturing real R&D investment whether a given intermediate draft is directly deployed or not.

### 6.2 Three Cooperative Work Scopes: Projects, Group Works & Civics Topic / Service-Pattern Inquiries
`qualia-cooperative-core` and `cooperative-projects` generalise the container of collaborative work (`WorkScopeKind`) across three first-class scopes:
1. **`DefinedProject`:** Bounded software, engineering, biosphere (`intenteco`), or made-world (`qualia-poiesis`) deliverables with WBS/CPM milestones and releases.
2. **`GroupWork`:** Ongoing collective, guild, household, cultural, or research stewardship corpora.
3. **`TopicOrServicePatternInquiry` (Civics Subject, Law, or Public-Sector Service Pattern):**
   - Enables community members (**civics**) to organise around a specific law, bill, institutional guideline, or public-sector service pattern—such as **addressing homelessness**, automated welfare/NDIS assessments, contested clinical protocols, or regional housing/planning policies—that fails or makes no sense to the people affected.
   - Connects **Poet** (CML legislative/policy markup, Forensic Link-Analysis, paraconsistent contradiction detection `0x30`, role-tailored `QECP` PDF briefs), **WellFair** (housing-safety & contested-diagnosis records, Six-Vector `DutyOfInquiry`), **`civics.au`** ($k$-anonymous `ZeroIdentityVerifiableTruthfulnessProof` constituent testimony & parliamentary engagement), and **Synth / Ecopunk** (spatial/scenario twin embodiments illustrating real-world vs. claimed policy outcomes).
   - Tracks every contributor's research, lived-experience curation, modelling, and verification in the 9-stage contribution ledger so if governments, consultancies, or **legal personalities** adopt, cite, or commercialise that community-built evidence/model, attribution is permanent and the community's obligation pool is compensated.

### 6.3 Dual Commercial Licensing Regimes (`WellfairFairnessRightsReview`-Gated)
1. **Regime A — Humanitarian ICT, Civics Inquiries & Foundational Works (`pc:SelfExtinguishingCommonsProfile`):**
   - **`$0` creation-recovery** for natural persons acting personally and qualifying humanitarian mandates.
   - **Legal personalities** (`values:LegalPerson` — corporations, commercial platforms, non-exempt institutional deployments) pay down the finite obligation pool $T$ (human labour + historical R&D + AI/compute/subscription expenses + agreed `1x..10x` return multiplier).
   - Once $S + W = T$ **and** verified payouts reach contributors (`Pool Funded != Contributor Paid`), Stage 9 (`TransitionDecision` signed by an authorised human steward) transitions the work into an obligation-discharged **Community Commons work** (with ongoing carriage $O + F$ separate and moral-rights attribution permanent).
2. **Regime B — Discretionary Commercial Works (`pc:OngoingCommercialRoyaltyProfile`):**
   - For commercial entertainment, bespoke enterprise twins, retail signage, or discretionary works verified via `WellfairFairnessRightsReview` not to impair human rights or basic welfare if priced ongoingly, creators/cooperatives may set **ongoing or perpetual commercial royalties/fees**.

### 6.4 `FoundationalBootstrappingTranche` (Multi-Decade Foundational Cost Pay-Down)
To convert the ecosystem's bootstrapping repositories (currently shielded under `CC BY-NC-ND 4.0`) into community works without erasing the decades of prior work and sacrifice that built them:
- `qualia-cooperative-core` introduces **`FoundationalBootstrappingTranche`**, recording the multi-year/multi-decade foundational corpus (`WebCivics`, `Solid-CSS-Databox`, `humanitarian-equity-framework`, `semantic-tokens-xec`, `qualiaDB`, `etalon`, `Aether`, `synth`, `poet`, `wellfair`, `license`), historical labour, equipment/hosting/AI-subscription outlays, foregone income, and attributed beneficiary shares for **Timothy Charles Holborn and contributing collaborators/supporters**.
- Ecosystem modules and commercial distributions link upstream to this single-counted foundational obligation pool so commercial licensing by **legal personalities** systematically pays down the foundational obligation toward full Stage 9 community transition.

---

## 7. Flagship Ontology Modelling, Inspection, Review & Enquiry Application (Beyond Protégé)

Stanford Protégé (and WebProtégé) is built around 2000s Java trees and Classical OWL-2-DL `owl:Thing` subsumption—making it intimidating for everyday people, fragile on real-world disagreement (crashing on contradiction via the Principle of Explosion), blind to physical/spatial/anatomical embodiment, and unable to express deontic, jural, temporal, causal, or paraconsistent reasoning.

Evolving Poet's early 9-tab prototype ([`poet-aether-ui/src/bodies/ontology.rs`](../../poet/crates/poet-aether-ui/src/bodies/ontology.rs), `lexicon_bay`, `instrument_bay`, `investigation_link_analysis.rs`) into a **luminous, optimistic, Synth-crafted Ontology Modelling, Inspection, Review & Enquiry Studio** (launchable both as a dedicated `.qap` / OS-Shell workspace and as Poet's Knowledge Studio manifold, with `:4242` native + WASM/WebGL2 online projection) must expose the **full capability surface of QualiaDB**:

### 7.1 The "Thoughtware Galaxy": Virtual Entities, Virtual Properties & Synth 10D Visualisation
- **Optimistic, Inviting "Thoughtware Galaxy" Over Grey Admin Trees:** Authored with **Synth** (`hypermedia.layout.*`, `hypermedia.glyph.*`, `.10d` v2 `HOLO` 3D concept beacons, `Q42EMF64` phase-space filaments, warm daylight botanical & starlight galaxy themes, live WCAG contrast & zoom, and subtle `qualia-audio` harmonic feedback) so exploring abstract ideas, laws, and ontologies feels like navigating a living **Thoughtware Galaxy** rather than a 2000s Java form editor.
- **First-Class `VirtualEntity` & `VirtualProperty` Constructs (Dual Computational + Spatial Meaning):**
  - **Virtual Entities (`ont:VirtualEntity`):** Intensional, query-defined, observer-relative, or hypothetical concepts (e.g., a community cohort caught in a housing/welfare policy gap, a `Pearl do(...)` counterfactual scenario, or a dynamic Personal-Ontology lens) projected on demand over `.q42` without duplicating base triples—rendered in the Thoughtware Galaxy as luminous `.10d` `HOLO` (`0x0306`) orbital nodes positioned across the 10-axis `[q, v, w, x, y, z, t, α, μ, σ]` manifold (`QISP` semantic affinity + epistemic certainty `α`/`σ` + temporal evolution `t`).
  - **Virtual Properties (`ont:VirtualProperty`):** Relationships and values derived dynamically at evaluation time—N3Logic entailments (`=>`, `~>`, `^>`), VibeScript `pure fn` / reactive `cell` lenses, Wesley Hohfeld jural correlatives (`Right ↔ Duty`), QUDT unit conversions, and `Tensor10D` similarity—rendered as directional `Q42EMF64` filaments (highlighting strict inferences, defeasible links, and glowing paraconsistent `0x30` tension arcs where institutional claims and lived evidence diverge).
- **GPU-Accelerated `NQuin48` Navigation & Bijective Physical-Twin Bridge (`etalon-nquin` + `Holo10dViewport`):**
  - Uses Etalon's warp-scan and GPU radix-sort (`nquin_warp_scan.wgsl`) to pan, filter, and cluster millions of 48-byte `NQuin`s at 60–120 fps, while linking conceptual stars in the Thoughtware Galaxy bijectively (`semantic_model.q42`) to physical `.10d` / `.m64` 3D twins whenever a concept grounds out in anatomy, biosphere taxa (`intenteco`), made-world artefacts (`qualia-poiesis`), or terrain (`jur:*`).
- **Progressive Depth Modes:** Seamless toggle between **Everyday & Community Builder** (plain-language cards for Personal Directory ontologies, cooperative agreements, and civics inquiries) and **Full Formal & Scientific Workbench** (N3Logic, ShEx, SHACL, SPARQL-Star, QISP, and 40+ modalities).

### 7.2 Full Exposure of QualiaDB's Reasoning, Multilingual UTF & Unrecorded-Term Engines
1. **3-Stage Living-Safe Modelling & BioPortal/OWL Refactoring (`ShEx` → `N3Logic` → `SHACL`):**
   - Native RDFS + ShEx (cyclic graphs, BioPortal `owl:Thing` pruning via `synth_bioportal`) + N3Logic (`=>` strict, `~>` defeasible, `^>` defeater, `-o` linear resource consumption) + SHACL closed-world guards (`HumanNotThingShape`, `PersonhoodDisjointnessShape`—automatically flagging `Incorporative` corporate-personhood capture risks in imported legal texts per [`values.n3`](../../qualiaDB/core-ontologies/values.n3)).
2. **Interactive 40+ Modality & 6-Family SHACL Solver Laboratory:**
   - Visualizes and steps through **Deontic & Wesley Hohfeld Jural Correlatives**, **Paraconsistent (`0x30` Belnap 4-valued)** contradiction lenses, **Dung Argumentation** attack/support graphs, **Pearl `do(...)` Causal Counterfactuals**, **Temporal LTL / Allen Intervals**, **Epistemic Certainty**, **Cellular Sheaf Cohomology (`GTOPSHEF`)** global-consistency checks, and **QUDT v3.5.3 dimensional unit + mathematical/scientific solvers**.
3. **End-to-End UTF Multilingual Internationalisation & Semantic Definition of Unrecorded Words/Terms (`Q42LEX` v4 + `SemanticModality`):**
   - **Strict Full-Range UTF-8 / UTF-16 & Script Shaping:** Lossless Unicode codepoint/grapheme preservation in `Q42LEX` v4 ([`q42_lex.rs`](../../qualiaDB/crates/qualia-core-db/src/q42_lex.rs)), UAX #9 bidirectional (`LTR`/`RTL`) layout, and HarfBuzz shaping (`hypermedia.glyph.shape_harfbuzz_bidi`) across Latin, Arabic, Hebrew, CJK, Devanagari, Thai, Cyrillic, and First Nations orthographies, grounded in `117,659` WordNet 3.1 + Open Multilingual WordNet (`OMW` / `ILI`) synsets.
   - **Defining Unrecorded Words, Neologisms, Community Concepts & Oral/Indigenous Terms (`lex:UnrecordedTermDefinition`):** When a word, phrase, lived-experience term, technical neologism (e.g., *"mindware"*, *"thoughtware"*), or First Nations / oral-tradition expression does **not** exist in any dictionary, WordNet synset, or even Unicode:
     - **Multi-Modal Signifier Binding ([`lexicon.rs`](../../qualiaDB/crates/qualia-core-db/src/query/lexicon.rs)):** Binds UTF-8 surface forms + BCP-47 locale/script tags alongside optional `PhoneticSchema` (IPA / non-Western phonetics), `AudioHash` / `.qac` spoken pronunciation recordings, and `CeremonialVisual` / Synth SVG `OntologicalGrapheme` glyphs.
     - **Relational & Intensional Meaning Without Lossy English Flattening:** Defines the term's meaning directly via semantic relationships (`skos:broader`/`narrower`/`related`, explicit non-equivalence notes where English lacks the concept, characteristic `VirtualProperty` / N3 / SHACL conditions, `compositional_semiotics.rs` context `f(Element, Assembly, Jurisdiction, Epoch, Bearer)`, `self:Affect` experiential grounding, and `TK`/`BC` custodianship guards where culturally restricted).
     - **Live Gazetteer & CML Activation:** Newly minted terms compile straight into `Q42LEX` v4 (`LexiconInterner` collision-guarded 60-bit tokens) so QualiaDB's NLP Gazetteer (`nlp/gazetteer.rs`), Poet CML markup, SPARQL-Star, and the **Semantic Drift Engine** (`drift_engine.rs`) immediately recognise and reason over them.
4. **Collaborative Review, Enquiry, Diffing & Semantic Instrument Packaging:**
   - Side-by-side semantic diff/alignment (`ontology_align`), `dir:Proposed` → peer/community review → `Attested` curation (retaining minority/contested assertions with full provenance), 1-click **Semantic Instrument (`si:InstrumentPackage`)** manufacture with Synth-produced `.10d` living badges, and verifiable **`QECP` `%PDF-1.7`** enquiry dossiers.
