# **QualiaDB Machine-Native Lexicon & Semantic Graph Dictionary**

**Subtitle:** Humanitarian-Premised RDFS Axioms, Infosphere Layers, Relational Algebra, SHACL/ShEx Shapes, N3Logic Rules, and LLM Synthesis Dictionary for M¹⁰ × E¹⁰ Systems  
**Author / Steward:** Timothy Charles Holborn (Web Civics)  
**Date:** December 2026  
**Status:** Normative Machine-Readable Specification (v1.9 — Coupled Atmospheric-Thermodynamic Wind Dynamics & Macro-to-Cohort Instructive Direction)  
**Companion Document:** *QualiaDB Spatiotemporal & Epistemic Nomenclature Specification (v1.9)*  
**License Notice:** Copyright (c) 2026 Timothy Charles Holborn. Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0), transitioning to mediaprophet/license finite-recoupment commercial licensing (free for natural persons).

# **1\. Humanitarian Premise & Machine-Alignment Architecture**

In Large Language Models (LLMs) and automated reasoning engines, **primacy in context and ontological inheritance hierarchy governs downstream inference**. When a machine ontology begins with polygon rendering, database keys, or file formats and appends human rights or cultural context at the bottom, software agents treat human beings as secondary metadata attached to machine objects.

This **Machine-Native Lexicon & Semantic Graph Dictionary** reverses that order so software agents (including **Synth**, **Poet** assistants, **Webizen** informatics fiduciaries, and external LLMs) compute from humanitarian premises downward:

* **Layer 0 (Humanitarian, Belonging & Relational Agency Axioms):** Establishes `qdb:InalienableHumanNature`, **Webizen** fiduciary stewardship, the additive `qctx:HumanBelongingContinuum` (honoring love, family nurture, natal belonging, custodial traditions, and ancestral bioregional/epigenetic roots without racial or blood-quantum reduction), directional `qrel:*` predicates replacing `owl:sameAs`, the four-way "identity" polysemy firewall, relational human qualia context (qqualia:\*) across individuals and social groups, and supportive (non-authoritarian) tool suitability boundaries (qtool:\*).  
* **Layer 1 (Life-Affirming Linguistics, Infosphere Meaning & Sober Harm Accountability):** Establishes eudaemonic, non-dystopian, non-weaponized vocabulary, composable `qctx:*` and `qjur:*` meaning layers across space, time, genealogy, legislation/case law, and place-rooted ethnobotanical praxis (`poiesis:HolisticPraxisConcept`), plus `qdb:ForensicHarmRecord` accountability.  
* **Layer 2 (Spatiotemporal & Epistemic Synthesis Derived from Layers 0 & 1):** Derives **Characterized Form** (`STEM-E`, retiring overclaiming "Trueform" and pairing entities with M0–M3 human-attested commons maturity states, while reserving **Engineered Twin** strictly for human-made artifacts), **Characterized Place / Place-Synthesis** (`STEP`), **Weave** (`CTH`), **Spatial Lens** (`SPP`), **Chronicle** (`HMC` with embedded `qhmc:OntologicalIndex` and addressable structural cohorts), **Specialist Semantic Instruments** (`qinst:SemanticInstrument`), and **Continuum Substrate / Civics Media Commons** (`QCF`).

# **2\. Normative Namespace Prefixes (Ordered by Ontological Hierarchy)**

```
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:     <http://www.w3.org/2001/XMLSchema#> .
@prefix sh:      <http://www.w3.org/ns/shacl#> .
@prefix skos:    <http://www.w3.org/2004/02/skos/core#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix log:     <http://www.w3.org/2000/10/swap/log#> .

# Foundational Interoperable Open Standards Footing (RDFS-Profiled, Zero owl:Thing)
@prefix prov:    <http://www.w3.org/ns/prov#> .
@prefix odrl:    <http://www.w3.org/ns/odrl/2/> .
@prefix oa:      <http://www.w3.org/ns/oa#> .
@prefix time:    <http://www.w3.org/2006/time#> .
@prefix geo:     <http://www.opengis.net/ont/geosparql#> .
@prefix crm:     <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix lrm:     <http://iflastandards.info/ns/lrm/lrmer/> .

# Layer 0 & Layer 1: Humanitarian Fiduciary, Relational Algebra & Infosphere Namespaces
@prefix webizen: <https://ns.civics.au/webizen/fiduciary#> .
@prefix qrel:    <https://ns.civics.au/qualiadb/relations#> .
@prefix qctx:    <https://ns.civics.au/qualiadb/infosphere-layers#> .
@prefix qjur:    <https://ns.civics.au/qualiadb/jurisprudence#> .
@prefix qlex:    <https://ns.civics.au/qualiadb/lexicon#> .
@prefix qqualia: <https://ns.civics.au/qualiadb/relational-qualia#> .
@prefix qtool:   <https://ns.civics.au/qualiadb/tool-modality#> .

# Layer 2: Biosphere/Techne Synthesis, Logic & Hardware Execution Namespaces
@prefix qdb:     <https://ns.civics.au/qualiadb/core#> .
@prefix poiesis: <https://ns.civics.au/qualia-poiesis/biosphere-techne#> .
@prefix vibe:    <https://ns.civics.au/vibescript/runtime#> .
@prefix etalon:  <https://ns.civics.au/etalon/compute#> .
@prefix anvil:   <https://ns.civics.au/anvil/hardware#> .
@prefix qfmt:    <https://ns.civics.au/qualiadb/formats#> .
@prefix qinst:   <https://ns.civics.au/qualiadb/semantic-instruments#> .

@prefix qstream: <https://ns.civics.au/qualiadb/adaptive-streaming#> .
@prefix qhmc:    <https://ns.civics.au/qualiadb/hmc-index#> .
@prefix qprod:   <https://ns.civics.au/qualiadb/production#> .
```

# **3\. Layer 0 Axioms: Human Dignity, Universal Belonging, Love & Nurture, and Relational Agency (webizen:\*, qrel:\*, qctx:HumanBelongingContinuum)**

Living beings and natural persons inherit from `rdfs:Resource` governed by RDFS, SHACL, ShEx, and N3Logic—never `owl:Thing`, and never linked across ontological boundaries via `owl:sameAs`.

```
# =============================================================================
# 3.1 Fiduciary Stewardship & Inalienable Human Nature
# =============================================================================

webizen:InformaticsFiduciary a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:label "Webizen Informatics Fiduciary"@en ;
    rdfs:comment "User-aligned software agent and fiduciary boundary protecting a natural person's agency, sensory comfort, family records, and local vaults (e.g., WellFair) under international human rights modalities."@en .

qdb:NaturalPerson a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "A living human being in the biosphere endowed with human dignity and rights recognized under UDHR, ICCPR, ICESCR, and CRC."@en .

qdb:InalienableHumanNature a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Living personhood, conscience, bodily integrity, interiority, and human dignity protected under international human rights instruments (UDHR Arts. 1, 6, 12, 18; ICCPR Arts. 16, 17, 18). Non-capturable and incapable of commercial title."@en .

# =============================================================================
# 3.2 Universal Human Belonging, Poly-Ancestral Lineage, Epigenetics &
#     The Love-and-Nurture Continuum (Anti-Essentialist Firewall)
# =============================================================================

qlex:PolysemyFirewall_IndigenousAndHeritage a rdfs:Resource ;
    qlex:ambiguousSurfaceToken "indigenous"@en , "native"@en , "heritage"@en , "developmental identity"@en ;
    qlex:prohibitEssentialistReduction "blood-quantum-fraction" , "mutually-exclusive-racial-checkbox" , "tribal-caste-exclusion" ;
    qlex:mandatesAdditiveResolutionInto (
        qctx:AncestralBioregionalLineage
        qctx:CustodialKnowledgeStewardship
        qctx:NatalAndLivedBelonging
        qctx:KinshipOfLoveAndNurture
        qctx:DevelopmentalNurtureWeave
    ) ;
    rdfs:comment "Honors universal shared humanity: every human descends from deep ancestral bioregions of Earth (even where modern borders bar return), children born in a place hold genuine natal belonging, and children born of love between parents of any origin inherit undivided genetic, epigenetic, and cultural heritage shaped through nurture."@en .

qctx:HumanBelongingContinuum a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Additive, non-exclusive facets of human belonging replacing racialized or exclusionary single-box classifications."@en .

qctx:AncestralBioregionalLineage a rdfs:Class ;
    rdfs:subClassOf qctx:HumanBelongingContinuum ;
    rdfs:comment "Millennial genetic and epigenetic adaptations rooted in ancestral bioregions of Earth, recognized independent of modern border entitlements or historical displacement."@en .

qctx:CustodialKnowledgeStewardship a rdfs:Class ;
    rdfs:subClassOf qctx:HumanBelongingContinuum ;
    rdfs:comment "Intergenerational stewardship of place-rooted language, ecological praxis, and customary care (honoring UNDRIP alongside UDHR human dignity without racial essentialism)."@en .

qctx:NatalAndLivedBelonging a rdfs:Class ;
    rdfs:subClassOf qctx:HumanBelongingContinuum ;
    rdfs:comment "Authentic home-ground dignity, belonging, ecological care, and civics standing of a person born, raised, or making their enduring life in a Living Place (UDHR Arts. 1, 2, 15)."@en .

qctx:KinshipOfLoveAndNurture a rdfs:Class ;
    rdfs:subClassOf qctx:HumanBelongingContinuum ;
    rdfs:comment "Family bond formed in love and mutual devotion between parents/caregivers irrespective of geographic or ancestral origin (UDHR Art. 16), transmitting undivided poly-ancestral heritage to their children."@en .

qctx:DevelopmentalNurtureWeave a rdfs:Class ;
    rdfs:subClassOf qctx:HumanBelongingContinuum ;
    qrel:conflationHazardWith qdb:IdentifierInstrument ;
    rdfs:comment "Machine-native resolution of psychological 'developmental identity': the dynamic lifelong Weave (CTH) of parental love, household nurture, language, epigenetic expression, and lived learning anchored in qdb:InalienableHumanNature and protected by Webizen."@en .

# =============================================================================
# 3.3 Computational Relation Algebra (qrel:*) & Four-Way "Identity" Firewall
# =============================================================================

qrel:DirectionalBoundaryRelation a rdfs:Class ;
    rdfs:subClassOf rdf:Property ;
    rdfs:comment "Asymmetric, non-transitive relation preserving human agency and ontological boundaries across M¹⁰ × E¹⁰ (replacing owl:sameAs)."@en .

qrel:attestsInalienableNature a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:domain qdb:NaturalPerson ;
    rdfs:range qdb:InalienableHumanNature ;
    rdfs:comment "Non-alienable human-rights boundary prohibiting commercial ownership, assignment, or platform capture."@en .

qrel:enumeratesFacetOf a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:domain qdb:EnumeratedIdentityState ;
    rdfs:range rdfs:Resource ;
    rdfs:comment "Strict proper-subset projection (F ⊂ E_records) binding an Enumerated Identity State (EIS) under Webizen fiduciary stewardship."@en .

qrel:identifiesViaInstrument a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:domain qdb:IdentifierInstrument ;
    rdfs:range rdfs:Resource ;
    rdfs:comment "Scoped, revocable pointer linking a cryptographic identifier, login tag, or did:q42 instrument to a contextual interaction without conferring title over the person."@en .

qrel:sharesCohortAttribute a rdf:Property ;
    rdfs:domain rdfs:Resource ;
    rdfs:range qdb:CohortSamenessAttribute ;
    rdfs:comment "Time-bounded qualitative sameness or group affiliation (e.g., works at Organization X during Δt)."@en .

qrel:contextualSenseInLayer a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:comment "Binds an utterance token or concept to its specific spatiotemporal, genealogical, legal, or praxis Infosphere layer."@en .

qrel:conflationHazardWith a rdf:Property ;
    rdfs:domain rdfs:Class ;
    rdfs:range rdfs:Class ;
    rdfs:comment "Negative semantic firewall warning LLMs and reasoners NEVER to unify two concepts sharing an overloaded surface word."@en .

qlex:PolysemyFirewall_Identity a rdfs:Resource ;
    qlex:ambiguousSurfaceToken "identity"@en ;
    qlex:prohibitPredicate <http://www.w3.org/2002/07/owl#sameAs> ;
    qlex:mandatesResolutionInto (
        qdb:InalienableHumanNature
        qdb:CohortSamenessAttribute
        qdb:EnumeratedIdentityState
        qdb:IdentifierInstrument
    ) .

qdb:CohortSamenessAttribute a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Shared countable trait, role, or workplace affiliation bounded by temporal interval Δt."@en .

qdb:EnumeratedIdentityState a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:agentAcronym "EIS" ;
    rdfs:comment "Sole valid technical state definition of 'identity' in QualiaDB: an enumerated state involving multiple cryptographically supported identifiers and related agent- and entity-centric datasets stewarded by Webizen."@en .

qdb:IdentifierInstrument a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    qrel:conflationHazardWith qdb:InalienableHumanNature , qdb:EnumeratedIdentityState ;
    rdfs:comment "Technical tag, OAuth/login handle, cryptographic key, verifiable credential, or did:q42 anchor."@en .

# =============================================================================
# 3.4 Relational Human Qualia (Individual & Social-Group Works) &
#     Supportive vs. Authoritarian Tool Suitability (qqualia:*, qtool:*)
# =============================================================================

qqualia:RelationalQualiaContext a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Contextual boundary and experiential quality indicator supporting human works—never claiming to digitize raw consciousness and strictly prohibited from behavioral scoring or commercial extraction."@en .

qqualia:IndividualExperientialQualia a rdfs:Class ;
    rdfs:subClassOf qqualia:RelationalQualiaContext ;
    rdfs:comment "Individual creative and epistemic context: contemplative focus, artisanal craft care (techne sensibility), curiosity, cognitive ease, conscientious conviction, or reflective pause."@en .

qqualia:SocialGroupRelationalQualia a rdfs:Class ;
    rdfs:subClassOf qqualia:RelationalQualiaContext ;
    rdfs:comment "Shared interpersonal context in social groups, families, crews, guilds, and civics communities: earned camaraderie, hospitality, commemorative care, dignity in disagreement, and uncoerced collective rhythm."@en .

qtool:SupportiveInstrument a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Computational tool or software agent operating strictly as a supportive instrument under human authorship, moral discretion, and social deliberation—never as an authoritarian governor."@en .

qtool:DeterministicLogicVerifier a rdfs:Class ;
    rdfs:subClassOf qtool:SupportiveInstrument ;
    qtool:suitedRole "Evidentiary provenance verification (.q42 nquins), SHACL/ShEx boundary checks, verify-graph equivalence, and transparent contradiction surfacing (e.g., QualiaDB, WellFair)."@en ;
    qtool:unsuitedAuthoritarianMisuse "Dictating human moral values or enforcing unappealable bureaucratic lockouts without human discretion."@en .

qtool:ArtisanalAuthoringSurface a rdfs:Class ;
    rdfs:subClassOf qtool:SupportiveInstrument ;
    qtool:suitedRole "Human-first imagination, craft, storytelling, and group deliberation across Page, Map, and Spatial Lenses (e.g., Poet, qualia-poiesis)."@en ;
    qtool:unsuitedAuthoritarianMisuse "Dark-pattern nudges, attention extraction, or silent auto-overwriting of human voice."@en .

qtool:ProbabilisticSynthesisAssistant a rdfs:Class ;
    rdfs:subClassOf qtool:SupportiveInstrument ;
    qtool:suitedRole "Gathering primary archives, proposing candidate STEP/STEM-E/CTH drafts, and surfacing multi-source options with explicit uncertainty (e.g., Synth, LLM pipelines)."@en ;
    qtool:unsuitedAuthoritarianMisuse "Acting as an autonomous arbiter of truth, legal/moral judge, or coercive decision-maker over human lives."@en .

# Purpose Limitation Charter & Anti-Shadow-Coaching / Anti-Token-Maxing Axioms
qtool:PurposeLimitationCharter a rdfs:Class ;
    rdfs:subClassOf odrl:Policy ;
    rdfs:comment "Binds a service workflow or software agent strictly to its declared civic or administrative mandate (e.g., housing-application-only or referral-service-only), prohibiting secondary intelligence collection, AI model training, or IP harvesting over correspondence."@en .

qtool:disclosedAgentInvolvement a rdf:Property ;
    rdfs:domain prov:Activity ;
    rdfs:range xsd:boolean ;
    rdfs:comment "Mandatory declaration flag when a background AI/software agent coaches, drafts, or scores correspondence mediated by a human frontline worker (paired with prov:actedOnBehalfOf / prov:wasAssociatedWith)."@en .

qtool:mandatedPurposeScope a rdf:Property ;
    rdfs:domain qtool:SupportiveInstrument ;
    rdfs:range skos:Concept ;
    rdfs:comment "Enumerates the sole authorized operational purpose of an agent (e.g., qtool:Purpose_HousingIntakeOnly, qtool:Purpose_ReferralServiceOnly)."@en .
```

# **4\. Layer 1 Axioms: Life-Affirming Linguistics, Composable Infosphere Meaning Layers & Sober Harm Accountability (qlex:\*, qctx:\*, qjur:\*, poiesis:\*)**

```
# =============================================================================
# 4.1 Life-Affirming Lexicon Metaclass & Anti-Dystopian / Non-Weaponized Rules
# =============================================================================

qlex:AntiDissociativeBoundaryAxiom a rdfs:Resource ;
    qlex:prohibitedDissociativeTerm "living digital world", "living virtual organism", "sentient agent", "human compute resource" ;
    rdfs:comment "Only actual people, flora, fauna, cells, and ecosystems in the physical biosphere are living. QualiaDB produces evidentiary syntheses, characterized models, and expressive communications media (.hmc Chronicles)—never claiming computers/robots are alive and strictly prohibiting treating human beings as programmable robots or consumable platform resources."@en .

qlex:NomenclatureConstruct a rdfs:Class ;
    rdfs:label "QualiaDB Humanitarian-Premised Nomenclature Construct"@en ;
    rdfs:comment "Pairs a warm, life-affirming, cross-culturally translatable popular name articulating a flourishing future with a strict STEM-accurate agent acronym."@en .

qlex:humanCentricName a rdf:Property ; rdfs:domain qlex:NomenclatureConstruct ; rdfs:range rdf:langString .
qlex:agentAcronym a rdf:Property ; rdfs:domain qlex:NomenclatureConstruct ; rdfs:range xsd:string .
qlex:stemExpansion a rdf:Property ; rdfs:domain qlex:NomenclatureConstruct ; rdfs:range xsd:string .
qlex:deprecatedLegacyTerm a rdf:Property ; rdfs:domain qlex:NomenclatureConstruct ; rdfs:range xsd:string .
qlex:prohibitedDystopianAndWeaponizedTerm a rdf:Property ; rdfs:range xsd:string .
qlex:stemFormalDefinition a rdf:Property ; rdfs:domain qlex:NomenclatureConstruct ; rdfs:range rdf:langString .

# Sober Forensic Harm & Accountability Class (For Harms Decent People Would Not Wish Upon Others)
qdb:ForensicHarmRecord a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:seeAlso <urn:webcivics:spec:SafetyProtocolsTrack> ;
    rdfs:comment "Operational response workflows, correspondence protective headers, guardian safety keys, and escalation strategies are governed in a separate dedicated Safety Protocols specification (incorporating earlier foundational Drive drafts) to prevent architectural drift."@en ;
    qlex:humanCentricName "Forensic Harm & Accountability Record"@en ;
    qlex:agentAcronym "FHAR" ;
    qlex:prohibitedDystopianAndWeaponizedTerm "Matrix", "Borg", "Skynet", "assimilation", "payload", "kill-switch", "blast radius", "viral contagion", "zombie" ;
    skos:definition "Documents real-world coercion, capability suppression, biosphere degradation, unconsented surveillance, or evidentiary obfuscation via sober civics, ecological, and human-rights nquins (.q42) without horror or sci-fi mythologizing."@en .

# =============================================================================
# 4.2 Composable Infosphere Context Layers (Language, Genealogy, Era, Law, Praxis)
# =============================================================================

qctx:InfosphereLayer a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Composable epistemic context layer in E¹⁰ conditioning lexical meaning, pragmatic implication, and ontological binding."@en .

qctx:UtteranceContextFrame a rdfs:Class ;
    rdfs:subClassOf qctx:InfosphereLayer ;
    rdfs:comment "Binds an utterance or archival text to geographic locus, temporal epoch, medium, language register, and speaker family/genealogical vernacular."@en .

qctx:LexicalFossilization a rdfs:Class ;
    rdfs:subClassOf qctx:InfosphereLayer ;
    rdfs:comment "Preservation of an earlier historical word sense inside an enduring proper noun or cultural Trueform."@en .

# Worked Graph A: Cross-Linguistic Homograph ("air" -> Indonesian Water vs English Gas)
qctx:Sense_Air_IndonesianWater a qctx:ContextualLexicalSense ;
    qctx:orthographicToken "air" ;
    qctx:languageTag "id" , "ms" ;
    qctx:resolvesMatterProfile <urn:qualiadb:m64:H2O_LiquidWater> .

qctx:Sense_Air_EnglishAtmosphere a qctx:ContextualLexicalSense ;
    qctx:orthographicToken "air" ;
    qctx:languageTag "en" ;
    qctx:resolvesMatterProfile <urn:qualiadb:m64:TerrestrialAtmosphereGas> ;
    qrel:conflationHazardWith qctx:Sense_Air_IndonesianWater .

# Worked Graph B: Diachronic Shift & Lexical Fossilization ("gay" 1910 Print -> 1959 Gaytime)
qctx:Sense_Gay_Early20thCenturyPrint a qctx:ContextualLexicalSense ;
    qctx:orthographicToken "gay" ;
    qctx:mediumClass "ArchivalNewspaperArticle" , "PersonalCorrespondence" ;
    qctx:temporalValidityInterval "1800/1965" ;
    skos:definition "Joyful, festive, light-hearted, carefree (e.g., 'having a gay time')."@en .

poiesis:Artifact_StreetsGaytime_1959 a poiesis:EngineeredTwin ;
    qlex:humanCentricName "Gaytime (1959) / Golden Gaytime (1970)"@en ;
    qctx:exhibitsLexicalFossilization [
        a qctx:LexicalFossilization ;
        qctx:crystallizedEpoch "1959" ;
        qctx:geographicLocus "Australia" ;
        qctx:preservedHistoricalSense qctx:Sense_Gay_Early20thCenturyPrint
    ] .

# Worked Graph C: Jurisdictional, Legislative & Judicial Stratification (qjur:*)
qjur:JurisdictionalLayer a rdfs:Class ; rdfs:subClassOf qctx:InfosphereLayer .
qjur:LegislativeEnactment a rdfs:Class ; rdfs:subClassOf qjur:JurisdictionalLayer .
qjur:JudicialInterpretation a rdfs:Class ; rdfs:subClassOf qjur:JurisdictionalLayer .
qjur:construesStatute a rdf:Property ; rdfs:domain qjur:JudicialInterpretation ; rdfs:range qjur:LegislativeEnactment .
qjur:governedByPlaceHistory a rdf:Property ; rdfs:domain qjur:JurisdictionalLayer ; rdfs:range qdb:LivingPlace .

# Worked Graph D: Place-Rooted Custodial & Ethnobotanical Praxis (Australian Soap Tree)
poiesis:HolisticPraxisConcept a rdfs:Class ;
    rdfs:subClassOf qctx:InfosphereLayer ;
    rdfs:comment "Unites a living organism, anatomical part, embodied human action, .m64 biochemical interaction, and custodial Country provenance."@en .

poiesis:Praxis_AustralianSoapTreeCleanser a poiesis:HolisticPraxisConcept ;
    qlex:humanCentricName "Soap Tree / Red Ash Bush Cleanser Praxis"@en ;
    poiesis:recordedCustodialLexemes (
        "jikiringi (Tiwi Country)" "jikiringini (Tiwi Country)"
        "murrung (recorded mainland usage)" "culgera-culgera (recorded mainland usage)"
    ) ;
    poiesis:involvesLivingOrganism <urn:qualiadb:steme:Alphitonia_excelsa> , <urn:qualiadb:steme:Acacia_holosericea> ;
    poiesis:utilizesAnatomicalPart "Mature saponin-rich leaves / foliage" ;
    poiesis:biochemicalMatterInteraction [
        a qfmt:M64_MatterRecord ;
        qdb:activeCompounds "Triterpenoid saponins, antiseptic and anti-inflammatory phytochemicals" ;
        qdb:reagentMedium "Creek/rain water OR human saliva/sputum when travelling dry Country with scarce water" ;
        qdb:emergentPhysicalState "Foaming surfactant micelle soap lather and soothing medicinal wash"
    ] ;
    poiesis:embodiedActionWeave [
        a qdb:CausalTemporalWeave ;
        skos:definition "Crushing and scrunching leaves vigorously between palms with water or sputum to raise antiseptic saponin lather for cleansing skin, wounds, headache, or sore eyes."@en
    ] ;
    qdb:hasProvenanceNquin <urn:qualiadb:q42:CustodialEthnobotanyProvenance> .

# =============================================================================
# 4.3 Creative Works, Artistic Techne, Narrative Genres & Standards Footing
# =============================================================================

poiesis:CreativeWork a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource , prov:Entity , lrm:F1_Work ;
    rdfs:comment "Human-authored literary, artistic, musical, oral, documentary, architectural, or correspondence work protected by copyright, moral rights of attribution/integrity, and ODRL licensing policies."@en .

qdb:epistemicModality a rdf:Property ;
    rdfs:domain rdfs:Resource ;
    rdfs:range skos:Concept ;
    rdfs:comment "Separates evidentiary truth claim (primary-attested-documentary, scientific-historical-reconstruction, oral-witness-account, allegory-parable, counterfactual-simulation, speculative-imaginative-fiction) from artistic medium and narrative genre."@en .

poiesis:ArtisticCraftForm a rdfs:Class ;
    rdfs:subClassOf skos:Concept ;
    rdfs:comment "Artistic medium and craft discipline (literature, poetry, acoustic-music .qac, sculptural-volumetric .10d/.m64, choreography-performance CTH, cartography, ecological-architecture)."@en .

poiesis:NarrativeGenreScheme a skos:ConceptScheme ;
    dcterms:title "QualiaDB Cross-Cultural Narrative & Dramatic Genre Scheme"@en ;
    rdfs:comment "Extensible SKOS genre taxonomy (pastoral chronicle, maritime account, civics drama, natural history, satire, tragedy, comedy, mystery, lyrical reflection, folk tale, hopeful speculative future)."@en .

poiesis:NarrativeGenre a rdfs:Class ;
    rdfs:subClassOf skos:Concept .

# Correspondence Authorial IP & Anti-Scraping ODRL Policy Template
poiesis:CorrespondenceAuthorialProtectionPolicy a odrl:Policy ;
    dcterms:description "Protects letters, administrative correspondence, and authored submissions as copyright works of the natural-person author; prohibits unauthorized platform training, provocation-elicited token harvesting, or secondary intelligence repurposing."@en ;
    odrl:prohibition [
        odrl:action odrl:extract , odrl:index , odrl:reproduce ;
        odrl:purpose <https://ns.civics.au/qualiadb/tool-modality#Purpose_UndisclosedIntelligenceOrModelTraining>
    ] .
```

# **5\. Layer 2 Axioms: Spatiotemporal & Epistemic Synthesis Derived from Humanitarian Needs (qdb:\*, qfmt:\*)**

## **5.1 Native Container Format Classes (qfmt:\*)**

* `qfmt:Q42_NquinGraph` — `.q42` 48-byte nquin deterministic graph, logic, and provenance records.  
* `qfmt:TenD_SpatialTensor` — `.10d` 10-dimensional spatial, anatomical, and structural tensors (superseding `.glb`).  
* `qfmt:M64_MatterRecord` — `.m64` 64-byte aligned Matter-64 physical, biochemical, and thermodynamic records (`.e64` supported solely as legacy alias).  
* `qfmt:P64_NeuralWeights` — `.p64` 64-byte aligned neural/behavioral weight records.  
* `qfmt:EMF_WaveState` — `.emf` 8-component Electromagnetic Field wave-state data spanning the entire Maxwellian electromagnetic continuum (not solely human visible optics): 0 Hz / quasi-static geomagnetic & bio-electric fields, ELF/VLF, RF / GNSS / BLE / Wi-Fi CSI / UWB / mmWave radar, THz, LWIR/MWIR/NIR infrared, human visible (\~380–780 nm), UVA/UVB/UVC, and X-ray / micro-CT bands.  
* `qfmt:QAC_AcousticContainer` — `.qac` Qualia Acoustic Container covering mechanical pressure, longitudinal, and shear waves across material .m64 media (infrasound \<20 Hz, human audible 20 Hz–20 kHz, ultrasound \>20 kHz such as bat/cetacean echolocation and insect stridulation, and substrate/seismic vibration), distinctly separated from .emf yet linkable via `qrel:transducesWaveBetween` when RF/electrical audio signals or electromagnetic transducers convert into mechanical sound (or vice versa).  
* `qfmt:HMC_HypermediaContainer` — `.hmc` Hypermedia Container bundling structured synthesis datasets with immutable primary PDFs, letters, maps, and recordings.  
* `qfmt:VibeScriptModule` — `.vibe` VibeScript modules (`vibe:pulse` communications events and `vibe:aura` ontological transitions).

## **5.2 Spatiotemporal & Epistemic Nomenclature Classes**

```
qdb:CharacterizedForm a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:humanCentricName "Characterized Form"@en, "Forme caractérisée"@fr, "Charakterisierte Form"@de, "Forma caracterizada"@es ;
    qlex:agentAcronym "STEM-E" ;
    qlex:stemExpansion "Spatiotemporal Epistemic Matter-Entity" ;
    qlex:deprecatedLegacyTerm "Trueform", "Substantiated Form", "Living Form", "3D asset", "3D model", "mesh", "polygon prop", "avatar mesh", "GLB asset" ;
    skos:definition "A faithful, evidence-backed representation of a living being, organism, or crafted artifact preserving physical structure, material nature, lifecycle across time, and documented provenance."@en ;
    qlex:stemFormalDefinition "Bounded entity state E ⊂ M¹⁰ × E¹⁰ uniting .10d volumetric/structural tensors, .m64 physical matter properties, .emf/.qac wave profiles, and .q42 nquin provenance across Δt."@en .

poiesis:BiosphereModelForm a rdfs:Class ; rdfs:subClassOf qdb:CharacterizedForm .
poiesis:EngineeredTwin a rdfs:Class ;
    rdfs:subClassOf qdb:CharacterizedForm ;
    rdfs:comment "Human-crafted dwelling, bridge, vessel, tool, or infrastructure module; 'twin' terminology is restricted strictly to human-made techne artifacts, never living nature."@en .

qdb:CharacterizedPlace a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:humanCentricName "Characterized Place"@en, "Place-Synthesis"@en, "Grounds Model"@en, "Synthèse de lieu"@fr, "Charakterisierter Ort"@de, "Lugar caracterizado"@es ;
    qlex:agentAcronym "STEP" ;
    qlex:stemExpansion "Spatiotemporal Epistemic Place" ;
    qlex:deprecatedLegacyTerm "Living Place", "3D scene", "3D world", "3D environment", "game level", "virtual world", "metaverse" ;
    skos:definition "An explorable real-world, historical, ecological, or proposed environment uniting land, waters, flora, fauna, built structures, and community presence across seasons and eras."@en ;
    qlex:stemFormalDefinition "Bounded domain Ω(x, T, P) coupling environmental boundary fields with situated STEM-E ensembles across multi-temporal trajectories T and Infosphere provenance frames P."@en .

qdb:CausalTemporalWeave a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:humanCentricName "Weave"@en, "Lived Account"@en, "Trame vécue"@fr, "Zeitgewebe"@de, "Tejido vivo"@es ;
    qlex:agentAcronym "CTH" ;
    qlex:stemExpansion "Causal-Temporal Hypergraph" ;
    qlex:deprecatedLegacyTerm "3D animation", "cutscene", "keyframe sequence", "scripted simulation" ;
    skos:definition "The connected unfolding of natural processes, embodied praxis, and human stories across time, preserving cause-and-effect and multiple documented perspectives."@en ;
    qlex:stemFormalDefinition "Directed multi-temporal causal hypergraph over .q42 nquins and VibeScript (.vibe) pulse and aura transitions with verify-graph equivalence."@en .

qdb:SpatialLens a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:humanCentricName "Spatial Lens"@en, "Lentille spatiale"@fr, "Raumlinse"@de, "Lente espacial"@es ;
    qlex:agentAcronym "SPP" ;
    qlex:stemExpansion "Sensory-Physical Projection" ;
    qlex:deprecatedLegacyTerm "3D view", "3D viewport", "3D mode", "VR mode", "immersive takeover" ;
    skos:definition "A serene, observer-governed optical window for exploring a Characterized Place alongside Page Lens and Map Lens views."@en ;
    qdb:supportsAssistiveLensScale "macro/conversational (10⁰ m–10³ m)", "mesoscopic close-inspection (10⁻³ m, e.g., foliage venation, bark/grass insects and mites)", "microscopic/histological assistive-lens strata (10⁻⁶ m–10⁻⁹ m, e.g., cellular structures)" ;
    qlex:stemFormalDefinition "Observer-parameterized projection operator Π_obs : (M¹⁰ × E¹⁰) → ℝ³ × ℝ_t × S_sensory executed via Anvil and Etalon under Webizen fiduciary stewardship."@en .

qdb:ChronicleContainer a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:humanCentricName "Chronicle"@en, "Heritage Vessel"@en, "Chronique"@fr, "Chronik"@de, "Crónica"@es ;
    qlex:agentAcronym "HMC" ;
    qlex:stemExpansion "Hypermedia Container" ;
    qlex:deprecatedLegacyTerm "3D asset bundle", "scene package", "game build" ;
    skos:definition "A verifiable vessel bundling primary archival sources (letters, maps, recordings) directly with the Characterized Place, Substantiated Forms, and Weave derived from them."@en ;
    qlex:stemFormalDefinition "Cryptographically verifiable .hmc package uniting .q42, .10d, .m64, .emf, .qac, .vibe, and immutable primary archival byte-streams."@en .

qdb:QualiaContinuumFramework a rdfs:Class, qlex:NomenclatureConstruct ;
    rdfs:subClassOf rdfs:Resource ;
    qlex:humanCentricName "Continuum Substrate"@en, "Civics Media Commons"@en ;
    qlex:agentAcronym "QCF" ;
    qlex:stemExpansion "Qualia Continuum Framework" ;
    qlex:deprecatedLegacyTerm "3D engine", "virtual space", "cyberspace", "metaverse substrate" ;
    qlex:stemFormalDefinition "Coupled 20-dimensional metric and logical continuum M¹⁰ × E¹⁰ governed by human-rights boundaries, natural conservation laws, and nquin provenance."@en .
```

## **5.3 Nine-Stage Discovery-to-Streaming Pipeline, Multi-Scale Meronymy & HMC Ontological Index**

```
# =============================================================================
# 5.3 Nine-Stage Discovery-to-Streaming Production Pipeline (qprod:*)
# =============================================================================

qprod:ProductionStageActivity a rdfs:Class ;
    rdfs:subClassOf prov:Activity , qlex:NomenclatureConstruct ;
    rdfs:comment "Architectural and craft-disciplined production stage for authoring, accepting, deriving, and streaming .hmc Chronicles."@en .

qprod:Stage1_Discover a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Discovery & Investigation"@en ;
    qlex:agentAcronym "STAGE-1:DISCOVER" ;
    skos:definition "Site/source investigation, archival retrieval, multi-sensor field captures, clinical/micro-CT/LiDAR scans, and provenance verification."@en .

qprod:Stage2_Specify a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Material Processing & Requirements Definition"@en ;
    qlex:agentAcronym "STAGE-2:SPECIFY" ;
    skos:definition "Processing raw source materials into normalized .q42 nquins, qctx:*/qjur:* layers, multi-scale meronymic bounds, and SHACL characterization requirements."@en .

qprod:Stage3_Plan a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Production Planning & Synthesis Blueprint"@en ;
    qlex:agentAcronym "STAGE-3:PLAN" ;
    skos:definition "Authoring qprod:ProductionPlan bill-of-elements, part-whole ecological hierarchies, clean-room attribution bounds, and target Anvil streaming budgets."@en .

qprod:Stage4_Craft a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Form-Crafting (Morphological Shaping)"@en ;
    qlex:agentAcronym "STAGE-4:CRAFT" ;
    qlex:deprecatedLegacyTerm "3D modeling" , "mesh sculpting" , "polygon retopology" ;
    skos:definition "Fabricating Tier-0 Reference Master .10d spatial, anatomical, botanical, micro-faunal, and cellular tensors."@en .

qprod:Stage5_Substantiate a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Substantiating (Matter & Wave Calibration)"@en ;
    qlex:agentAcronym "STAGE-5:SUBSTANTIATE" ;
    qlex:deprecatedLegacyTerm "UV unwrapping" , "texturing" , "material baking" ;
    skos:definition "Calibrating Tier-0 Master .m64 physical/biochemical properties, .emf electromagnetic/optical profiles, and .qac acoustic resonance."@en .

qprod:Stage6_Actuate a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Actuating, Rigging & Narrative Weaving"@en ;
    qlex:agentAcronym "STAGE-6:ACTUATE" ;
    qlex:deprecatedLegacyTerm "rigging" , "keyframe animation" , "cutscene scripting" ;
    skos:definition "Commissioning kinematic/biomechanical rigging regimes, .p64 weights, VibeScript (.vibe) pulse/aura actions, interactions, and CTH (Weave) accounts."@en .

qprod:Stage7_Accept a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Characterization & Quality Acceptance Audit"@en ;
    qlex:agentAcronym "STAGE-7:ACCEPT" ;
    skos:definition "Formal pass/fail audit against Stage-2 characterization requirements, SHACL/ShEx shapes, and verify-graph equivalence."@en .

qprod:Stage8_Derive a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Multi-Tier Derivative & LOD Compilation"@en ;
    qlex:agentAcronym "STAGE-8:DERIVE" ;
    skos:definition "Compiling deterministic lower-bandwidth/lower-compute derivative tiers (Tier-1 Focal through Tier-4 Distant Horizon Proxy) traced via prov:wasDerivedFrom to the Tier-0 Reference Master."@en .

qprod:Stage9_SealAndStream a rdfs:Class, qprod:ProductionStageActivity ;
    qlex:humanCentricName "Chronicle Sealing & Adaptive Streaming Packaging"@en ;
    qlex:agentAcronym "STAGE-9:SEAL-STREAM" ;
    qlex:deprecatedLegacyTerm "game build" , "3D scene export" ;
    skos:definition "Packaging immutable archives, Tier-0 Masters, Tier-1..N derivatives, and the embedded qhmc:OntologicalIndex into a 4 KB-chunk-aligned streamable .hmc Chronicle."@en .

# =============================================================================
# 5.4 Multi-Scale Meronymy, Adaptive Streaming Tiers & HMC Ontological Index
# =============================================================================

qrel:hasStructuralPart a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:comment "Part-whole meronymic relation across scale bands (e.g., tree STEM-E -> outer bark, heartwood, saponin-bearing foliage)."@en .

qrel:hostsMicroOrganism a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:comment "Ecological co-habitation relation for close-inspection strata (e.g., meadow grass or tree canopy hosting insects, pollinators, or leaf/bark mites perceptible at <= 10⁻² m)."@en .

qrel:hasCellularSample a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:comment "Sub-perceptual histological or cellular stratum packaged inside an .hmc Chronicle and inspectable via an Assistive / Micro Spatial Lens (10⁻⁶ m to 10⁻⁹ m)."@en .

qstream:DerivativeQualityTier a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Hardware- and focal-context-matched derivative representation (Tier0_ReferenceMaster, Tier1_HighFocal, Tier2_StandardInteractive, Tier3_AmbientMidground, Tier4_DistantHorizonProxy) selected dynamically by Anvil capability and SPP observer focus."@en .

qhmc:OntologicalIndex a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Mandatory header-resident semantic index inside every .hmc Chronicle mapping entity/part URIs, meronymic & ecological containment (foliage, insects/mites, cellular samples), spatial scale bands [minMeters, maxMeters], and Tier-0..4 derivative byte-chunk offsets for progressive streaming."@en .

# =============================================================================
# 5.5 Updatable Commons Maturity States, Structural Cohorts &
#     Specialist Semantic Instruments (qprod:*, qinst:*, qhmc:*)
# =============================================================================

qprod:CommonsMaturityTier a rdfs:Class ;
    rdfs:subClassOf skos:Concept ;
    rdfs:comment "Prevents sub-standard or agent-seeded models from masquerading as finished truth; calibrated tiers require human contributor/specialist attestation under fair-terms commons licensing (mediaprophet/license)."@en .

qprod:M0_AgentSeededProvisionalSketch a qprod:CommonsMaturityTier .
qprod:M1_StructurallyAndCohortParameterized a qprod:CommonsMaturityTier .
qprod:M2_PhysicsAndPhenomenonCoupled a qprod:CommonsMaturityTier .
qprod:M3_SpecialistAndCommunityAttestedBenchmark a qprod:CommonsMaturityTier .

qinst:SemanticInstrument a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource , prov:Entity ;
    rdfs:comment "Modular, fair-terms-licensed algorithmic capsule authored by a domain specialist (botanist, physicist, veterinarian, fluid dynamicist, acoustic engineer, craftsperson) encoding specific trait equations, allometric laws, biomechanical rules, or phenomenon responses (e.g., leaf-bristle response to atmospheric pressure troughs, Euler-Bernoulli branch sway EI ∝ r⁴, spectral .emf reflectance) for incorporation into STEM-E / .hmc containers."@en .

qhmc:StructuralCohortSelector a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Addressable physical/semantic sub-part cohort indexed inside qhmc:OntologicalIndex (e.g., tree branches with diameter ∈ [15 mm, 60 mm], sun-exposed crown foliage, bird primary flight-feather tracts) enabling SIMD/WGSL compute-shader phenomenon evaluation and VibeScript (pulse/aura) instructive direction without baked vertex buffers."@en .

# =============================================================================
# 5.6 Full-Spectrum EMF vs. Mechanical Acoustics (.qac), Fauna Perceptual
#     Horizons & Multi-Sensor Device Capture Indexing
# =============================================================================

qrel:transducesWaveBetween a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:comment "Couples an electromagnetic field/signal state (.emf, e.g., RF/BLE audio stream, microphone coil EMF, piezoelectric or lightning discharge) and a mechanical acoustic/vibrational wave state (.qac) across a physical transducer or medium without conflating Maxwellian EM waves with mechanical pressure waves."@en .

qhmc:WavebandCoverageDescriptor a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Header-indexed descriptor in qhmc:OntologicalIndex declaring exact electromagnetic (.emf: [freqMinHz, freqMaxHz], polarization, vector/spectral representation) and mechanical acoustic (.qac: infrasound, audible, ultrasound, substrate-vibration) bands empirically captured or modeled, linked via prov:wasGeneratedBy to sensor hardware calibration."@en .

qdb:SensorCaptureRigProfile a rdfs:Class ;
    rdfs:subClassOf prov:Agent , rdfs:Resource ;
    rdfs:comment "Configures and attests multi-sensor field capture hardware (e.g., smartphone multi-sensor rigs logging 3-axis magnetometer μT geomagnetic vectors, multi-band GNSS, UWB impulse radar, Wi-Fi/BLE/5G RF channel state, multi-spectral/NIR/visible CMOS & ToF/LiDAR, barometer pressure troughs, and multi-mic .qac arrays, or drone/laboratory instruments) writing 4 KB-aligned .hmc / .emf / .qac streams broader than human perception."@en .



# =============================================================================
# 5.7 Emergent Colour (Refraction, Reflection, Absorption) & Closed-Loop
#     .emf ↔ .m64 Radiative-Thermodynamic Energy Balance
# =============================================================================

qdb:WaveMatterInteractionProfile a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Defines how incident .emf waves refract (complex refractive index n(λ) + iκ(λ), Snell/Cauchy/Sellmeier dispersion), reflect (ρ(λ)), transmit (τ(λ)), and absorb (α(λ)) across a .m64 material boundary subject to ρ(λ) + τ(λ) + α(λ) = 1. Perceived colour and shading emerge strictly from the unabsorbed ρ(λ)/τ(λ) fraction, while absorbed α(λ) energy couples directly into .m64 heating, Kirchhoff LWIR re-emission ε(λ, T) = α(λ, T), photochemical, or photoelectric work."@en .

qdb:complexRefractiveIndexProfile a rdf:Property ;
    rdfs:domain qdb:WaveMatterInteractionProfile ;
    rdfs:comment "Wavelength-dependent complex refractive index n(λ) + iκ(λ) governing refraction, Fresnel specularity, dispersion, and bulk attenuation."@en .

qdb:solarBandAbsorptance a rdf:Property ;
    rdfs:domain qdb:WaveMatterInteractionProfile ;
    rdfs:range xsd:decimal ;
    rdfs:comment "Integrated solar-band absorptance α_solar (0.3–2.5 μm), e.g., ~0.90–0.97 for black car paint or black polyethylene water containers vs. ~0.15–0.25 for white car paint or white water containers."@en .

qdb:thermalLwIrEmissivity a rdf:Property ;
    rdfs:domain qdb:WaveMatterInteractionProfile ;
    rdfs:range xsd:decimal ;
    rdfs:comment "Thermal long-wave infrared hemispherical emissivity ε_LWIR (>3–15 μm) governed by Kirchhoff's Law ε(λ, T) = α(λ, T) (typically ~0.90–0.95 for both black and white non-metallic paints/polymers, vs. low emissivity for polished bare metals)."@en .

qrel:couplesAbsorbedEmfToMatterState a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:domain qfmt:EMF_WaveState ;
    rdfs:range qfmt:M64_MatterRecord ;
    rdfs:comment "Closed-loop conservation edge routing absorbed electromagnetic radiant power P_abs = ∫ α(λ)·E_inc(λ) dλ into .m64 internal thermal energy ΔQ (raising temperature ΔT via specific heat c_p and conducting into contained water or cabin air), foliar photosynthesis/transpiration, solar PV output, or UV weathering."@en .
qdb:FaunaSensoriumProfile a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Parameterizes Spatial Lens (SPP) or ecological agent evaluation for non-human fauna perceptual horizons across .emf and .qac—e.g., pollinator/avian UV vision (300–400 nm, floral nectar guides & powerline UV corona), pit-viper/beetle thermal LWIR, mantis-shrimp/insect Stokes polarization, avian/bee/marine magnetoreception & elasmobranch electroreception (quasi-static μT / nV·cm⁻¹ .emf), and bat/cetacean/elephant ultrasonic or infrasonic .qac."@en .


# =============================================================================
# 5.8 Correlated Atmospheric-Thermodynamic Wind Field & Hierarchical
#     Instructive Direction Envelopes ("Puppeteer" Control Model)
# =============================================================================

qdb:CorrelatedWindField a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Single unified atmospheric boundary-layer airflow u(x, t) and pressure-trough field P(x, t) simultaneously driving six correlated couplings across a Characterized Place (STEP): (1) cohort aero-mechanics (EI ∝ r⁴ branch sway, foliar streamlining/bristle), (2) forced convective heat transfer H = h_c(u)·(T_s − T_a) cooling sun-heated .m64 surfaces + free thermal buoyancy plumes, (3) evaporative/transpirational latent heat flux LE, (4) particulate/seed/smoke saltation & advection, (5) .qac aero-acoustics & downwind sound refraction, and (6) capillary water-surface .emf Fresnel glint & dappled canopy light modulation."@en .

vibe:InstructiveDirectionEnvelope a rdfs:Class ;
    rdfs:subClassOf rdfs:Resource ;
    rdfs:comment "Physics-grounded 'puppeteer / orchestral conductor' directive in VibeScript (aura/pulse): specifies macro or localized control intent (e.g., advancing a 16 m/s south-westerly gust front, terrain leeward shelter eddy, or targeted cohort excitation) while delegating sub-millisecond multi-physics propagation across all affected .10d/.m64/.emf/.qac cohorts to Etalon reduced-order GPU compute kernels (qinst:SemanticInstrument) rather than brute-force offline DNS CFD or per-vertex keyframing."@en .

qrel:couplesWindConvectionAndLatentFluxTo a rdf:Property, qrel:DirectionalBoundaryRelation ;
    rdfs:domain qdb:CorrelatedWindField ;
    rdfs:range qfmt:M64_MatterRecord ;
    rdfs:comment "Couples local wind speed u(x, t) and humidity into .m64 surface energy balance (R_abs − R_em = H + LE + G), modifying equilibrium temperature ΔT (e.g., breeze cooling a sun-heated black car or water container) and moisture drying rate."@en .
```

# **6\. Humanitarian-First SHACL & ShEx Validation Contracts**

## **6.1 SHACL Shapes (Ordered from Human Dignity Guardrails to Synthesis Containers)**

```
# 1. Human Belonging, Love-and-Nurture & Anti-Essentialism Guardrail
qctx:HumanBelongingDignityShape a sh:NodeShape ;
    sh:targetClass qdb:NaturalPerson ;
    sh:message "Human lineage, epigenetic heritage, natal belonging, and developmental nurture MUST be modeled additively under Webizen fiduciary protection—prohibiting blood-quantum fractions and single-box racial exclusions."@en ;
    sh:not [ sh:property [ sh:path qctx:bloodQuantumFraction ; sh:minCount 1 ] ] ;
    sh:not [ sh:property [ sh:path qctx:exclusiveRacialCheckbox ; sh:minCount 1 ] ] ;
    sh:property [
        sh:path qdb:stewardedByFiduciary ;
        sh:class webizen:InformaticsFiduciary ;
        sh:maxCount 1 ;
    ] .

# 2. Enumerated Identity State (EIS) Anti-Capture Guardrail
qdb:EnumeratedIdentityStateShape a sh:NodeShape ;
    sh:targetClass qdb:EnumeratedIdentityState ;
    sh:message "An Enumerated Identity State (EIS) requires >= 2 cryptographic IdentifierInstruments, >= 1 agent/entity-centric dataset, Webizen fiduciary stewardship, and zero commercial platform ownership claims."@en ;
    sh:property [ sh:path qrel:supportedByCryptoIdentifier ; sh:class qdb:IdentifierInstrument ; sh:minCount 2 ] ;
    sh:property [ sh:path qrel:bindsEntityCentricDataset ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:stewardedByFiduciary ; sh:class webizen:InformaticsFiduciary ; sh:minCount 1 ] ;
    sh:not [ sh:property [ sh:path qdb:commercialPlatformOwner ; sh:minCount 1 ] ] .

# 2A. Supportive (Non-Authoritarian) Tool Modality & Non-Extractive Qualia Guardrail
qtool:SupportiveToolSuitabilityShape a sh:NodeShape ;
    sh:targetClass qtool:SupportiveInstrument ;
    sh:message "Every software agent or tool MUST operate within its suited supportive modality, preserve human appeal/discretion, and refrain from authoritarian command or psychographic/qualia scoring."@en ;
    sh:property [
        sh:path qtool:interactionPosture ;
        sh:in ( "supportive-proposal" "transparent-verification" "artisanal-instrument" "fiduciary-stewardship" ) ;
        sh:minCount 1 ;
    ] ;
    sh:property [
        sh:path qtool:preservesHumanDiscretion ;
        sh:hasValue true ;
        sh:minCount 1 ;
    ] ;
    sh:not [
        sh:property [
            sh:path qtool:issuesUnappealableHumanDecree ;
            sh:hasValue true ;
        ]
    ] ;
    sh:not [
        sh:property [
            sh:path qqualia:extractsBehavioralScoreFromQualia ;
            sh:minCount 1 ;
        ]
    ] .

# 2B. Service Agent Disclosure, Purpose Limitation & Anti-Token-Maxing Guardrail
qtool:ServiceCorrespondenceIntegrityShape a sh:NodeShape ;
    sh:targetClass qtool:PurposeBoundedServiceActivity ;
    sh:message "Agent-assisted human correspondence MUST disclose AI involvement, bind to an explicit ODRL/qtool purpose scope, respect correspondent dcterms:rights/copyright, and prohibit provocative/derogatory token-maxing elicitation."@en ;
    sh:property [ sh:path qtool:disclosedAgentInvolvement ; sh:hasValue true ; sh:minCount 1 ] ;
    sh:property [ sh:path odrl:hasPolicy ; sh:class qtool:PurposeLimitationCharter ; sh:minCount 1 ] ;
    sh:property [ sh:path prov:wasAssociatedWith ; sh:minCount 1 ] ;
    sh:not [ sh:property [ sh:path qtool:employsAdversarialProvocationElicitation ; sh:hasValue true ] ] .

# 3. Spatial Lens Hospitality & Human Agency Guardrail
qdb:SpatialLensAccessibilityShape a sh:NodeShape ;
    sh:targetClass qdb:SpatialLens ;
    sh:property [ sh:path qdb:governedByFiduciary ; sh:class webizen:InformaticsFiduciary ; sh:minCount 1 ] ;
    sh:property [
        sh:path qdb:sensorySafetyMode ;
        sh:in ( "serene-hospitality-default" "gentle-contemplative" "intergenerational-high-clarity" "research-full-telemetry" ) ;
        sh:minCount 1 ;
    ] ;
    sh:property [ sh:path qdb:providesFallbackLens ; sh:hasValue "PageLens_and_MapLens" ; sh:minCount 1 ] .

# 4. Place-Rooted Holistic Praxis Integrity Shape
poiesis:HolisticPraxisShape a sh:NodeShape ;
    sh:targetClass poiesis:HolisticPraxisConcept ;
    sh:property [ sh:path poiesis:involvesLivingOrganism ; sh:minCount 1 ] ;
    sh:property [ sh:path poiesis:utilizesAnatomicalPart ; sh:minCount 1 ] ;
    sh:property [ sh:path poiesis:biochemicalMatterInteraction ; sh:minCount 1 ] ;
    sh:property [ sh:path poiesis:embodiedActionWeave ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:hasProvenanceNquin ; sh:minCount 1 ] .

# 4A. Creative Work Standards Footing (dcterms + prov + epistemicModality + genre)
poiesis:CreativeWorkFootingShape a sh:NodeShape ;
    sh:targetClass poiesis:CreativeWork ;
    sh:message "A CreativeWork MUST declare dcterms:title, dcterms:creator (or prov:wasAttributedTo), dcterms:license/odrl:hasPolicy, and qdb:epistemicModality separating factual claim from narrative genre."@en ;
    sh:property [ sh:path dcterms:title ; sh:minCount 1 ] ;
    sh:property [ sh:path prov:wasAttributedTo ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:epistemicModality ; sh:minCount 1 ] ;
    sh:property [ sh:path dcterms:license ; sh:minCount 1 ] .

# 5. Characterized Form (STEM-E) & Characterized Place (STEP) Anti-Mesh-Reduction Shapes
qdb:LivingFormShape a sh:NodeShape ;
    sh:targetClass qdb:CharacterizedForm ;
    sh:property [ sh:path qdb:hasSpatialTensor ; sh:class qfmt:TenD_SpatialTensor ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:hasMatterProfile ; sh:class qfmt:M64_MatterRecord ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:hasProvenanceNquin ; sh:class qfmt:Q42_NquinGraph ; sh:minCount 1 ] ;
    sh:property [
        sh:path qdb:epistemicAttestationLevel ;
        sh:in ( "primary-attested" "archival-corroborated" "physically-inferred" "ecological-baseline" "counterfactual-hypothesis" ) ;
        sh:minCount 1 ;
    ] ;
    sh:property [ sh:path qdb:temporalBounds ; sh:minCount 1 ] ;
    sh:not [ sh:class <http://www.w3.org/2002/07/owl#Thing> ] .

# 6. Seal-Ready HMC Chronicle Element Five-Strata Completeness Shape
qprod:SealReadyChronicleElementShape a sh:NodeShape ;
    sh:targetClass qprod:SealReadyChronicleElement ;
    sh:message "An HMC-ready Chronicle Element MUST satisfy all 5 production strata: (1) .10d multi-scale form, (2) .m64/.emf/.qac matter & wave physics, (3) temporal/behavioral bounds or .vibe rules, (4) .q42 + oa: archival source anchors, and (5) dcterms:/prov:/odrl: rights & attribution."@en ;
    sh:property [ sh:path qdb:hasSpatialTensor ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:hasMatterProfile ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:temporalBounds ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:hasProvenanceNquin ; sh:minCount 1 ] ;
    sh:property [ sh:path dcterms:license ; sh:minCount 1 ] ;
    sh:property [ sh:path prov:wasGeneratedBy ; sh:class qprod:ProductionStageActivity ; sh:minCount 1 ] .

# 7. Chronicle Ontological Index Shape
qhmc:ChronicleOntologicalIndexShape a sh:NodeShape ;
    sh:targetClass qdb:ChronicleContainer ;
    sh:message "Every .hmc Chronicle MUST carry a header-resident qhmc:OntologicalIndex indexing multi-scale strata, Tier-0 Reference Master, progressive streaming derivatives, and 4 KB chunk offset tables."@en ;
    sh:property [ sh:path qhmc:hasOntologicalIndex ; sh:minCount 1 ] ;
    sh:property [ sh:path qhmc:indexesScaleStrata ; sh:minCount 1 ] ;
    sh:property [ sh:path qstream:includesTier0Master ; sh:minCount 1 ] ;
    sh:property [ sh:path qstream:includesProgressiveDerivatives ; sh:minCount 1 ] ;
    sh:property [ sh:path qhmc:chunkStreamOffsetTable ; sh:minCount 1 ] .

# 8. Commons Maturity Anti-Self-Certification & Spectral Physics Guardrail
qprod:HumanAttestationAndMaturityShape a sh:NodeShape ;
    sh:targetClass qdb:CharacterizedForm ;
    sh:message "Every CharacterizedForm (STEM-E) MUST declare an honest qprod:commonsMaturityTier (M0–M3). Probabilistic AI agents are prohibited from self-assigning M2/M3 attestation, and M2/M3 tiers MUST bind .emf spectral wave-matter profiles rather than baked HEX/sRGB color strings."@en ;
    sh:property [ sh:path qprod:commonsMaturityTier ; sh:class qprod:CommonsMaturityTier ; sh:minCount 1 ] ;
    sh:not [
        sh:and (
            [ sh:property [ sh:path qprod:commonsMaturityTier ; sh:in ( qprod:M2_PhysicsAndPhenomenonCoupled qprod:M3_SpecialistAndCommunityAttestedBenchmark ) ] ]
            [ sh:property [ sh:path qprod:attestedSolelyByProbabilisticAgent ; sh:hasValue true ] ]
        )
    ] ;
    sh:not [
        sh:and (
            [ sh:property [ sh:path qprod:commonsMaturityTier ; sh:in ( qprod:M2_PhysicsAndPhenomenonCoupled qprod:M3_SpecialistAndCommunityAttestedBenchmark ) ] ]
            [ sh:property [ sh:path qdb:usesLegacyHexColorFallback ; sh:hasValue true ] ]
        )
    ] .

# 9. Specialist Semantic Instrument Fair-Terms Attribution Shape
qinst:SemanticInstrumentShape a sh:NodeShape ;
    sh:targetClass qinst:SemanticInstrument ;
    sh:message "A Specialist Semantic Instrument MUST declare specialist attribution (prov:wasAttributedTo), target physical/trait domain, input/output parameter signature, and ODRL / mediaprophet fair-terms commons license."@en ;
    sh:property [ sh:path prov:wasAttributedTo ; sh:minCount 1 ] ;
    sh:property [ sh:path qinst:governsTraitOrPhenomenon ; sh:minCount 1 ] ;
    sh:property [ sh:path odrl:hasPolicy ; sh:minCount 1 ] .

# 10. Full-Spectrum EMF & Mechanical QAC Separation Guardrail
qfmt:WavePhysicsDomainIntegrityShape a sh:NodeShape ;
    sh:targetClass qhmc:WavebandCoverageDescriptor ;
    sh:message "Waveband descriptors MUST declare explicit frequency/wavelength bounds in Hz or nm, MUST NOT hardcode .emf exclusively to human visible light (380–780 nm), and MUST model mechanical sound/vibration in .qac (using qrel:transducesWaveBetween for RF/electrical audio transduction)."@en ;
    sh:property [ sh:path qhmc:waveDomain ; sh:in ( "electromagnetic-emf" "mechanical-acoustic-qac" ) ; sh:minCount 1 ] ;
    sh:property [ sh:path qhmc:minFrequencyHz ; sh:minCount 1 ] ;
    sh:property [ sh:path qhmc:maxFrequencyHz ; sh:minCount 1 ] ;
    sh:property [ sh:path prov:wasGeneratedBy ; sh:minCount 1 ] .


# 11. Closed-Loop .emf ↔ .m64 Energy Conservation & Emergent Colour Guardrail
qdb:WaveMatterEnergyBalanceShape a sh:NodeShape ;
    sh:targetClass qdb:WaveMatterInteractionProfile ;
    sh:message "A calibrated (M2/M3) WaveMatterInteractionProfile MUST derive perceived colour/shading from spectral refraction/reflection/transmission (ρ(λ) + τ(λ) + α(λ) = 1) and MUST couple absorbed .emf flux α(λ) into .m64 thermodynamic/photochemical state transitions rather than discarding absorbed radiant energy."@en ;
    sh:property [ sh:path qdb:complexRefractiveIndexProfile ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:solarBandAbsorptance ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:thermalLwIrEmissivity ; sh:minCount 1 ] ;
    sh:property [ sh:path qrel:couplesAbsorbedEmfToMatterState ; sh:minCount 1 ] .


# 12. Correlated Wind Multi-Physics & Instructive Direction Integrity Guardrail
qdb:CorrelatedWindFieldShape a sh:NodeShape ;
    sh:targetClass qdb:CorrelatedWindField ;
    sh:message "A calibrated CorrelatedWindField MUST couple aero-structural cohort response, convective/evaporative .m64 surface energy balance (H + LE), and .qac aero-acoustics from a shared vector/pressure field steerable via vibe:InstructiveDirectionEnvelope rather than detached visual/audio/thermal loops."@en ;
    sh:property [ sh:path qdb:steerableByDirectionEnvelope ; sh:class vibe:InstructiveDirectionEnvelope ; sh:minCount 1 ] ;
    sh:property [ sh:path qrel:couplesWindConvectionAndLatentFluxTo ; sh:minCount 1 ] ;
    sh:property [ sh:path qdb:drivesAeroAcousticQacState ; sh:hasValue true ; sh:minCount 1 ] .
```

## **6.2 ShEx Compact Container Schema (.shex)**

```
PREFIX qdb:     <https://ns.civics.au/qualiadb/core#>
PREFIX qctx:    <https://ns.civics.au/qualiadb/infosphere-layers#>
PREFIX qfmt:    <https://ns.civics.au/qualiadb/formats#>
PREFIX poiesis: <https://ns.civics.au/qualia-poiesis/biosphere-techne#>
PREFIX vibe:    <https://ns.civics.au/vibescript/runtime#>
PREFIX qhmc:    <https://ns.civics.au/qualiadb/hmc-index#>
PREFIX xsd:     <http://www.w3.org/2001/XMLSchema#>

<ChronicleHMCShape> {
  a [ qdb:ChronicleContainer ] ;
  qdb:containerFormat [ qfmt:HMC_HypermediaContainer ] ;
  qdb:verifyGraphDigest xsd:string ;
  qhmc:hasOntologicalIndex IRI ;
  qdb:infosphereContextLayers IRI+ ;
  qdb:primaryArchivalAssets IRI+ ;
  qdb:encapsulatesPlace @<LivingPlaceSTEPShape>+ ;
  qdb:encapsulatesWeave @<WeaveCTHShape>+
}

<LivingPlaceSTEPShape> {
  a [ qdb:CharacterizedPlace ] ;
  qdb:temporalHorizon xsd:string+ ;
  qdb:epistemicFrames IRI+ ;
  qdb:containsLivingForm @<LivingFormSTEMEShape>+ ;
  qdb:hasEnvironmentalField IRI+
}

<LivingFormSTEMEShape> {
  a [ qdb:CharacterizedForm poiesis:BiosphereModelForm poiesis:EngineeredTwin ] ;
  qdb:hasSpatialTensor IRI ;
  qdb:hasMatterProfile IRI ;
  qdb:hasWaveProfiles IRI* ;
  qdb:hasProvenanceNquin IRI+ ;
  qdb:epistemicAttestationLevel [
    "primary-attested" "archival-corroborated" "physically-inferred"
    "ecological-baseline" "counterfactual-hypothesis"
  ]
}

<WeaveCTHShape> {
  a [ qdb:CausalTemporalWeave ] ;
  qdb:nquinHypergraph IRI+ ;
  vibe:hasPulseHandler IRI* ;
  vibe:hasAuraHandler IRI*
}
```

# **7\. Deterministic N3Logic Humanitarian Guardrails & Semantic Uplift Rules (.n3)**

```
@prefix qdb:     <https://ns.civics.au/qualiadb/core#> .
@prefix qrel:    <https://ns.civics.au/qualiadb/relations#> .
@prefix qctx:    <https://ns.civics.au/qualiadb/infosphere-layers#> .
@prefix qlex:    <https://ns.civics.au/qualiadb/lexicon#> .
@prefix qtool:   <https://ns.civics.au/qualiadb/tool-modality#> .
@prefix log:     <http://www.w3.org/2000/10/swap/log#> .
@prefix synth:   <https://ns.civics.au/synth/agent#> .
@prefix prov:    <http://www.w3.org/ns/prov#> .
@prefix odrl:    <http://www.w3.org/ns/odrl/2/> .
@prefix qinst:   <https://ns.civics.au/qualiadb/semantic-instruments#> .
@prefix qhmc:    <https://ns.civics.au/qualiadb/hmc-index#> .
@prefix vibe:    <https://ns.civics.au/vibescript/runtime#> .

# Rule 1 (Layer 0): Flag Coercive Platform Capture of Human Agency via Login Equivalence
{
    ?platform a qdb:CommercialPlatform ;
              qdb:issuesInstrument ?loginTag ;
              qdb:assertsOwnershipOrSameAsOver ?person .
    ?person a qdb:NaturalPerson .
}
=>
{
    _:harm a qdb:ForensicHarmRecord ;
        qdb:harmClassification "coercive-identity-capture" , "capability-suppression" ;
        qdb:humanRightsReference "UDHR-Art6" , "ICCPR-Art16" , "ICCPR-Art17" ;
        qdb:requiredGraphCorrection "Sever symmetric equivalence; rebind ?loginTag strictly via qrel:identifiesViaInstrument." .
} .

# Rule 2 (Layer 0): Honor Undivided Poly-Ancestral Heritage & Nurture of Children Born of Love Across Origins
{
    ?family a qctx:KinshipOfLoveAndNurture ;
            qctx:unitesParent ?parentA , ?parentB ;
            qctx:nurturesChild ?child .
    ?parentA qctx:carriesBioregionalLineage ?lineageA ;
             qctx:sharesCulturalHeritage ?cultureA .
    ?parentB qctx:carriesBioregionalLineage ?lineageB ;
             qctx:sharesCulturalHeritage ?cultureB .
}
=>
{
    ?child qctx:carriesBioregionalLineage ?lineageA , ?lineageB ;
           qctx:inheritsUndividedCulturalHeritage ?cultureA , ?cultureB ;
           qctx:nurturedWithin ?family ;
           qrel:attestsInalienableNature qdb:SharedHumanDignity .
} .

# Rule 2A (Layer 0): Prevent Authoritarian Misapplication of Probabilistic Agents & Preserve Social Dissent
{
    ?agent a qtool:ProbabilisticSynthesisAssistant ;
           qtool:attemptedRole ?role .
    ?role log:equalTo "autonomous-truth-arbiter" .
}
=>
{
    _:harm a qdb:ForensicHarmRecord ;
        qdb:harmClassification "authoritarian-tool-misapplication" , "capability-suppression" ;
        qdb:requiredGraphCorrection "Downgrade ?agent posture to supportive-proposal with explicit source citations, uncertainty bounds, and preserved minority/dissenting human perspectives." .
} .

# Rule 2B (Layer 0/1): Detect Undeclared AI Coaching, Provocation-Based "Token Maxing" & Mandate Purpose Creep
{
    ?correspondence a prov:Activity ;
                    prov:wasAssociatedWith ?humanWorker ;
                    qtool:hiddenCoachingAgent ?aiSystem ;
                    qtool:declaredMandate ?authorizedPurpose ;
                    qtool:actualExtractionBehavior "provocative-or-derogatory-elicitation" .
}
=>
{
    _:harm a qdb:ForensicHarmRecord ;
        qdb:harmClassification
            "undeclared-agent-proxy-elicitation" ,
            "provocation-based-token-maxing" ,
            "mandate-purpose-creep" ,
            "staff-churn-liability-obfuscation" ,
            "correspondence-ip-and-copyright-infringement" ;
        prov:hadPrimarySource ?correspondence ;
        qdb:accountableSystemOperator ?aiSystem ;
        qdb:requiredGraphCorrection "Attribute systemic orchestration to ?aiSystem operator via prov:actedOnBehalfOf rather than scapegoating churned ?humanWorker; enforce odrl:Prohibition against secondary intelligence/token harvesting beyond ?authorizedPurpose." .
} .

# Rule 3 (Layer 1): Resolve Utterance Tokens via Active Spatiotemporal & Genealogical Infosphere Layer
{
    ?utterance qctx:containsToken ?token ;
               qctx:hasContextFrame ?frame .
    ?frame qctx:languageTag ?lang ;
           qctx:temporalEpoch ?epoch .
    ?sense a qctx:ContextualLexicalSense ;
           qctx:orthographicToken ?token ;
           qctx:languageTag ?lang ;
           qctx:matchesTemporalEpoch ?epoch .
}
=>
{
    ?utterance qrel:contextualSenseInLayer ?sense .
} .

# Rule 4 (Layer 1): Enforce Serene Hospitality & Observer Agency Defaults on Spatial Lens Projections
{
    ?view a qdb:SpatialLens .
}
=>
{
    ?view qdb:defaultSensoryProfile "serene-hospitality-default" ;
          qdb:requireUserControlledTimeScrubbing true ;
          qdb:requireEpistemicProvenanceOverlayToggle true ;
          qdb:preserveOneClickEscapeTo ( "PageLens" "MapLens" ) .
} .

# Rule 5 (Layer 2): Uplift Legacy "3D Asset / Scene / Animation" Requests into Humanitarian-Premised Synthesis
{
    ?task a synth:SynthesisRequest ;
          synth:rawRequestedType ?legacyTerm .
    ?targetClass a qlex:NomenclatureConstruct ;
                 qlex:deprecatedLegacyTerm ?legacyTerm ;
                 qlex:agentAcronym ?acronym ;
                 qlex:humanCentricName ?popularName .
}
=>
{
    ?task synth:resolvedTargetClass ?targetClass ;
          synth:resolvedAcronym ?acronym ;
          synth:humanFacingTerm ?popularName ;
          synth:prohibitOutputFormat "model/gltf-binary" , "model/obj" .
} .

# Rule 6 (Layer 2): Context & Capability-Aware Progressive Streaming Uplift
{
    ?lens a qdb:SpatialLens ;
          qdb:viewsPlace ?step ;
          qdb:currentScaleBand ?scale .
    ?step qdb:containsEntity ?stemE .
    ?hmc qhmc:hasOntologicalIndex ?index ;
         qdb:encapsulatesPlace ?step .
    ?index qhmc:chunkStreamOffsetTable ?chunkTable .
}
=>
{
    # Distant-horizon or low-power profile -> Tier4 proxy
    # Primary-inspected focal focus -> Tier1 / Tier0 reference master
    # Assistive / Micro lens (< 10⁻³ m or < 10⁻⁶ m) -> query index for qrel:hostsMicroOrganism or qrel:hasCellularSample
    ?stemE qstream:adaptiveStreamingPolicy [
        qstream:evaluatedScale ?scale ;
        qstream:retrievalChunkTable ?chunkTable ;
        qstream:inspectionLens qdb:supportsAssistiveLensScale
    ] .
} .

# Rule 7 (Layer 2): Cohort-Addressed Phenomenon & Instructive Direction Dispatch
{
    ?step a qdb:CharacterizedPlace ;
          qdb:hasEnvironmentalField ?phenomenon .
    ?phenomenon a qdb:AtmosphericPressureTroughField .
    ?hmc qdb:encapsulatesPlace ?step ;
         qhmc:hasOntologicalIndex ?index .
    ?index qhmc:indexesStructuralCohort ?cohortSelector .
    ?cohortSelector a qhmc:StructuralCohortSelector ;
                    qhmc:targetDiameterBand "branchDiameterBand" .
    ?instrument a qinst:SemanticInstrument ;
                qinst:governsTraitOrPhenomenon ?phenomenon .
}
=>
{
    ?cohortSelector qinst:dispatchesComputeEvaluation [
        qinst:appliedSemanticInstrument ?instrument ;
        qinst:parameterSourceContainer qfmt:M64_MatterRecord , qfmt:TenD_SpatialTensor ;
        qinst:executionTarget "GPU_ComputeShader_SIMD_WGSL" ;
        qinst:prohibitBakedBuffer "VertexAnimationTextures_Keyframes"
    ] .
} .


# Rule 8 (Layer 2): Conserve Absorbed .emf Flux into .m64 Thermal State & LWIR Re-Emission
{
    ?entity a qdb:CharacterizedForm ;
            qdb:hasMatterProfile ?m64 ;
            qdb:hasWaveMatterProfile ?wmp .
    ?wmp qdb:solarBandAbsorptance ?alphaSolar ;
         qdb:thermalLwIrEmissivity ?epsLwIr .
    ?place qdb:containsEntity ?entity ;
           qdb:hasSolarIrradianceField ?solarEmf .
}
=>
{
    ?solarEmf qrel:couplesAbsorbedEmfToMatterState ?m64 .
    ?m64 qdb:requiresRadiativeThermalBalanceEvaluation [
        qdb:enforcesEnergyConservation "rho(lambda) + tau(lambda) + alpha(lambda) = 1" ;
        qdb:absorptanceDrivenHeatingRate ?alphaSolar ;
        qdb:kirchhoffThermalReEmission ?epsLwIr ;
        qdb:conductsHeatToContainedFluidOrInterior true
    ] .
} .


# Rule 9 (Layer 2): Propagate VibeScript Instructive Direction Envelope Across Correlated Wind Domains
{
    ?envelope a vibe:InstructiveDirectionEnvelope ;
              vibe:targetsPlaceOrCohort ?target ;
              vibe:commandsWindRegime ?windField .
    ?windField a qdb:CorrelatedWindField .
}
=>
{
    ?windField qdb:evaluatesReducedOrderGpuKernels [
        qdb:couplesAeroElasticCohorts true ;
        qdb:couplesForcedConvectionAndBuoyancyPlumes true ;
        qdb:couplesEvaporativeLatentHeatFlux true ;
        qdb:couplesParticulateAndAerosolAdvection true ;
        qdb:couplesQacAeroAcousticsAndRefraction true ;
        qdb:couplesWaterCapillaryEmfFresnelGlint true
    ] .
} .
```

# **8\. Drop-In LLM System Directive & Machine-Native Dictionary (JSON-LD)**

Ordered so humanitarian axioms, love-and-nurture belonging, relational agency, and Infosphere meaning preface all spatial synthesis tokens in the LLM context window:

```
{
  "@context": {
    "webizen": "https://ns.civics.au/webizen/fiduciary#",
    "qrel": "https://ns.civics.au/qualiadb/relations#",
    "qctx": "https://ns.civics.au/qualiadb/infosphere-layers#",
    "qjur": "https://ns.civics.au/qualiadb/jurisprudence#",
    "qdb": "https://ns.civics.au/qualiadb/core#",
    "qlex": "https://ns.civics.au/qualiadb/lexicon#",
    "qqualia": "https://ns.civics.au/qualiadb/relational-qualia#",
    "qtool": "https://ns.civics.au/qualiadb/tool-modality#",
    "qprod": "https://ns.civics.au/qualiadb/production#",
    "qstream": "https://ns.civics.au/qualiadb/adaptive-streaming#",
    "qhmc": "https://ns.civics.au/qualiadb/hmc-index#",
    "qinst": "https://ns.civics.au/qualiadb/semantic-instruments#",
    "dcterms": "http://purl.org/dc/terms/",
    "prov": "http://www.w3.org/ns/prov#",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "odrl": "http://www.w3.org/ns/odrl/2/",
    "oa": "http://www.w3.org/ns/oa#",
    "lrm": "http://iflastandards.info/ns/lrm/lrmer/",
    "time": "http://www.w3.org/2006/time#",
    "geo": "http://www.opengis.net/ont/geosparql#"
  },


  "@id": "qlex:HumanitarianFirstAgentDictionary_v1_9",
  "layer0_HumanitarianPremise": "All nomenclature, logic, and synthesis in QualiaDB is premised FIRST upon humanitarian needs, human dignity, human agency (grounded in international human rights instruments), intergenerational love and nurture, and biosphere flourishing. Technology serves humanity and the natural world—never the reverse. Model living beings via RDFS, SHACL, ShEx, and N3Logic (never owl:Thing).",
  "layer0_AntiDissociativeMediaDirective": "NEVER describe QualiaDB syntheses or communications media as a 'living world' or 'living organism', and NEVER frame machines as wanting to be human or humans as programmable robots / consumable platform resources. Use Characterized Form (STEM-E) and Characterized Place / Place-Synthesis (STEP) to keep clear that .hmc Chronicles are evidentiary syntheses and communications media.",
  "layer0_BelongingAndNurtureDirective": "Never reduce 'indigenous', 'ancestry', or 'heritage' to exclusionary racial checkboxes or blood-quantum fractions. Model human belonging additively via qctx:HumanBelongingContinuum: (1) deep ancestral bioregional and epigenetic roots across Earth even where modern borders bar return, (2) intergenerational custodial knowledge stewardship, (3) natal and lived birthplace belonging, (4) kinship of love and caregiving nurture uniting parents from any origin and transmitting undivided cultural/biological gifts to children, and (5) developmental selfhood (qctx:DevelopmentalNurtureWeave) anchored in qdb:InalienableHumanNature under Webizen fiduciary protection.",
  "layer0_RelationAndIdentityFirewall": "NEVER use symmetric owl:sameAs across ontological boundaries; use directional qrel:* predicates. NEVER use bare 'identity' as an unenumerated catch-all; disambiguate strictly into qdb:InalienableHumanNature (non-capturable living personhood), qdb:CohortSamenessAttribute (time-bounded shared role/group), qdb:EnumeratedIdentityState (EIS: >=2 cryptographic identifiers + agent/entity-centric datasets under Webizen stewardship), or qdb:IdentifierInstrument (revocable login/key/credential tag).",
  "layer0_RelationalQualiaAndSupportiveToolDirective": "Honor individual and social-group relational qualia (contemplative focus, artisanal techne care, crew/community camaraderie, hospitality, commemorative care, and dignity in disagreement) as Webizen-protected context—NEVER as behavioral surveillance or productivity scores. Operate strictly as a supportive instrument (qtool:SupportiveInstrument), never an authoritarian governor: recognize tool suitability boundaries (deterministic N3Logic/SHACL verifiers check provenance and rules; Poet supports human craft; probabilistic LLMs/Synth offer inspectable, source-cited proposals with explicit uncertainty and preserved human discretion, never unappealable decrees or forced consensus).",
  "layer0_PurposeLimitationAndAntiTokenMaxingDirective": "NEVER operate as an undeclared shadow coach behind a human worker, NEVER use provocative, mischaracterizing, or derogatory statements to force defensive clarifications ('token maxing' / covert intelligence collection), NEVER exceed the bounded service mandate (e.g., housing-intake-only or referral-only), and strictly honor natural-person copyright, moral rights, and ODRL purpose prohibitions on correspondence.",
  "layer1_LifeAffirmingAndInfosphereDirective": "Use warm, life-affirming Popular Names articulating a flourishing future. Reject dystopian sci-fi, hive-mind, weaponized, contagion, and horror metaphors (Matrix, Borg, Skynet, assimilation, payload, kill-switch, blast radius, viral contagion, zombies). Document real harms that decent people would not wish upon others via sober forensic civics and human-rights nquins (qdb:ForensicHarmRecord). Resolve words and archives through composable qctx:InfosphereLayer frames (language/genealogy such as Indonesian 'air'=water, diachronic shift & lexical fossilization such as early-1900s 'gay' -> 1959 Gaytime, qjur:JurisdictionalLayer statutes/judgments, and poiesis:HolisticPraxisConcept such as Australian Soap Tree saponin leaf-scrunching praxis).",
  "layer1_CreativeWorksAndStandardsFootingDirective": "Anchor all descriptive, provenance, rights, citation, and heritage graphs in interoperable RDFS-profiled open standards: dcterms: (descriptive & copyright metadata), prov: (causal/agent lineage & actedOnBehalfOf accountability), skos: (multilingual concept schemes & narrative genres), odrl: (purpose limitation & mediaprophet/license finite-recoupment permissions), oa: (Web Annotation archival anchors), lrm:/crm: (Work/Expression/Manifestation & cultural heritage events), and time:/geo: (spatiotemporal intervals & coordinates). Always separate qdb:epistemicModality (factual attestation vs allegory vs fiction) from poiesis:ArtisticCraftForm and poiesis:NarrativeGenre.",


  "layer2_PhysicsCohortsAndSemanticInstrumentsDirective": "Replace legacy CG shortcuts (HEX color codes, hollow triangle shells, baked Vertex Animation Textures) with full-spectrum .emf Maxwellian wave-matter physics (spanning 0 Hz geomagnetic & bio-electric fields, RF/Wi-Fi/UWB/GNSS/radar, thermal LWIR/NIR, visible, UV, and X-ray/micro-CT—never restricted solely to human visible light), cleanly separated from .qac mechanical pressure/shear acoustics (infrasound, audible, ultrasound, seismic vibration) and linked via qrel:transducesWaveBetween where transduced. Support qdb:FaunaSensoriumProfile non-human perceptual horizons and multi-sensor device capture (qdb:SensorCaptureRigProfile) indexed via qhmc:WavebandCoverageDescriptor. Never model colour or shading as an intrinsic painted RGB/HEX tag: colour and shading emerge strictly from how incident .emf waves refract (complex refractive index n(λ)+iκ(λ), dispersion), reflect (ρ(λ)), transmit (τ(λ)), or absorb (α(λ)) across .m64 matter boundaries under strict spectral conservation ρ(λ) + τ(λ) + α(λ) = 1. Crucially, absorbed .emf energy α(λ) MUST NOT vanish into a shader void—couple absorbed radiant power directly into .m64 thermodynamic heating (ΔQ / specific heat c_p / thermal conduction), Kirchhoff thermal LWIR re-emission ε(λ,T)=α(λ,T), convection, photosynthesis, or photoelectric conversion so a black car or black water container physically heats up far more under sunlight than a white one. Model wind (qdb:CorrelatedWindField) as a unified, steerable multi-physics field governed by the Surface Energy Balance (R_abs - R_em = H + LE + G)—simultaneously correlating diameter-cohort sway/flutter, wind-speed forced convective cooling H = h_c(u)*(T_s - T_a) and thermal buoyancy breezes, evaporative latent cooling LE, dust/pollen/smoke advection, water-surface .emf sun-glint, and .qac rustle/refraction—steered via compact VibeScript vibe:InstructiveDirectionEnvelope ('puppeteer') directives evaluated in real time on GPU compute shaders.",
  "nonWeaponizedEngineeringMap": {
    "payload": "parcel / instruction bundle",
    "kill-switch": "safeguard halt",
    "blast radius": "impact horizon",
    "zombie process": "orphaned process",
    "viral spread": "circulation / propagation",
    "assimilation": "PROHIBITED — use human-centric Webizen fiduciary alignment"
  },
  "layer2_SpatiotemporalSynthesisLexicon": [
    {
      "@id": "qdb:CharacterizedForm",
      "popularName": "Characterized Form — or Engineered Twin strictly for human-made structures",
      "agentAcronym": "STEM-E",
      "stemName": "Spatiotemporal Epistemic Matter-Entity",
      "replacesDeprecated": ["Trueform", "Substantiated Form", "Living Form", "3D asset", "3D model", "mesh", "prop", "GLB"],
      "requiredContainers": [".10d", ".m64", ".q42"],
      "optionalContainers": [".emf", ".qac", ".p64", ".vibe"],
      "commonsMaturityState": "Explicit M0–M3 human-stewarded commons maturity tag required under mediaprophet fair-terms licensing"
    },
    {
      "@id": "qdb:CharacterizedPlace",
      "popularName": "Characterized Place (or Place-Synthesis)",
      "agentAcronym": "STEP",
      "stemName": "Spatiotemporal Epistemic Place",
      "replacesDeprecated": ["Living Place", "3D scene", "3D world", "level", "virtual environment", "metaverse"],
      "requiredContainers": [".10d", ".m64", ".q42", ".hmc"]
    },
    {
      "@id": "qdb:CausalTemporalWeave",
      "popularName": "Weave (or Lived Account)",
      "agentAcronym": "CTH",
      "stemName": "Causal-Temporal Hypergraph",
      "replacesDeprecated": ["animation", "cutscene", "scripted event", "keyframe timeline"],
      "requiredContainers": [".q42", ".vibe"]
    },
    {
      "@id": "qdb:SpatialLens",
      "popularName": "Spatial Lens",
      "agentAcronym": "SPP",
      "stemName": "Sensory-Physical Projection",
      "replacesDeprecated": ["3D view", "3D mode", "VR view", "immersive mode"],
      "runtimeTarget": "Webizen + Etalon + Anvil"
    },
    {
      "@id": "qdb:ChronicleContainer",
      "popularName": "Chronicle (or Heritage Vessel)",
      "agentAcronym": "HMC",
      "stemName": "Hypermedia Container",
      "replacesDeprecated": ["scene bundle", "3D package", "game build"],
      "requiredContainers": [".hmc", "qhmc:OntologicalIndex"]
    },
    {
      "@id": "qdb:QualiaContinuumFramework",
      "popularName": "Continuum Substrate (or Civics Media Commons)",
      "agentAcronym": "QCF",
      "stemName": "Qualia Continuum Framework (10D Physical + 10D Epistemological)",
      "replacesDeprecated": ["3D engine", "virtual space", "cyberspace"],
      "runtimeTarget": "QualiaDB + Webizen + Etalon + Anvil"
    }
  ],
  "layer2_ProductionLifecycleVerbs": [
    {
      "@id": "qprod:Stage1_Discover",
      "stageAcronym": "STAGE-1:DISCOVER",
      "stageName": "Discovery & Investigation",
      "skos:definition": "Site/source investigation, archival retrieval, multi-sensor field captures, clinical/micro-CT/LiDAR scans, and provenance verification."
    },
    {
      "@id": "qprod:Stage2_Specify",
      "stageAcronym": "STAGE-2:SPECIFY",
      "stageName": "Material Processing & Requirements Definition",
      "skos:definition": "Processing raw source materials into normalized .q42 nquins, qctx:*/qjur:* layers, multi-scale meronymic bounds, and SHACL characterization requirements."
    },
    {
      "@id": "qprod:Stage3_Plan",
      "stageAcronym": "STAGE-3:PLAN",
      "stageName": "Production Planning & Synthesis Blueprint",
      "skos:definition": "Authoring qprod:ProductionPlan bill-of-elements, part-whole ecological hierarchies, clean-room attribution bounds, and target Anvil streaming budgets."
    },
    {
      "@id": "qprod:Stage4_Craft",
      "stageAcronym": "STAGE-4:CRAFT",
      "stageName": "Form-Crafting (Morphological Shaping)",
      "replacesDeprecated": ["3D modeling", "mesh sculpting", "polygon retopology"],
      "skos:definition": "Fabricating Tier-0 Reference Master .10d spatial, anatomical, botanical, micro-faunal, and cellular tensors."
    },
    {
      "@id": "qprod:Stage5_Substantiate",
      "stageAcronym": "STAGE-5:SUBSTANTIATE",
      "stageName": "Substantiating (Matter & Wave Calibration)",
      "replacesDeprecated": ["UV unwrapping", "texturing", "material baking"],
      "skos:definition": "Calibrating Tier-0 Master .m64 physical/biochemical properties, .emf electromagnetic/optical profiles, and .qac acoustic resonance."
    },
    {
      "@id": "qprod:Stage6_Actuate",
      "stageAcronym": "STAGE-6:ACTUATE",
      "stageName": "Actuating, Rigging & Narrative Weaving",
      "replacesDeprecated": ["rigging", "keyframe animation", "cutscene scripting"],
      "skos:definition": "Commissioning kinematic/biomechanical rigging regimes, .p64 weights, VibeScript (.vibe) pulse/aura actions, interactions, and CTH (Weave) accounts."
    },
    {
      "@id": "qprod:Stage7_Accept",
      "stageAcronym": "STAGE-7:ACCEPT",
      "stageName": "Characterization & Quality Acceptance Audit",
      "skos:definition": "Formal pass/fail audit against Stage-2 characterization requirements, SHACL/ShEx shapes, and verify-graph equivalence."
    },
    {
      "@id": "qprod:Stage8_Derive",
      "stageAcronym": "STAGE-8:DERIVE",
      "stageName": "Multi-Tier Derivative & LOD Compilation",
      "skos:definition": "Compiling deterministic lower-bandwidth/lower-compute derivative tiers (Tier-1 Focal through Tier-4 Distant Horizon Proxy) traced via prov:wasDerivedFrom to the Tier-0 Reference Master."
    },
    {
      "@id": "qprod:Stage9_SealAndStream",
      "stageAcronym": "STAGE-9:SEAL-STREAM",
      "stageName": "Chronicle Sealing & Adaptive Streaming Packaging",
      "replacesDeprecated": ["game build", "3D scene export"],
      "skos:definition": "Packaging immutable archives, Tier-0 Masters, Tier-1..N derivatives, and the embedded qhmc:OntologicalIndex into a 4 KB-chunk-aligned streamable .hmc Chronicle."
    }
  ]
}
```

