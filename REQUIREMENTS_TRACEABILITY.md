# Helena Requirements Traceability Matrix

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Purpose:** Connect the approved product requirements to implementation tasks and release acceptance. This document prevents features from disappearing between the product specification, architecture and Hermes checklist.

**Authority:** PROJECT_SPECIFICATION.md, FEATURE_LIST.md and CHARACTER_BIBLE.md remain the product source of truth. IMPLEMENTATION_MASTER_PLAN.md and IMPLEMENTATION_CHECKLIST.md define delivery. If a requirement is not represented below, add a traceability row and task before treating it as complete.

## Status and scope rules

- A mapping means the requirement has an implementation path; it does not mean the feature is already implemented.
- All tasks begin Not Started. Verification requires test evidence.
- Features explicitly marked as exploratory in FEATURE_LIST.md remain subject to their recorded product status; this matrix does not silently promote them to confirmed requirements.
- Helena OS is outside Helena Desktop 1.0 and begins only after Desktop 1.0 is stable and separately authorised.
- Familiar-person recognition is an optional gated capability, disabled by default, and cannot proceed without a separate approval and informed consent.
- Screen, camera, microphone, ambient sound, input control, clipboard, filesystem, browser, account and network permissions remain separate.

## 1. FEATURE_LIST.md traceability

| Feature List section / capability | Implementation tasks | Acceptance evidence |
|---|---|---|
| §1 Identity and experience | P3-08..P3-09, P4-06, P6-07..P6-08 | Character Bible behaviour and presentation evaluations; consistent identity across text, voice and hologram |
| §2 Desktop application | P3-01..P3-06, P3-11..P3-14, P5-09..P5-13, P5-17..P5-20, P7-11..P7-12 | Lifecycle, navigation, conversation, settings, notifications, custom layouts, onboarding and recovery tests |
| §3 3D character and persistent desktop presence | P0-05, P3-04, P3-07..P3-10, P4-16, D-051 | Godot prototype; overlay, animation, focus, click-through, multi-monitor, crash isolation and lip-sync tests |
| §4 Listening and interaction | P0-07, P4-15..P4-19, P5-14..P5-16 | Voice, wake-key/word, VAD, turn-taking, interruption, camera and ambient sound permission tests |
| §5 Personality, autonomy and time awareness | P4-06..P4-08, P4-23, P5-09, P5-16..P5-17, P6-05..P6-09 | Conversation/behaviour evaluations, proactive-interruption tests, project continuity and safe autonomy tests |
| §6 AI model and runtime | AGENT_ORCHESTRATION_SPEC.md; P0-06, P2-14, P4-01..P4-08, P4-20..P4-22 | Model benchmark reports, zero-spend enforcement, routing, delegation, fallback and resource tests |
| §7 Privacy, memory and local-first operation | DATA_RETENTION_POLICY.md; P2-03, P2-09, P2-13, P2-15, P2-17, P4-09..P4-14, P5-10, P5-14..P5-17, P7-04, P7-12 | Permission, retention, deletion, external-disclosure, export, backup and restore evidence |
| §8 Operating-system direction | Helena OS is post-1.0; Desktop OS integration: P5-08, P7-06 | Desktop uses standard integration and remains independently installable; no OS respin before separate approval |
| §9 Engineering principles | P1-01..P1-12, P2-01..P2-17, P7-01..P7-13 | CI, modularity, contracts, test coverage, reliability, licence and release evidence |
| §10 Ideas to explore / autonomy and learning | P4-06..P4-08, P6-05..P6-09 | Preserve each idea's product status; implement only where approved and mapped to a bounded task |

### 1.1 Personality, continuity and learning

| Capability | Tasks |
|---|---|
| Independent judgement, disagreement and honest uncertainty | P4-06..P4-08 |
| Curiosity, sharing discoveries and evolving interests | P4-06, P6-05, P6-07 |
| Humour, contextual tone and emotional continuity | P3-09, P4-06, P4-16, P4-23 |
| Memory capture, retention, review and evolving categories | P4-09..P4-14 |
| Memory retrieval, temporal/associative links and supersession | P4-10..P4-13 |
| Independent learning, knowledge map and learning verification | P6-05, P6-07, P6-09 |
| Learning from mistakes and safe self-review | P6-09 |
| Structured problem solving and multi-model critique | P4-06..P4-08 |

### 1.2 AI models, agents, tools and skills

| Capability | Tasks |
|---|---|
| One local central coordinator | P4-01..P4-06 |
| Free/zero-cost online specialist models | P4-03..P4-04, P4-07, P4-20..P4-21 |
| Multi-model collaboration and disagreement resolution | P4-07..P4-08 |
| Tool/skill registry and discovery | P6-03..P6-05 |
| Autonomous tool creation in isolated workspaces | P2-10..P2-12, P6-04, P6-09 |
| Skill learning and Personal Skill Library | P6-05 |
| Persistent agent collaborators and delegation | P4-07, P6-06 |
| Agent reliability, shared context and evaluation | P4-08, P6-06 |
| Strict no-spend model selection and quota enforcement | P4-03..P4-04 |

### 1.3 Desktop and environmental awareness

| Capability | Tasks |
|---|---|
| User-authorised screen observation | P5-01 |
| Semantic application awareness | P5-02 |
| Keyboard/pointer control | P5-03 |
| Clipboard access | P5-04 |
| Camera capture and visible camera permission | P5-14 |
| Pose, hand, face landmarks and coarse presence/gesture context | P5-15 |
| Social introductions; wait for owner introduction | P5-16 |
| Familiar-person recognition | P6-12, gated and disabled by default |
| Speech recognition and voice conversation | P4-15..P4-17 |
| Ambient sound recognition | P4-18 |
| Wake-key and optional local wake-word | P4-19 |
| Environmental memory | P4-13, only for explicitly enabled coarse observations |
| Physical/spatial/environmental estimates | P5-15 and future model-specific tasks; present estimates with uncertainty |
| Sensor pause, revoke and privacy visibility | P2-03, P2-15, P5-10, P5-14..P5-15 |

### 1.4 Communications, integrations and workspace

| Capability | Tasks |
|---|---|
| Separate Helena identity and transparent AI identity | P6-10 |
| User-authorised account/service integrations | P2-09, P6-10, P6-13..P6-14 |
| Website, social and community participation | P6-10, with platform eligibility and explicit send/publish approval |
| Multi-agent delegation and collaborator network | P4-07, P6-06 |
| Integrated terminal | P5-06 |
| Dedicated browser profile and isolated contexts | P5-07 |
| Databases and knowledge infrastructure | P2-07..P2-08, P2-17, P4-09..P4-14 |
| API connectors and integration platform | P4-03, P6-01, P6-10 |
| Plugin marketplace and trust lifecycle | P6-01..P6-05, P6-13..P6-14 |
| Scheduling and task management | P2-08, P5-09, P5-17, P6-07 |
| Notifications and reminders | P5-09 |
| Self-monitoring and diagnostics | P1-08, P2-02, P2-13..P2-15, P5-10 |

### 1.5 Desktop UI, management and reliability

| Capability | Tasks |
|---|---|
| Navigation, command palette and custom workspaces | P3-03, P3-12, P3-14 |
| Unified multimodal conversation | P3-06, P4-15..P4-16 |
| Desktop presence and notification bubbles | P3-04, P5-09 |
| Themes and interface customisation | P3-02, P3-12 |
| Live widgets and extensible widget system | P3-14, P5-12, P6-03 |
| Unified search | P4-10..P4-12, P5-05, P5-11 |
| Security Centre and granular permissions | P2-03, P2-13, P2-15, P5-10 |
| Personalised Home and activity timeline | P3-03, P5-09, P5-12 |
| Single-user model | P3-01..P3-03, P3-13; no guest or multi-profile subsystem |
| Accessibility and usability | P3-05, P3-11 |
| Performance and resource management | P0-02, P2-14, P7-05 |
| Startup, shutdown and session continuity | P2-01..P2-02, P3-01, P7-06 |
| Backup, versioning and disaster recovery | P2-07..P2-08, P2-17, P4-13, P7-04, P7-12 |
| Controlled self-improvement | P2-10, P6-09 |
| Installer and first-time setup | P7-06, P7-11 |
| Documentation and help centre | P7-09 |
| Notification centre and focus modes | P5-09 |
| Multilingual support and localisation | P3-11, P4-15 |
| Update and version management | P7-06..P7-08 |
| Error handling, diagnostics and recovery | P1-08, P2-02, P7-04 |
| Storage, import/export and portability | P2-07, P2-17, P4-09..P4-14, P7-04, P7-12 |
| Extensibility and desktop integration | P5-08, P6-01..P6-05 |

### 1.6 Technical architecture and open-source governance

| Capability | Tasks / decisions |
|---|---|
| Modular layered core | P1-01..P1-05, P2-01..P2-16 |
| AI model orchestration | P4-01..P4-08 |
| Hybrid memory engine | P4-09..P4-14 |
| Hierarchical agent architecture | P4-06..P4-08, P6-06 |
| Hybrid tool execution and sandboxing | P2-03..P2-12, P5-05..P5-07, P6-01..P6-04 |
| Copyleft and licence compliance | LICENSING_POLICY.md; D-025, D-051, P1-07, P0-10, P7-07, P7-13 |
| Community contribution model | P1-06, P7-09 |
| Plugin/extension architecture and trust | D-023, D-033, P6-01..P6-05 |
| Stable and Experimental channels | D-007, P7-06..P7-10 |
| Testing and quality assurance | P1-06..P1-08, P7-01..P7-05 |
| Windows deployment and runtime | P0-02..P0-03, P7-06..P7-08 |
| Hardware acceleration and resource adaptation | P0-02, P0-06, P2-14, P4-01..P4-02, P7-05 |
| Local model management | P4-01..P4-02 |
| Voice and speech system | P4-15..P4-19 |
| Holographic rendering | P0-05, P3-07..P3-10 |
| Networking and communication | P1-04..P1-05, P2-05..P2-06, P4-03, P6-01, P6-10 |
| Security and privacy | THREAT_MODEL.md T-01..T-20; PERMISSION_CATALOG.md; P2-03, P2-09..P2-17, P4-04, P5-01..P5-17, P6-01..P6-15, P7-03 |
| Reliability and fault tolerance | P2-01..P2-17, P7-04 |

## 2. PROJECT_SPECIFICATION.md traceability

| Project Specification section | Implementation mapping |
|---|---|
| §§1–3 Vision, identity and delivery scope | All phases; Desktop 1.0 gates G0–G7 |
| §4 Desktop application requirements | P3-01..P3-06, P3-11..P3-14, P5-09..P5-13, P5-17, P7-11..P7-12 |
| §5 Avatar and desktop presence | P0-05, P3-04, P3-07..P3-10, P4-16 |
| §6 Listening, wake and conversation | P4-15..P4-19, P5-14..P5-16 |
| §7 AI model and runtime management | P0-06, P2-14, P4-01..P4-08 |
| §8 Privacy, security and offline behaviour | P2-03, P2-09..P2-15, P4-04, P5-10, P7-03 |
| §9 Memory and Obsidian direction | P4-09..P4-14 |
| §10 Skill acquisition and continuous learning | P6-05, P6-09 |
| §11 Sharing discoveries, proactivity and self-directed projects | P4-06, P5-09, P6-07..P6-09 |
| §12 Architecture guidance | P1-01..P1-12, P2-01..P2-16 |
| §13 Reliability, performance and user experience | P2-01..P2-16, P3-05, P7-04..P7-05 |
| §14 Testing and acceptance | P1-06..P1-08, P7-01..P7-05 |
| §15 Suggested implementation roadmap | Superseded by IMPLEMENTATION_MASTER_PLAN.md |
| §16 Open decisions | Current status is DECISIONS_AND_ADRS.md D-001 through D-054 |
| §17 Coding-agent instructions | Superseded by HERMES_INSTRUCTIONS.md |
| §18 Definition of success | Gate G7 and owner 1.0 acceptance |

## 3. CHARACTER_BIBLE.md traceability

| Character Bible section | Implementation mapping |
|---|---|
| §1 Core identity | P4-06, P4-23, P6-07..P6-08 |
| §2 Visual identity and astral form | P3-08 |
| §3 Desktop presence and physicality | P3-04, P3-07..P3-09 |
| §4 Interaction reactions | P3-09, P4-16 |
| §5 Temperament and conversational style | P4-06, P4-23, P3-09 |
| §5.1 Speaking animation and gesture | P3-09, P4-16 |
| §5.2 Contextual idle behaviour | P3-09 |
| §5.3 Voice identity and delivery | P4-16 |
| §6 Evolving interests, preferences and goals | P6-07..P6-08 |
| §7 Emotional expression and continuity | P3-09, P4-06, P4-16, P4-23 |
| §8 Humour, playfulness and spontaneity | P4-06 |
| §9 Opinions and disagreement | P4-06..P4-08 |
| §10 Relationship with user's world | P4-09..P4-14, P6-07 |
| §11 Supportive behaviour | P4-06 |
| §12 Independent activity and proactivity | P5-09, P6-07..P6-09 |
| §13 Temporal awareness | P4-09..P4-13, P5-09 |
| §14 Memory and privacy | P2-03, P4-09..P4-14, P5-10 |
| §15 Stable principles and boundaries | P2-03, P5-10, P6-03..P6-04, P6-13..P6-14 |
| §16 Still to decide / validate | Creative/character details remain governed by the Character Bible; they do not authorise stack changes |

## 4. Unmapped-requirement rule

Before closing any milestone:
1. Review the relevant product sections and all child headings.
2. Confirm each requirement maps to one or more task IDs above.
3. Add a task if an implementation or test path is missing.
4. Add a test case and acceptance evidence for every externally observable requirement.
5. Mark intentional post-1.0 or consent-gated capabilities explicitly; never silently omit them.
6. Update this matrix when task IDs or feature scope changes.

**Release condition:** P7-01 must verify this matrix against the current FEATURE_LIST.md, PROJECT_SPECIFICATION.md and CHARACTER_BIBLE.md. Any unmapped 1.0 requirement blocks G7 unless the owner explicitly approves a documented exception.


## 5. Explicitly deferred or gated capabilities

The following items remain in the exploratory portion of FEATURE_LIST.md and are not silently promoted into Desktop 1.0:

| Capability | 1.0 treatment | Reason / future gate |
|---|---|---|
| Familiar-person visual recognition | Disabled; P6-12 is a gate only | Requires separate owner approval, informed consent from each enrolled person, local-only design and privacy review |
| Familiar-speaker identification | Disabled by default; not part of 1.0 | Requires separate biometric/privacy review, consent and a reliable technical basis |
| Room-scale 3D mapping and persistent spatial tracking | Deferred | Camera landmark pipeline is not a validated room-mapping system; avoid implying spatial precision |
| Continuous physical-activity recognition | Deferred | Not needed for core companion experience; requires proportionate sensing and separate evaluation |
| Ambient-light estimation and automatic environmental adaptation | Exploratory | No guaranteed ambient-light sensor; do not infer lighting from unrelated camera access without a separate design |
| Helena-owned external email/social accounts and public profile | Deferred | Requires provider-specific age/audience terms, transparent AI identity, owner approval and external-action safeguards |
| Autonomous social-media/community posting or messaging | Not autonomous in 1.0 | Read/research may be considered through approved APIs; all outward communication requires point-of-action approval |
| Unlisted account connectors | Disabled until individually reviewed | D-043 provider manifest, D-045 OAuth path, official API, age/audience/region and privacy review required |
| Calendar sync | Optional future connector | P5-17 local reminders work independently; calendar access requires separate connector approval and scopes |
| FreeLLMAPI runtime routing | Candidate only; P4-21 feasibility spike | Rust must know and approve the actual upstream before dispatch and every fallback; no Premium or paid route |

## 6. New decision and task coverage

- D-043 / P4-20: provider eligibility, application-audience, privacy and zero-spend manifest.
- D-044 / P4-21: FreeLLMAPI feasibility only; not a production dependency.
- D-045 / P6-13..P6-14: OAuth/OIDC account connector lifecycle with separate capability grants.
- P2-17 / P7-12: encrypted backup/restore and portable import/export.
- P3-13..P3-14: system tray lifecycle and extensible widget host.
- P4-22: local coordinator model benchmark; P4-23: personality/behaviour runtime and Character Bible evaluation.
- P5-17: time-zone-aware local scheduling and reminders.

### 6.1 Architecture, foundation and gate task coverage
The following tasks implement or verify cross-cutting requirements and are mapped here explicitly so that no checklist task is orphaned.

| Task IDs | Requirement coverage |
|---|---|
| P0-01, P0-11..P0-12, P6-11 | Repository preservation, factual readiness evidence and owner-controlled phase gates, including the autonomy/plugin adversarial review; project governance and safe implementation handoff |
| P0-04, P1-03 | Qt/GTK comparison prototype and selected Qt application skeleton; desktop-shell and accessibility requirements |
| P0-08, P2-04, P2-11, P6-02 | Desktop API/sandbox preflight, capability manifests, Landlock/seccomp and Wasmtime host; permission boundaries and plugin isolation |
| P0-09, P4-11 | SQLite/FTS5/WAL/backup preflight and embedding pipeline; local memory persistence, search and recovery |
| P1-02, P1-10 | Reproducible Python worker workspace and developer environment; maintainability and contributor onboarding |
| P1-09 | Windows per-user LocalAppData/RoamingAppData separation; local-first privacy and user-controlled data portability |
| P1-11, P4-05 | Versioned health contracts and bounded Python AI worker service; fault isolation and service reliability |
| P7-02 | Full regression and end-to-end verification across core, UI, renderer, AI, memory, voice, tools and integrations |

### 6.2 New architecture decision coverage
- D-046 / P4-01, P4-22: llama.cpp local inference process boundary, resource policy and target-machine coordinator-model benchmark.
- D-047 / P0-04, P3-07..P3-10: Godot Mobile renderer starting profile, Compatibility fallback and target compositor/resource validation.
- D-048 / P4-09..P4-13: Markdown canonical memory, SQLite FTS5/BM25, exact local vector ranking, RRF and rebuild/deletion correctness.
- D-049 / P4-15..P4-16: sherpa-onnx speech stack, multilingual Kokoro TTS benchmark, ASR/VAD and voice asset licensing.



### D-050 backup and portability traceability
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| Consistent SQLite snapshots | D-050, P2-17 | WAL/active-write/interruption tests; integrity checks; incomplete snapshots discarded |
| Age-format encrypted backups | D-026, D-050, P2-17 | Independent interoperability, key-recovery, corrupted-archive and no-plaintext-fallback tests |
| Restore preview and rollback | P2-17 | Staged restore, schema/integrity validation and recovery to prior state |
| Portable memory/config export | P7-12 | Markdown/JSON round trip, stable IDs/provenance, credentials excluded |


### D-051 character and creative-asset provenance
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| Original astral character design and 3D assets | D-051, P3-08 | Asset manifest records creator, source, hash, licence, attribution and redistribution rights |
| Original synthetic voice and licensed speech assets | D-051, D-049, P0-07, P4-15..P4-16 | No cloned voice; each model/voice pack independently reviewed |
| Public-release brand/IP clearance | D-051, P7-07, P7-13 | Written rights/provenance checklist; unresolved rights block Stable release |


### D-052 TypeScript UI plugin traceability
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| TypeScript UI worker runtime | D-052, P6-15 | Node.js LTS worker sandbox, bounded stdio protocol and no ambient authority |
| Declarative UI rendering | PLUGIN_SYSTEM_SPEC.md, P6-15 | Host validates tree and renders allowlisted Qt Quick components only |
| Plugin action requests | P2-03, P6-15 | Rust re-authorises each action; worker cannot grant capabilities |


### D-053 weather/world-clock traceability
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| Local world clock | D-053, P5-18 | IANA timezone tests; no network or location permission |
| Weather widget | D-053, P5-18, weather.forecast.read | Manual city only; Open-Meteo non-commercial terms/rate limits; CC BY attribution; cache/offline tests; no GPS |


### D-054 local media controls traceability
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| Local player discovery and metadata | D-054, P5-19, media.metadata.read | MPRIS 2.2 only; per-player opt-in; no external metadata disclosure |
| Basic playback control | D-054, P5-19, media.playback.control | Play/Pause/Next/Previous/optional seek; no OpenUri/Quit/playlist modification |


### Quick-notes widget traceability
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| Local quick-note capture and editing | P5-20, notes.quick.read.write | Local-only storage, explicit expiry/delete, no silent memory promotion |
| Promote a note into long-term memory | P4-09/P4-13/P5-20 | Explicit user action, provenance and sensitivity metadata |


### Unified search traceability
| Capability | Decision/task mapping | Acceptance evidence |
|---|---|---|
| Cross-source search | P6-16, P4-10, P4-12, P5-05, P6-05, P6-08 | Permission-filtered results across authorised sources with provenance and source links |

## Windows platform traceability

The product requirement mappings remain valid; platform acceptance evidence for Desktop 1.0 must be produced on Windows 11 x64. Map former Linux deployment tasks to the Windows build, IPC, UIA/capture, WASAPI, camera, sandbox, credential, filesystem, media, installer and update gates in PLATFORM_WINDOWS.md. Do not mark a requirement verified using only CachyOS/Linux evidence.
