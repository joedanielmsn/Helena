# Helena Implementation Master Plan

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Status:** Execution-ready plan. Product and architecture planning is performed in the Helena planning conversation; Hermes is the implementation executor.  
**Target:** Feature-rich Helena Desktop 1.0 on Windows 11 x64. Linux is a possible later port; the former CachyOS-based Helena OS direction is deferred.  
**Start condition:** Hermes must not begin implementation until the owner explicitly authorises the build. Once authorised, Hermes starts with Phase 0 preflight and validation—not architecture planning.

## 1. Authority and source of truth

Read and follow these files in order:
1. PROJECT_SPECIFICATION.md — approved product and engineering requirements.
2. FEATURE_LIST.md — full feature inventory and intended 1.0 baseline.
3. CHARACTER_BIBLE.md — Helena's identity, behaviour and visual direction.
4. TECHNICAL_ARCHITECTURE.md — selected stack, component boundaries and validation gates.
5. DECISIONS_AND_ADRS.md — selected decisions D-001 through D-054 and their status.
6. REQUIREMENTS_TRACEABILITY.md — feature-to-task mapping and release coverage.
7. THREAT_MODEL.md — security/privacy assets, trust boundaries, threat scenarios and required controls.
8. PERMISSION_CATALOG.md — exact capabilities, scopes, risk levels, defaults and confirmation rules.
9. PLUGIN_SYSTEM_SPEC.md — plugin runtimes, manifest, lifecycle, sandbox, trust and SDK requirements.
10. DATA_RETENTION_POLICY.md — defaults for conversation history, memory, sensors, logs, backups and deletion propagation.
11. AGENT_ORCHESTRATION_SPEC.md — coordinator authority, worker routing, privacy, evidence, delegation and recovery.
12. LICENSING_POLICY.md — code, documentation, dependency, model, asset and contributor licensing rules.
13. IMPLEMENTATION_CHECKLIST.md — task IDs, dependencies and acceptance summaries.
14. CODING_STANDARDS.md — mandatory engineering rules.
15. TESTING_STRATEGY.md — required verification.

Product requirements are not optional suggestions. Do not reduce the approved feature baseline, replace features with placeholders, or reinterpret Helena as a generic chatbot. If documents conflict, stop the affected task and report the exact conflict; do not guess.

## 2. Non-negotiable architecture

- Rust + Tokio is the trusted local core and sole policy authority.
- CPython 3.14 GIL-enabled workers use uv, asyncio, grpc.aio and Pydantic 2.x.
- Backend contracts use proto3 Protobuf and gRPC: Tonic on Rust, grpcio in Python, private UDS on Linux. Buf governs schemas and breaking changes.
- Qt 6.12.x with a thin C++17 host and Qt Quick/QML is the selected desktop-shell direction. The GTK4 challenger and target-machine prototype are validation gates, not permission to redesign.
- Godot 4 is the selected separate-process holographic renderer direction; GDScript is the default renderer language.
- Qt ↔ Rust uses QLocalSocket + JSON-RPC 2.0. Godot ↔ Rust uses authenticated loopback WebSocket + JSON-RPC 2.0.
- llama.cpp/llama-server with GGUF is the selected initial local inference engine (D-046). Rust supervises it and remains the only policy gateway; the inference subprocess has no credentials or direct tool authority, binds loopback only, and has no production web UI. Begin at 4K context/one generation with adaptive partial GPU offload and CPU fallback. Granite 4.2 3B Q4_K_M is the primary benchmark candidate; Qwen3.5 2B is the smaller comparison candidate. No production model is locked until the target-laptop evaluation passes.
- Rust owns the Model Gateway, provider routing, credentials access and fail-closed zero-spend enforcement.
- Account connectors use OAuth Authorization Code + PKCE S256 through the system browser and a one-time loopback callback; OIDC is used only when identity verification is required. Tokens stay in the OS keyring, scopes are minimal and revocable, and read/write/send/publish capabilities are distinct. Every connector must pass D-043 provider eligibility review. No embedded login, password collection, browser-cookie import, autonomous external account creation or unconfirmed messaging/publishing. Each remote provider/model requires a dated, source-linked review of account age, application audience, region, model terms, pricing/charge triggers, quotas, retention and training use. Unknown, stale or incompatible terms block requests before network transmission. FreeLLMAPI is an optional candidate upstream router behind this gateway, not a policy authority or guaranteed quota; P4-21 must pass its security and eligibility feasibility review before runtime use. No age-check workaround, paid fallback, auto-recharge or billing activation. Private memory and sensor data remain local-only by default.
- Markdown is canonical memory; SQLx 0.9.x + bundled SQLite/FTS5 stores derived indexes and metadata. fastembed-rs + MIT-licensed multilingual-e5-small produces normalised 384-dimension vectors (passage/query prefixes, chunks below the 512-token limit). Store float32 vectors in SQLite and use exact in-process cosine ranking plus FTS5/BM25 combined by Reciprocal Rank Fusion. Indexes/embeddings are derived and rebuildable; no vector extension or separate vector DB in 1.0 unless measured evidence justifies it.
- Apalis SQLite + SQLx provides durable jobs, scheduling and reminders. Helena's Rust core retains task graph, policy and result authority. A separate backup/restore service produces consistent, integrity-checked age-encrypted archives and documented portable exports.
- sherpa-onnx is the speech toolkit; CPAL 0.18.x is audio I/O. Benchmark streaming Zipformer English ASR, multilingual Whisper fallback, Silero VAD, Kokoro multilingual v1.0 TTS (English v0.19 comparison) and Matcha alternative. Exact voice packs/phonemiser assets require independent licence review; voice selection is owner-controlled.
- Wasmtime/WASM is preferred for portable third-party plugins. Native/Python workers use Bubblewrap, Landlock and reviewed seccomp profiles where supported. Fail closed if required isolation cannot be established.
- External tools use the official Rust rmcp MCP client. MCP is not an internal IPC protocol or permission system.
- Linux desktop awareness uses XDG ScreenCast/RemoteDesktop portals, PipeWire/EIS, AT-SPI and cap-std.
- Browser automation uses Playwright Python with a dedicated Helena Chromium profile. Terminal execution uses explicit executable/argv through Tokio, Bubblewrap and cap-std.
- Credentials use Secret Service through the Rust keyring abstraction. Backups containing private data use age-format encryption with recovery material kept separately.
- A Windows installer is the primary 1.0 distribution. Updates are verified, user-visible and recoverable; Linux package formats are deferred.
- Diagnostics use Rust tracing and Python structlog. CI uses cargo-deny, pip-audit, Buf checks, lockfile verification, tests, SBOM and release attestations.
- Project code direction is GPL-3.0-or-later; project documentation CC BY-SA 4.0; all third-party models/assets/voices have independent licences and provenance.

Do not add a new language, framework, database, IPC protocol, model framework, vector database, service broker or package manager without an ADR proposal and owner approval.

## 3. Delivery principles

- Build a coherent, integrated, reliable Desktop 1.0—not disconnected demos or UI placeholders.
- Keep the core usable when optional workers, models, browser, voice, network or renderer fail.
- Permissions are enforced outside models, agents, plugins and UI code.
- Deny by default when scope, identity or approval is unclear.
- Local-first; external workers receive only task-specific, minimised, authorised context.
- No paid APIs, subscriptions, purchases or chargeable actions without explicit owner approval. Unknown pricing is blocked.
- No silent system-wide package installs, sudo, protected OS modifications or security weakening.
- No automatic sending, posting, publishing, purchasing or consequential external submission.
- Microphone, camera, screen, clipboard, filesystem, browser, input control and network permissions are separate, visible and revocable.
- No raw microphone/camera/screen capture retention by default.
- Preserve user data, existing repository work and rollback points.
- Never commit secrets, credentials, private memories, user files, browser profiles, model weights or private exports.
- Keep owner foreground work responsive; background tasks are bounded and pausable.
- Distinguish attempted, completed-and-verified, failed and unverified work. Never claim success without evidence.

## 4. Task contract

Every implementation task must include:
- Task ID and title.
- Objective and linked requirement IDs/sections.
- Dependencies and prerequisite gate.
- Allowed files/directories and explicitly forbidden areas.
- Step-by-step implementation scope.
- Expected outputs and interfaces.
- Unit, integration, security/privacy and performance tests as relevant.
- Measurable acceptance criteria.
- Evidence required for review.
- Non-goals and architecture constraints.
- Owner approval requirements.
- Rollback/recovery procedure.

Task states: Not Started, In Progress, Blocked, In Review, Verified. A commit or agent assertion is not verification. Only mark Verified after all acceptance criteria and evidence are checked.

## 5. Parallel workstreams

Use bounded parallelism only after shared contracts are fixed. At most three independent workstreams should run concurrently on the target laptop; do not run GPU-heavy model, renderer and voice benchmarks simultaneously.

Suggested workstreams:
- WS-A Core/security/data: Rust runtime, permissions, IPC, database, task queue, credentials and sandbox.
- WS-B Desktop UI: Qt/QML shell, design system, panels and accessibility.
- WS-C Hologram: Godot process, character rig, animation and renderer bridge.
- WS-D Intelligence/memory/voice: llama.cpp, Model Gateway, Python workers, memory, embeddings and audio.
- WS-E Desktop tools/integrations: portals, AT-SPI, files, terminal, browser and MCP.
- WS-F QA/release: CI, testing, licensing, packaging, SBOM and release evidence.

Rules:
- Each task has one accountable lead and one writer per shared file/schema/migration.
- Use short-lived task branches/worktrees; main remains buildable.
- Parallel tasks must have fixed interfaces and disjoint write scopes.
- Do not allow two agents to edit the same schema, migration, lockfile, architecture document or shared component simultaneously.
- Integrate in dependency order; run contract and regression tests after each merge.
- Review every delegated worker's output as untrusted.

## 6. Delivery phases

### Phase 0 — Execution preflight and selected-stack validation

This is a predetermined verification phase, not an architecture-planning phase. Hermes must not independently select replacements.

Tasks:
- Inventory repository state, branches, uncommitted changes and existing work. Preserve all existing work.
- Capture exact Windows 11 build, desktop/window-manager and display session, CPU model, GPU/VRAM, driver, CUDA/Vulkan availability, RAM, storage/free space, MSVC/Rust/Qt/Godot/Python versions, audio devices, UIA/capture capabilities and Windows credential-vault availability.
- Verify the pinned toolchain and selected dependencies are installable in isolated environments. Do not install system-wide dependencies without approval.
- Run the Qt 6.12.x Windows prototype; record transparency, window behavior, accessibility, multi-monitor/DPI, GPU/CPU/RAM and DWM results. GTK4 is not a Desktop 1.0 dependency.
- Run the Godot 4 Windows transparent overlay prototype and record alpha compositing, always-on-top, click-through, DPI, multi-monitor, crash recovery and resource evidence.
- Benchmark Granite/Qwen only after the owner approves the model downloads. Do not download weights automatically.
- Benchmark voice models only after the owner selects/approves the model packs; audit all model archive licences.
- Verify Bubblewrap, user namespaces, Landlock, seccomp profiles, XDG portals, EIS and AT-SPI. If required sandboxing cannot be established, refuse untrusted execution.
- Smoke-test SQLx/SQLite FTS5, Apalis SQLite migrations, WAL backup/restore and crash recovery.
- Produce a preflight report with exact versions, commands, logs, measurements, pass/fail results and blockers.

**Gate G0:** All selected dependencies are feasible on the target or a specific blocker is documented. Qt/Godot prototypes meet their critical requirements or a failed criterion is presented for owner review. No architecture substitutions are made by Hermes. The owner/ChatGPT resolves material blockers before affected implementation proceeds.

### Phase 1 — Engineering foundation

Deliver:
- Rust Cargo workspace and crate boundaries.
- Python uv workspace, pyproject.toml and uv.lock.
- Qt/CMake project skeleton and QML module structure.
- Shared Protobuf schemas, Buf configuration, Rust/Python code generation.
- CI for formatting, linting, type checks, builds, unit tests, schema compatibility, dependency audits and generated-code freshness.
- Structured diagnostics, correlation IDs, redaction and log rotation.
- XDG data/config/state/cache paths and configuration schema.
- Development scripts and contributor setup.
- Buildable empty application skeleton with health reporting.

**Gate G1:** Clean checkout builds reproducibly; CI passes; generated contracts match; no secrets or private data are present; app starts and shuts down cleanly.

### Phase 2 — Core runtime, permissions and persistence

Deliver:
- Rust/Tokio application supervisor and component lifecycle.
- Health monitoring, restart limits, cancellation, deadlines and graceful shutdown.
- Central permission engine, capability taxonomy, grant/revoke/expiry and approval records.
- Protobuf/gRPC UDS backend and Qt JSON-RPC gateway.
- SQLx SQLite databases, migrations, WAL, FTS5 smoke tests and consistent backup handling.
- Apalis SQLite durable job queue, retries, idempotency and recovery.
- Secret Service credential vault with no plaintext fallback.
- Bubblewrap worker launcher, Landlock/seccomp defence-in-depth, fail-closed checks.
- cap-std scoped filesystem capabilities.
- Structured security audit events and emergency pause.
- sysinfo/NVML telemetry and Rust resource scheduler.

**Gate G2:** Permission tests pass; no untrusted worker runs unsandboxed; credentials have no plaintext fallback; crash/restart, encrypted backup/restore and database recovery work; core remains responsive under resource pressure.

### Phase 3 — Desktop shell and hologram

Deliver:
- Qt/QML application host, design tokens, reusable components and accessible navigation.
- Main Home, conversation, settings, notification and extensible panel/widget host framework.
- System-tray lifecycle, close-to-hide, explicit exit and startup/shutdown controls.
- Floating/expanded hologram window integration and desktop lifecycle.
- Qt-to-Rust bridge with versioned JSON-RPC, validation and reconnect/snapshot recovery.
- Godot renderer process, scene, rig, animation-state API and Rust supervision.
- Renderer-to-Rust authenticated loopback bridge and reconnect.
- Reduced-motion, keyboard navigation, scaling, contrast and screen-reader support.
- Localisation framework, locale selection and translation extraction.
- Keyboard-first command palette and persisted custom panel/workspace layouts.
- Permission-filtered unified search is completed in Phase 6 after all source adapters exist.

**Gate G3:** Main shell, system tray, widget host and renderer run independently; renderer crash does not crash core/conversation; reconnect and window behaviour pass; UI has no placeholder-only critical flows.

### Phase 4 — Intelligence, memory and voice

Deliver:
- llama.cpp/llama-server supervision, model catalogue, version/hash/licence tracking and resource-aware load/unload.
- Rust Model Gateway, provider registry, capability metadata, dated eligibility/data-use manifests, zero-spend checks, quota accounting and privacy firewall. The current compliant remote-provider allowlist is empty; Gemini API, Groq Cloud and OpenRouter are disabled for this project configuration pending compatible terms.
- Python worker services with bounded gRPC jobs and validated outputs.
- Local coordinator loop, task decomposition, delegation, result evaluation and synthesis.
- Personality/behaviour runtime and Character Bible evaluation suite.
- Markdown canonical memory records and lifecycle rules.
- SQLite metadata/FTS5/BM25 index and hybrid retrieval.
- fastembed-rs multilingual-e5-small embedding pipeline, versioned chunking and deletion propagation.
- Memory review, correction, supersession, retention, export and delete.
- CPAL audio input/output, sherpa-onnx VAD/ASR/TTS workers, turn-taking, interruption and playback cancellation.
- User-selectable voice profile and lip-sync/animation state integration.
- Separate opt-in ambient sound classification using YAMNet ONNX/ONNX Runtime CPU.
- Configurable wake-key and optional local wake-word activation with visible listening state.

**Gate G4:** Coordinator and personality/behaviour runtime cannot override permissions or spending policy; Character Bible evaluations and memory retrieval meet curated quality sets; memory deletion propagates to derived indexes; voice meets measured latency/quality targets; no raw audio retained by default.

### Phase 5 — Daily desktop operation

Deliver:
- XDG ScreenCast/PipeWire capture with visible session state and revocation.
- XDG Camera portal + PipeWire camera capture with separate permission and visible indicator.
- MediaPipe Holistic local landmarks for coarse person presence, posture and gestures; no identity inference by default.
- Social introduction flow: wait for owner introduction; no autonomous guest identification or greeting.
- AT-SPI semantic UI access and XDG RemoteDesktop/EIS input control.
- Separate clipboard capability.
- Scoped file operations using cap-std.
- Terminal execution through explicit executable/argv, Bubblewrap and task workspaces.
- Playwright Chromium dedicated browser profile, ephemeral contexts, safe downloads and confirmation gates.
- Window/application integration through standard APIs and a replaceable KDE adapter where needed.
- Unified conversation history/search, notifications/reminders and task status.
- Home/dashboard, system/resource monitor, project progress and activity timeline.
- Local time-zone-aware scheduling/reminders, local world clock and optional manual-city weather widget.
- Per-player MPRIS media controls and local Quick Notes widget with explicit memory promotion.
- Security Centre, permission manager, privacy dashboard, audit viewer and emergency pause.

**Gate G5:** Screen/input/clipboard/files/browser/terminal permissions remain separate and revocable; no hidden capture; browser profile is isolated; reminders survive restart and respect time zones/DND; no model-generated shell injection; all consequential external actions require confirmation.

### Phase 6 — Autonomy, integrations and extensions

Deliver:
- MCP client for external tool servers, capability mapping and server trust UI.
- Wasmtime/WASM plugin runtime and versioned capability host API.
- Native/Python plugin worker isolation and manifests.
- Plugin discovery, install/enable/grant/update/revoke/quarantine lifecycle.
- Isolated Node.js 26 LTS TypeScript UI plugin worker with declarative UI output.
- Unified search across authorised conversations, memory, projects, Knowledge, files, research, skills and Astral Studio.
- Agent registry, task delegation, reliability history and shared-context minimisation.
- Personal Projects Dashboard and long-running task management.
- Astral Studio for original creative work with provenance/versioning and private-by-default storage.
- Controlled autonomous learning/experiments in isolated workspaces with tests and rollback.
- Approved account/service connectors and communication integrations with scoped credentials and explicit send/publish approval.
- Optional familiar-person recognition remains disabled until a separate ADR, informed consent and privacy review are approved.

**Gate G6:** Plugin and agent isolation passes adversarial tests; no plugin can grant itself permissions, access secrets or change spend policy; autonomous changes remain isolated and reversible; external communication is transparent and approved.

### Phase 7 — Helena Desktop 1.0 release

Deliver:
- Full requirement-to-test traceability and end-to-end regression.
- Security, privacy, dependency, plugin and threat-model review against every T-01..T-20 scenario in THREAT_MODEL.md.
- Long-run, crash, recovery, backup/restore and migration tests.
- Target-laptop performance, thermal, battery, CPU/RAM/VRAM and responsiveness report.
- PKGBUILD, clean install/uninstall, upgrade/downgrade/rollback.
- SBOM, licence notices, model/asset provenance and GitHub artifact attestations per LICENSING_POLICY.md.
- Public-release project-name/brand and character/voice IP review; unresolved rights block Stable.
- Offline/degraded-mode verification.
- First-run installer/setup wizard for compatibility, components, model/voice selection, permissions and self-test.
- User guide, troubleshooting, developer docs and release notes.
- Stable and Experimental channel process.

**Gate G7:** Every 1.0 requirement is implemented or has an owner-approved documented exception; import/export and encrypted backup/restore pass; all critical tests pass; no unresolved critical security/privacy/licence/IP issue; all shipped character/voice assets have documented rights and provenance; project name/brand and character IP review complete; install/upgrade/rollback verified; owner signs off.

## 6A. Product-completeness requirements added during traceability review

The following explicit tasks close gaps found between the feature inventory and the implementation checklist:
- P2-17: consistent encrypted backup/restore, integrity checks and granular restore.
- P3-13: system-tray lifecycle, close-to-hide and explicit exit confirmation.
- P3-14: safe built-in widget host with versioned capability declarations.
- P4-23: coherent personality/behaviour runtime evaluated against CHARACTER_BIBLE.md.
- P5-17: local time-zone-aware scheduling and reminders, independent of calendar sync.
- P7-12: documented portable import/export with secrets excluded by default.
- P7-13: public-release IP/brand review and complete character/voice asset provenance.
- P6-15: isolated Node.js TypeScript UI plugin worker with declarative UI output.

These are part of the Desktop 1.0 scope. Physical-room mapping, continuous activity recognition, familiar-person/speaker identification and public social identity remain separately gated or deferred as recorded in REQUIREMENTS_TRACEABILITY.md.

## 7. Owner approval boundaries

Stop and request approval before:
- Any spending, paid API, subscription, purchase or chargeable operation.
- System-wide package installation/removal, sudo, protected OS modification or security-control change.
- Destructive/irreversible data operations or migrations without tested rollback.
- Changing selected architecture, trust boundaries, permission model, data formats or retention policy.
- Sending private owner data to an external model/service/agent.
- Connecting personal accounts or sending messages, posting, publishing or submitting consequential forms.
- Enabling persistent microphone, camera, screen or input-control sessions.
- Installing or activating third-party plugins or granting new sensitive capabilities.
- Any operation whose scope or permission is unclear.

Routine operations may use previously granted narrow capabilities without prompting every time. Grants must be visible, scoped, revocable and rechecked at execution time.

## 8. Reporting and evidence

For each task batch report:
- Task IDs, status and objective.
- Branch/worktree and commits.
- Files changed.
- Commands/actions performed.
- Exact build/lint/type/security/test results.
- Acceptance evidence and measurements.
- Resource impact.
- Licence/privacy/security findings.
- Deviations, assumptions and blockers.
- Rollback point.
- Next bounded tasks.

Do not mark tasks Verified without acceptance evidence. Do not invent test results or benchmarks. If a test cannot run, mark it Blocked/Unverified and state why.

## 9. Helena OS

Helena OS is explicitly outside Desktop 1.0. Do not start distribution respins, custom installers, kernel modifications or OS-level replacement work until Desktop 1.0 is stable and the owner authorises the separate Helena OS project.

## 10. Owner and ChatGPT collaboration

The owner may pause implementation and ask ChatGPT for research, architecture review, debugging or bounded code review. Hermes must provide the exact task ID, relevant files, branch/commit, failing commands and minimal context. Do not share secrets/private owner data. Avoid concurrent edits to the same files; the owner coordinates one writer per shared file. ChatGPT suggestions are reviewed and tested like any other contribution; they do not automatically change an ADR. The owner remains the decision-maker for material changes.
## Confirmed camera and environmental awareness direction
For Linux camera capture, use XDG Camera portal + PipeWire Rust bindings; do not bypass portal consent through direct V4L2. Use MediaPipe Tasks in CPython 3.14 for local pose/hand/face landmarks and coarse presence/posture/gesture context, with bounded frame rate/resolution and no raw-frame retention by default. No identity recognition or stranger profiling by default. Familiar-person recognition is disabled until a separate explicit consent/privacy gate is approved.

For ambient sound events, benchmark a provenance-verified YAMNet ONNX model through ONNX Runtime CPU. It is separate from speech ASR and has its own opt-in microphone permission. Store only coarse labels/timestamps when environmental memory is enabled; discard raw audio. Treat classifier outputs as uncertain, never as authority for consequential actions. Audit model and class-map licences separately.


## Original character and asset release rule
Helena's broad astral aesthetic may be inspired by the supplied ARK Helena reference, but all public-release art, 3D models, textures, rigs, animation, written material and voice assets must be original or explicitly licensed for redistribution. Do not extract, trace, bundle or closely reproduce game assets, dialogue, music, logos or voice recordings; do not clone/closely imitate the original voice actor. P3-08 and P7-07 record asset provenance; P7-13 completes the public-release IP/brand review. Any unresolved rights issue blocks Stable 1.0.

## Windows-first migration override

The initial implementation target is Windows 11 x64. PLATFORM_WINDOWS.md defines the authoritative platform stack, native APIs, development environment, packaging, sandboxing, IPC and release gates. This override replaces Linux-first assumptions in earlier phases. The implementation sequence and feature scope remain intact.

Phase 0 must now verify the Windows toolchain, Qt/Godot prototypes, Rust/Python IPC, Windows desktop integrations, sandbox feasibility, credentials and installer. No CachyOS/Arch package build is part of Desktop 1.0.
