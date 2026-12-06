# Helena Implementation Master Plan

**Status:** Initial baseline; audit and validation required.  
**Target:** Feature-rich Helena Desktop 1.0 on CachyOS/Linux. Helena OS is a later project.

## Authority
Read this with PROJECT_SPECIFICATION.md, FEATURE_LIST.md and CHARACTER_BIBLE.md. Those are the approved product requirements. This plan sequences delivery; it does not override them. Resolve conflicts with the owner. Unapproved technical choices remain proposals.

## Delivery principles
- Build a coherent, integrated, tested 1.0, not disconnected demos or UI placeholders.
- Deliver incrementally with a continuously buildable application where practical.
- Keep the local central coordinator as orchestration authority; online agents are specialist workers.
- Enforce permissions, privacy and security outside model authority.
- Local-first; task-specific, minimised, authorised external disclosure only.
- Zero spending/chargeable use without explicit owner approval.
- Owner approves major architecture, consequential system changes, destructive actions, protected production integration and spending.
- Preserve existing work; no silent overwrites, deletions, scope reduction or architecture changes.
- No secrets, personal memories, private vault data, user files or model weights in Git.
- Prioritise owner activity and system responsiveness over background work.
- Preserve the agreed astral/Ascended Helena identity.

## Task contract
Every task must state: ID, objective, requirement links, dependencies, allowed files, steps, outputs, tests, acceptance criteria, evidence, non-goals, approval needs and recovery procedure. Statuses: Not Started, In Progress, Blocked, In Review, Verified. A task is Verified only after its criteria and evidence are checked.

## Phase 0 — Discovery (first authorised work; audit only)
1. Inventory repository, branches, commits, source, docs, assets, licences and working-tree changes.
2. Verify Hermes' actual terminal/Git/GitHub/internet/file/build/test capabilities and limits.
3. Audit CachyOS/kernel/desktop environment/compositor, exact CPU/GPU, drivers, CUDA/Vulkan, RAM/VRAM, storage/free space, thermals and power constraints.
4. Determine whether code exists and what must be preserved; do not assume a fresh start from the spec alone.
5. Identify requirements gaps, contradictions, risks and open decisions.
6. Produce AUDIT_REPORT.md, HARDWARE_ENVIRONMENT_REPORT.md, REPOSITORY_INVENTORY.md and RISK_REGISTER.md.
7. Use read-only inspection by default. No system-wide installs, security changes, destructive edits, spending or external disclosure.
**Gate 0:** evidence-backed reports, verified access, preservation plan and unresolved-question list; no unapproved modifications.

## Phase 1 — Requirements and architecture validation
- Trace every requirement in the three foundational documents to a component, milestone, task, test and acceptance criterion.
- Preserve the approved 1.0 scope; classify later/experimental items only with transparent rationale and owner approval for scope reductions.
- Define component contracts, trust boundaries, data flows, permission taxonomy, threat model, failure modes and resource budgets.
- Research current official docs, licences, maintenance and security posture.
- Prototype high-risk options on actual CachyOS hardware: desktop shell/transparency/multi-monitor/accessibility, 3D renderer, local inference, voice, memory retrieval, IPC and sandboxing.
- Record evidence and trade-offs in ADRs; seek owner approval for foundational choices.
**Gate 1:** traceability complete, prototypes measured, licences/security reviewed, foundational ADRs approved.

## Phase 2 — Engineering foundation
Repository/build conventions; reproducible dev setup; pinned dependencies; core lifecycle/configuration; structured logging/diagnostics; versioned component interfaces; communication bus; central permission engine/audit; resource-aware scheduler; CI; isolated test environment; developer docs.
**Gate 2:** clean documented build, lifecycle/integration tests, permission tests, CI and recovery procedure pass.

## Phase 3 — First usable companion
Desktop launch/tray/presence controls; basic renderer interface and identity; local coordinator and local text conversation; replaceable model backend interface; offline/degraded behaviour; honest error states; initial permission surfaces.
**Gate 3:** owner can launch and converse locally with visible companion; restart and permission denial are verified.

## Phase 4 — Intelligence, memory and voice
Model registry/routing/context/fallback; online specialist adapters with privacy and zero-spend enforcement; hybrid memory, retention, retrieval, provenance, supersession and review inbox; Obsidian-facing integration; speech recognition/synthesis, turn-taking and wake controls; searchable history under retention rules.
**Gate 4:** model/memory evaluations meet published criteria; no unauthorised disclosure; voice quality/latency measured.

## Phase 5 — Daily desktop experience
Navigation/home/conversation/workspaces/widgets/accessibility; character rig, expressions, gaze, gestures, lip sync and idle states; notifications/DND; browser/terminal/file tools with scoped permissions and isolation; Projects Dashboard; independent workspace; Astral Studio; resource/storage views; backup/restore; updates/rollback; import/export and documentation.
**Gate 5:** end-to-end workflows, accessibility review, backup restoration and target-hardware resource budgets pass.

## Phase 6 — Awareness, autonomy and extensions
Permission-controlled desktop/screen context and optional camera/microphone; visible sensor state, pause/revoke and retention; agent task graph/delegation/result verification; proactive scheduling and independent projects; plugin manifests/scopes/compatibility/isolation/integrity/lifecycle; SDK and community documentation.
**Gate 6:** adversarial permission, sensor, agent and plugin tests pass.

## Phase 7 — Helena Desktop 1.0 release
Full regression, long-run, crash/restart, update/rollback, backup/restore and platform tests; performance/thermal profiling; clean installer/uninstaller; security review; SBOM and code/model/voice/font/artwork licence audit; offline/degraded validation; docs, known limitations and release notes.
**Gate 7:** all 1.0 criteria met or explicitly waived by owner; no unresolved critical security/data-loss defects; reproducible install/build, verified restore/rollback and owner sign-off.

## Helena OS
Do not fork or deeply customise the OS before Desktop 1.0 is stable. Later, assess reusable CachyOS components, installer, services, update model, hardware support and maintenance burden as a separately approved project.

## Reporting
Each batch reports task IDs/status, branch/commits/files, exact commands/actions, tests and results, acceptance evidence, resource measurements, deviations, blockers, risks, owner decisions and rollback point. No unsupported completion percentages.

## Open audit/ADR items
Actual repo state; hardware/desktop/compositor/storage; GUI and renderer; local model/backend; voice stack; memory/Obsidian semantics; IPC; sandbox/plugin model; packaging/update; formal licence and asset/model rights; realistic hardware targets. Gather evidence; do not invent answers.


## Language-selection requirement
The owner is comfortable with multiple programming languages because AI agents will perform much of the coding. This is permission to choose the best justified language per subsystem, not permission to add languages without need. The architecture phase must compare language/runtime choices, interop cost, maintainability, test tooling, security, licensing, contributor accessibility and target-hardware performance. Keep the number of languages deliberate; document every boundary and obtain owner approval for the final stack.


## Confirmed core-language direction
Rust is the owner-approved language for the core runtime. The final execution plan must assign lifecycle, orchestration authority, permissions/policy enforcement, resource management, trusted tool boundaries and platform integration to Rust-owned components. Do not expand Rust into unrelated subsystems merely for uniformity; use explicit contracts at language boundaries.


## Confirmed Rust async runtime
Tokio is the owner-approved asynchronous runtime for the Rust core. Execution tasks must use it for suitable asynchronous I/O, timers and task scheduling, while keeping CPU-heavy work away from async worker threads. Implement bounded concurrency, cancellation, deadlines, backpressure and graceful shutdown from the outset.

## Confirmed communication architecture
Use proto3 Protobuf + gRPC for backend service contracts (Rust Tonic/Tokio and Python gRPC), transported over filesystem-backed UDS on CachyOS/Linux. Use a narrow JSON-RPC 2.0 bridge over Qt QLocalSocket between the Rust-owned UI gateway and Qt/QML plus the holographic renderer. All privileged commands must pass through Rust's central permission engine. External providers use HTTPS adapters. Important background work must be persisted rather than relying on transient RPC streams. Windows support later requires a named-pipe transport adapter with current-user ACLs.

## Confirmed Python and local inference foundations
Python intelligence workers use CPython + asyncio + stable gRPC AsyncIO (grpc.aio), with Protobuf contracts shared with Rust. Rust remains the only central coordinator and policy authority. Use uv-managed isolated environments with pyproject.toml and committed uv.lock; do not install project dependencies into system Python. Keep blocking/CPU-heavy work out of asyncio event loops. Avoid general-purpose agent frameworks owning orchestration or permissions.

The initial local inference runtime is a separately supervised llama.cpp llama-server process using GGUF models. Rust owns lifecycle, health checks, resource limits and provider-neutral model routing. Keep the server local-only; use configurable CPU/GPU layer offload and benchmark model size, quantisation, context and concurrency on target hardware before choosing defaults. Audit each model's licence independently.

## Confirmed memory foundation
Store canonical memory as private, human-readable Markdown records with stable IDs and structured metadata/provenance. Keep these records outside the Git repository. A Rust-owned SQLite service maintains rebuildable metadata indexes and FTS5 lexical search; use WAL with a controlled single-writer queue and short transactions. Embeddings are stored with model/version metadata, with exact similarity ranking initially; add a vector extension or dedicated store only after measurable scale/performance need. Obsidian is optional, not required at runtime. Memory categories remain logical classifications. Enforce sensitivity separately from importance, provenance/confidence, revisions/supersession, user correction/deletion and no full transcript retention by default.

## Confirmed local audio foundation
Use sherpa-onnx as the initial replaceable local audio inference toolkit for streaming/non-streaming ASR, TTS and VAD. Keep audio capture, playback, permission indicators, consent and retention policy in Helena's trusted layers. Select actual ASR/TTS models and voice assets only after language, quality, latency, hardware and licence evaluation. Benchmark whisper.cpp as an alternative transcription path. Speaker recognition is off by default and requires explicit informed consent.
## Confirmed holographic renderer direction
Use Godot 4 as the leading separate-process 3D renderer, with GDScript for ordinary presentation/animation logic. Keep it strictly presentation-only; Rust owns lifecycle, identity, memory, permissions and authoritative state. The Rust gateway communicates with Godot using validated JSON-RPC 2.0 over an authenticated loopback-only WebSocket endpoint; Qt continues using QLocalSocket. The renderer must reconnect and recover presentation state without affecting the core. Before final ADR-004 acceptance, prototype transparency, always-on-top, click-through, compositor compatibility, multi-monitor/DPI, GPU/CPU/RAM cost, accessibility, crash recovery, IPC and licence compliance on the actual CachyOS/NVIDIA machine.
## Confirmed plugin/tool isolation architecture
Rust remains the sole permission authority. Prefer Wasmtime/WASM components for new third-party plugins using a narrow capability-based host API and execution/memory/output budgets. Run native and Python plugins out-of-process using Bubblewrap namespaces, minimal read-only runtime, task-scoped workspace, network disabled by default, and Landlock/seccomp defense-in-depth when supported. systemd user services manage lifecycle/resource limits but are not the only security boundary. If the required sandbox cannot be established, do not silently execute untrusted code unsandboxed. External network and credentials are brokered by trusted connectors; plugins receive no general-purpose tokens. Test filesystem escapes, symlinks, namespace availability, denied network, resource exhaustion, revocation, crashes and sandbox failure on CachyOS.
## Confirmed CachyOS deployment direction
Ship Helena Desktop 1.0 primarily as a native Arch-compatible PKGBUILD package. Build from pinned sources/dependencies in clean CI, generate an SBOM and GitHub artifact attestations, and verify release identity/digests. Keep model weights and voice/assets separate from the base package. Use desktop autostart and systemd user services scoped to the logged-in session; do not enable lingering by default. Updates are package-manager-led and require explicit user action; no silent privileged installs or protected OS modifications. AppImage/Flatpak and other platforms are future work after native 1.0 stabilises. Release acceptance includes clean install/upgrade/uninstall, package integrity, dependency closure, data preservation, rollback and attestation verification.
## Confirmed project licensing direction
Use GPL-3.0-or-later for Helena application source code and CC BY-SA 4.0 for project documentation. Original shipped character/art/model/animation assets may use CC BY-SA 4.0 only when contributors have the rights and explicitly agree. Keep user-created/private Astral Studio content and all third-party assets/models/voices/datasets under separate terms; never assume the project licence applies. Contributors retain copyright; no CLA or copyright assignment. Defer mandatory DCO sign-off until a privacy-conscious public contribution policy is established. Before release, complete exact Qt module compatibility review, full dependency/asset provenance audit, SPDX/SBOM generation and inclusion of required notices. Do not create final licence files or ship unclear-provenance assets before that audit.
## Confirmed credential and backup direction
Use freedesktop Secret Service on Linux (validate KWallet compatibility on CachyOS) through the Rust keyring abstraction; future Windows/macOS adapters use native OS credential stores. No plaintext fallback if the keyring is unavailable. Keep secrets out of logs/configuration and away from plugins/general workers; use trusted brokered provider calls. Store private app data under restrictive XDG permissions and document that this does not protect against same-user malware. Use age-format encrypted backup archives with recovery material stored separately; verify integrity and perform full restore tests. Do not depend on the pre-1.0 Rust age crate without a separate maturity/security review.
## Confirmed AI provider gateway and zero-spend design
Rust owns the provider registry, model routing, credential access, capability declarations, quotas, retries and spend policy. Use Tokio-compatible reqwest for provider HTTPS; Python workers call the Model Gateway through gRPC and cannot bypass it or keep general provider credentials. Use HTTPX for other authorised Python integrations. Default-deny remote model calls; activate only providers/models with current, verified zero-cost terms for the exact intended use. Unknown/ambiguous pricing, policy failure, changed terms, exhausted quota or missing usage data blocks the request before transmission. Apply privacy filtering and provider eligibility requirements. No agent/plugin can change spend policy. Do not add LiteLLM as a separate proxy in 1.0.
## Initial local coordinator model benchmark profile
Benchmark IBM Granite 4.2 3B GGUF Q4_K_M first (approximately 2.24 GB weights), starting at 4K context with adaptive CPU/GPU offload and one active generation. Compare Qwen3.5 2B as a low-memory candidate, noting its official card's research/prototyping intended-use statement. Do not declare a production default until target-machine tests cover task decomposition, tool-call accuracy, permission-boundary compliance, instruction following, multilingual performance, hallucination rate, latency, throughput, peak RAM/VRAM, thermal impact and long-run stability. Record exact model revision/hash and licence. Model downloads require user selection and weights never enter Git.
## Initial voice model profiles
Use sherpa-onnx. Benchmark INT8 streaming Zipformer English as primary ASR and a small multilingual Whisper model as a non-streaming fallback for completed utterances/language coverage. Use local Silero VAD. Benchmark Kokoro 82M English v0.19 as the multi-speaker TTS primary and Matcha English LJSpeech as a lightweight fallback. Let the user audition/select the voice; do not hardcode a speaker or clone a real person. Audit Kokoro/eSpeak NG archive contents and licences separately. Rust exclusively owns microphone permission, visible indicators, short-lived buffers, retention, VAD/ASR/TTS lifecycle, barge-in and cancellation. No raw-audio retention by default; speaker identification stays off unless explicitly enabled with informed consent.
## Confirmed memory embedding direction
Use fastembed-rs inside the Rust memory service with intfloat/multilingual-e5-small (384 dimensions, 512-token input, MIT model licence). Apply `passage: ` to stored chunks and `query: ` to search queries; normalize consistently. Keep FTS5/BM25 and Markdown canonical records. Store embeddings/model/chunker versions in SQLite and begin with exact in-process similarity; do not add a vector database until corpus/latency benchmarks require it. Chunk long records, embed in bounded background batches, and invalidate/delete/rebuild vectors whenever canonical memories change or are deleted. Validate multilingual retrieval and resource use.
## Confirmed audio device layer
Use CPAL 0.18.x in Rust. Prefer native PipeWire on CachyOS, with PulseAudio and ALSA fallbacks; use WASAPI for future Windows support. Keep audio callbacks real-time safe and minimal, handing samples to bounded preallocated buffers and worker threads. Rust owns microphone permission and visible indicators. Test device enumeration, format negotiation, hot-plug, suspend/resume, latency and fallback behaviour.
## Confirmed Qt shell implementation direction
Prototype Qt 6.12.x with a thin C++17 host and QML/Qt Quick UI, built using CMake and qt_add_qml_module. Initial modules: Core, Gui, Qml, Quick, QuickControls2, QuickLayouts and Network (QLocalSocket). C++ handles bootstrap, native window integration and the JSON-RPC bridge only; QML handles presentation and ephemeral view state; Rust remains authoritative. QML uses a narrow typed facade and cannot open arbitrary sockets, invoke shell commands or access secrets. Godot owns 3D, so do not use Qt Quick 3D. Audit each Qt module's exact licence and prefer LGPLv3-compatible choices. Finalise only after CachyOS/NVIDIA/compositor, accessibility, performance, DPI and reconnect prototypes plus alternative comparison.
## Confirmed external tool protocol
Use the official Rust rmcp SDK as an MCP client for third-party tool servers. Support local stdio and remote Streamable HTTP. MCP is only an adapter protocol; internal IPC stays Protobuf/gRPC, QLocalSocket JSON-RPC and the renderer WebSocket bridge. Treat all server metadata and outputs as untrusted. Local servers run in the selected sandbox with sanitized environment, no general credentials and no network by default. Remote servers use Rust-controlled network policy and scoped keyring credentials. Connection, installation and permission grants are separate; routine actions may use existing grants while sensitive actions require confirmation. Disable server-initiated sampling by default. Do not expose Helena as an MCP server in 1.0.
## Confirmed resource telemetry and scheduling
Use sysinfo 0.40.x for CPU/RAM/process/disk/network/component telemetry and optional nvml-wrapper 0.13.x for NVIDIA GPU/VRAM/utilisation/temperature/power. Keep vendor-neutral provider interfaces; AMD SMI is future work. Read-only monitoring, no fan/power tuning. Rust owns priority scheduling: core/active conversation first, owner foreground work next, then voice/hologram, background agents and maintenance. Bound concurrency, CPU/RAM/VRAM, queue sizes and deadlines; start with one local generation; throttle background work under resource/thermal/battery pressure. Keep telemetry local by default and represent unavailable sensors honestly.
## Confirmed database and durable task execution
Use SQLx 0.9.x with bundled SQLite for all Rust DB access; separate memory and runtime databases, WAL mode, bounded pools and short transactions. Require FTS5 and verify it in CI. Use versioned SQLx migrations and keep offline query metadata synchronised if macros are used. Use Apalis 1.3.x + apalis-sqlite 1.2.x for persistent jobs, retries, timeouts, idempotency, scheduling, priority and crash recovery. Apalis is only the job execution substrate; Rust owns task graphs, permission policy and result validation. Job payloads contain versioned IDs/references, never credentials. No Redis/external broker. Test WAL backups, migrations, crash recovery and duplicate external side effects.
## Confirmed Protobuf schema toolchain
Use Buf CLI v1.x for Protobuf format/lint/build and breaking-change checks. Keep versioned .proto files as the single source of truth. Generate Rust bindings with pinned tonic-prost-build and Python bindings with pinned grpcio-tools. Generated code is never edited manually; CI checks generated-code freshness and schema compatibility. Use versioned packages, never reuse field numbers, and do not require a Buf Schema Registry account for local development.
## Confirmed diagnostics and dependency-security tooling
Use Rust tracing + tracing-subscriber/appender for structured, correlated, non-blocking rolling logs; use Python structlog JSON logs. Redact prompts, private memory, credentials, auth headers, audio and sensor data. Keep diagnostics separate from activity timeline/audit; diagnostic export is opt-in and sanitised. No telemetry leaves the device by default. Run cargo-deny for Rust licence/advisory/bans/source checks and pip-audit for Python vulnerabilities. Pin Cargo.lock/uv.lock and use frozen installs.
## Confirmed Python worker baseline
Use CPython 3.14 GIL-enabled, managed with uv and committed uv.lock. Use asyncio/grpc.aio for internal worker services and Pydantic 2.x for payload validation; Protobuf remains the cross-language contract. Avoid FastAPI for internal gRPC services and do not require free-threaded Python. Keep worker processes few and supervised; isolate speech/native ML workers as needed. PydanticAI is not a required dependency and may only be trialled behind the Rust Model Gateway without policy bypass.
## Confirmed Linux desktop integration
Use XDG ScreenCast + PipeWire for user-authorised screen/window capture; XDG RemoteDesktop + EIS for separately authorised keyboard/pointer control; AT-SPI via Rust atspi for semantic UI access; and cap-std directory capabilities for scoped file operations. Capture sessions require visible indicators, selected sources and immediate revocation; persistence is opt-in. Prefer AT-SPI over screenshots. Clipboard, screen, input, microphone, camera and filesystem grants remain separate. Use KDE/KWin only as a replaceable adapter for functions not covered by XDG standards. Validate CachyOS/KDE Wayland and X11 fallback.
## Confirmed browser and terminal execution
Use Playwright Python with bundled Chromium in a supervised worker and a dedicated Helena browser profile; never use the user's default browser profile. Use ephemeral contexts for unauthenticated work. Persistent authenticated state is conditional on verified OS keyring encryption; otherwise keep sessions ephemeral. Downloads are isolated and never auto-executed. Browser page content is untrusted and consequential external submissions require confirmation. Use Rust tokio::process with executable/argv only (no model-generated shell strings), Bubblewrap sandbox, cap-std directory capabilities, task-scoped workspace, bounded outputs/time/resources and cancellation. No automatic sudo or system-wide package changes.
