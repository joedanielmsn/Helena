# Helena Implementation Checklist

**Status:** Execution checklist derived from the selected architecture and approved product baseline. All tasks begin Not Started. Hermes does not perform architecture planning. See REQUIREMENTS_TRACEABILITY.md for feature-to-task coverage.

## Status definitions
- [ ] Not Started — no implementation/evidence.
- [~] In Progress — implementation underway; acceptance incomplete.
- [!] Blocked — prerequisite, permission, dependency or failure prevents safe progress.
- [R] In Review — submitted with evidence.
- [x] Verified — all acceptance criteria and evidence checked.

A commit, screenshot or agent assertion alone is not verification. Link every task to the detailed task contract and requirement sections in IMPLEMENTATION_MASTER_PLAN.md, PROJECT_SPECIFICATION.md, FEATURE_LIST.md and CHARACTER_BIBLE.md.

## Phase 0 — Execution preflight and selected-stack validation

- [ ] P0-01 Repository baseline — inventory branches, commits, working tree, existing code/assets/docs; preserve all work. Depends: none. Accept: inventory report and clean/dirty state recorded; no files overwritten.
- [ ] P0-02 Hardware/environment report — capture exact CPU/GPU/VRAM/RAM/storage, CachyOS/kernel, driver, CUDA/Vulkan, desktop/compositor, Wayland/X11, PipeWire, portals, AT-SPI and Secret Service. Depends: P0-01. Accept: reproducible environment report with exact versions.
- [ ] P0-03 Toolchain preflight — verify Rust, Cargo, CPython 3.14, uv, CMake/Ninja, Qt, Godot, Buf, Protobuf, gRPC, SQLx and build dependencies. Depends: P0-02. Accept: pinned version matrix and missing-dependency report; no system-wide installs without approval.
- [ ] P0-04 Qt/GTK prototype — run Qt 6.12.x transparent shell prototype and minimal GTK4 challenger on target compositor. Include QSystemTrayIcon/QMenu through Qt Widgets. Depends: P0-02/P0-03. Accept: alpha, focus, always-on-top, click-through, tray availability/activation, multi-monitor, DPI, accessibility, GPU/RAM and crash evidence; report pass/fail, do not change stack.
- [ ] P0-05 Godot prototype — validate transparent overlay, input regions, always-on-top, animation, multi-monitor, resource use and restart. Depends: P0-02/P0-03. Accept: test project, logs and measured results.
- [ ] P0-06 Local inference preflight — benchmark Granite 4.2 3B Q4_K_M and Qwen3.5 2B only after owner-approved model downloads. Depends: P0-02/P0-03. Accept: exact model hashes/licences and latency/RAM/VRAM/thermal results; otherwise mark Blocked pending approval.
- [ ] P0-07 Voice preflight — test CPAL/PipeWire and sherpa-onnx ASR/VAD/TTS shortlist only with approved model packs. Depends: P0-02/P0-03. Accept: device/latency/quality/licence report; no raw audio retention.
- [ ] P0-08 Sandbox/desktop API preflight — verify user namespaces, Bubblewrap, Landlock, reviewed seccomp availability, XDG portals, EIS and AT-SPI. Depends: P0-02. Accept: demonstrated effective restrictions; fail closed when unsupported.
- [ ] P0-09 Database/job preflight — test SQLx bundled SQLite FTS5, WAL, migrations, Apalis SQLite, idempotency and backup/restore. Depends: P0-03. Accept: smoke tests and recovery evidence.
- [ ] P0-10 Licence/dependency preflight — inspect exact Qt modules, Godot dependencies, Rust/Python crates, model/voice archives and bundled assets. Depends: P0-03/P0-04/P0-05/P0-06/P0-07. Accept: SPDX/licence inventory; unknown licences flagged, not silently accepted.
- [ ] P0-11 Readiness report — consolidate all test results, blockers and deviations. Depends: P0-01..P0-10. Accept: owner receives a factual preflight report; no architecture redesign by Hermes.
- [ ] P0-12 Gate G0 — owner/ChatGPT reviews material failures and authorises progression. Depends: P0-11. Accept: explicit gate decision recorded.

## Phase 1 — Engineering foundation

- [ ] P1-01 Rust workspace — create Cargo workspace and crate boundaries for core, policy, IPC, memory, tools, resource manager and shared types. Depends: G0. Accept: clean build and crate dependency rules.
- [ ] P1-02 Python workspace — create uv workspace, CPython 3.14 pin, pyproject files and committed uv.lock. Depends: G0. Accept: frozen install and worker smoke test.
- [ ] P1-03 Qt project skeleton — create CMake/C++17 host, QML module and selected Qt module set including Widgets only for QSystemTrayIcon/QMenu. Use QApplication; main UI remains Qt Quick/QML. Depends: G0. Accept: clean build, minimal QML window and tray smoke test.
- [ ] P1-04 Shared Protobuf contracts — create versioned proto packages and ownership rules. Depends: P1-01. Accept: schemas compile and have stable package names.
- [ ] P1-05 Buf/code generation — configure Buf lint/format/breaking checks, tonic-prost-build and grpcio-tools. Depends: P1-02/P1-04. Accept: generated Rust/Python bindings match CI output.
- [ ] P1-06 CI pipeline — add Rust/Python/Qt build, lint, tests, Buf checks, generated-code freshness and artifact retention. Depends: P1-01..P1-05. Accept: green clean-checkout pipeline.
- [ ] P1-07 Dependency policy — configure cargo-deny, pip-audit, Cargo.lock/uv.lock enforcement and SPDX/SBOM baseline. Depends: P1-01/P1-02. Accept: CI fails on unapproved licence/advisory/source.
- [ ] P1-08 Diagnostics — configure tracing, tracing-subscriber/appender, structlog, correlation IDs and redaction. Depends: P1-01/P1-02. Accept: logs structured, bounded and free of secrets/private content.
- [ ] P1-09 XDG paths/config — implement user data/config/state/cache directories and versioned config schema. Depends: P1-01. Accept: no user data in repository; permissions restrictive.
- [ ] P1-10 Developer environment — document reproducible build/test commands and local setup. Depends: P1-01..P1-09. Accept: fresh clone can follow docs to build skeleton.
- [ ] P1-11 Health contract — define component health/status/error and shutdown contracts. Depends: P1-04. Accept: versioned schema and contract tests.
- [ ] P1-12 Gate G1 — foundation review. Depends: P1-01..P1-11. Accept: clean build, green CI, generated contracts and docs verified.

## Phase 2 — Core runtime, permissions and persistence

- [ ] P2-01 Rust core bootstrap — config, lifecycle, startup/shutdown and structured error handling. Depends: G1. Accept: core starts/stops cleanly.
- [ ] P2-02 Component supervisor — dependency ordering, health checks, bounded restart, deadlines and cancellation. Depends: P2-01/P1-11. Accept: worker crash does not crash core.
- [ ] P2-03 Permission engine — principals, capabilities, scopes, purpose, expiry, approvals and revocation. Depends: P2-01. Accept: deny-by-default policy tests pass.
- [ ] P2-04 Capability manifests — define resource scopes and plugin/tool capability schemas. Depends: P2-03/P1-04. Accept: schema validation and policy tests.
- [ ] P2-05 Backend IPC — Tonic/Protobuf over private UDS with peer checks, limits and reconnection. Depends: P1-04/P2-01. Accept: Rust/Python contract tests pass.
- [ ] P2-06 Qt UI gateway — QLocalSocket JSON-RPC bridge, framing, schema validation and snapshots. Depends: P1-03/P2-01. Accept: malformed/oversized messages rejected.
- [ ] P2-07 SQLite layer — SQLx pools, separate memory/runtime DBs, WAL, FTS5 and migrations. Depends: P1-01. Accept: FTS5 and migration tests pass.
- [ ] P2-08 Durable job queue — Apalis SQLite, typed payloads, retry, timeout, idempotency and crash recovery. Depends: P2-07/P2-02. Accept: restart and duplicate-delivery tests pass.
- [ ] P2-09 Credential vault — Secret Service/keyring integration; no plaintext fallback. Depends: P2-01/P0-02. Accept: locked/missing keyring fails closed.
- [ ] P2-10 Sandbox launcher — Bubblewrap namespaces, minimal mounts, sanitized environment, network policy and resource limits. Depends: P0-08/P2-03. Accept: isolation verified or untrusted execution refused.
- [ ] P2-11 Landlock/seccomp — add Landlock and reviewed seccomp profiles where supported. Depends: P2-10. Accept: tests demonstrate restrictions and fail-closed behaviour.
- [ ] P2-12 Scoped filesystem — cap-std directory capabilities and path/symlink validation. Depends: P2-03. Accept: traversal/escape tests denied.
- [ ] P2-13 Audit/event log — permission decisions, important operations, task state transitions and retention. Depends: P2-03/P2-07. Accept: traceable events without secrets.
- [ ] P2-14 Resource manager — sysinfo, optional NVML, priority lanes, budgets, pause/resume. Depends: P2-01. Accept: load tests preserve core responsiveness.
- [ ] P2-15 Emergency pause — stop tools/workers/sensors and revoke active sessions safely. Depends: P2-03/P2-10/P2-13. Accept: verified emergency-stop tests.
- [ ] P2-17 Backup/restore engine — SQLx-executed SQLite VACUUM INTO snapshots, manifest/integrity checks, age-format encrypted archives through a reviewed crypto adapter, backup scheduling, granular restore preview and rollback. Depends: P2-07/P2-09/P2-13. Accept: WAL/active-write/interruption tests pass; incomplete snapshots are discarded; secrets excluded; archive implementation passes age interoperability and key-recovery review; corrupted archives fail closed.
- [ ] P2-16 Gate G2 — core/security review. Depends: P2-01..P2-17. Accept: permissions, isolation, persistence, backup and recovery pass.

## Phase 3 — Desktop shell and hologram

- [ ] P3-01 Qt application host — startup, window lifecycle, C++ bridge and QML loading. Depends: G2/P1-03.
- [ ] P3-02 Design system — themes, typography, spacing, reusable controls and animation tokens. Depends: P3-01.
- [ ] P3-03 Main shell — sidebar, Home, conversation, settings, notification centre and extensible panels. Depends: P3-02/P2-06.
- [ ] P3-04 Floating presence — mini/expanded windows, placement, shortcuts and multi-monitor behaviour. Depends: P3-01/P0-04.
- [ ] P3-05 Accessibility — keyboard navigation, screen-reader labels, scaling, contrast and reduced motion. Depends: P3-02.
- [ ] P3-06 Conversation UI — unified text/file/image/voice presentation and history navigation. Depends: P3-03.
- [ ] P3-07 Godot process supervisor — start/stop/health/restart and renderer bridge. Depends: P2-02/P0-05.
- [ ] P3-08 Character scene/rig — create/import original or explicitly licensed assets, rig, face, eyes, gaze and skeletal animation. No copied/traced game assets, dialogue, music or voice recordings; no voice cloning. Depends: P3-07; asset approval and provenance required.
- [ ] P3-09 Animation state system — emotion/attention/gesture/lip-sync states with smooth transitions. Depends: P3-08.
- [ ] P3-11 Localisation framework — prepare UI strings, locale selection, plural/date/number formatting and translation extraction. Depends: P3-02. Accept: locale can change without rebuilding UI; untranslated strings have safe fallback.
- [ ] P3-12 Command palette/custom layouts — keyboard-first command palette, user-configurable panels/layouts and persistence. Depends: P3-03. Accept: shortcuts, search, layout save/restore and accessibility tests pass.
- [ ] P3-13 System tray and application lifecycle — tray presence, close-to-hide behaviour, explicit exit confirmation, startup/shutdown controls and session restore. Depends: P3-01/P3-03. Accept: close, hide, restart, logout and explicit exit flows pass on supported CachyOS desktop sessions.
- [ ] P3-14 Widget host framework — built-in widget API, panel lifecycle, layout persistence, resource limits and capability declarations for future extensions. Depends: P3-03/P3-12/P2-04. Accept: built-in widgets render independently, can be added/removed/reordered and cannot access privileged APIs without grants.
- [ ] P3-10 Gate G3 — shell/renderer integration. Depends: P3-01..P3-14. Accept: independent recovery, responsive UI and no placeholder-only critical flows.

## Phase 4 — Intelligence, memory and voice

- [ ] P4-01 llama.cpp supervisor — local server lifecycle, health, limits, cancellation, restart and loopback-only binding. Inference subprocess receives no credentials or direct tool permissions; production web UI is disabled. Depends: G2/P0-06.
- [ ] P4-02 Model catalogue — hashes, quantisation, licence, provenance, hardware profile and rollback. Depends: P4-01.
- [ ] P4-03 Model Gateway — provider-neutral request API, capability metadata and local inference adapter. Depends: P2-05/P4-01.
- [ ] P4-04 Zero-spend gate — verified zero-cost allowlist, quota counters and fail-closed unknown pricing/charge triggers. No paid fallback, auto-recharge or billing activation. Depends: P4-03/P2-03.
- [ ] P4-05 Python AI worker service — grpc.aio workers, validation, bounded concurrency and restart. Depends: P2-05/P1-02.
- [ ] P4-06 Coordinator loop — context assembly, planning, task decomposition and synthesis under Rust authority. Depends: P4-03/P4-05.
- [ ] P4-07 Specialist delegation — worker selection, scoped context, evaluation and fallback. Fallbacks must independently pass provider eligibility, privacy and zero-spend checks. Depends: P4-06/P2-08.
- [ ] P4-20 Provider eligibility registry — dated/source-linked manifests for account age, application audience, region, model terms, pricing/charge triggers, quotas, retention, human review and training use. Deny unknown/stale/incompatible providers before network transmission. Depends: P4-03/P4-04/P2-03. Accept: policy tests prove disallowed providers cannot be configured or called; no adult-account or proxy workaround.
- [ ] P4-21 FreeLLMAPI feasibility/security spike — audit upstream MIT licence, pinned release, dependencies, secret storage, authentication, loopback binding, provider/model pinning, fallback constraints, update signatures, privacy flow and performance. Verify that Rust can authorise the actual upstream before dispatch and every fallback. Depends: P4-03/P4-20/P2-03. Accept: written threat model and test evidence; no paid Premium or paid routes; if upstream identity/fallback cannot be constrained, mark runtime integration rejected and retain native Rust adapters.
- [ ] P4-22 Target local-model benchmark — evaluate Granite 4.2 3B Q4_K_M and Qwen3.5 2B with identical Helena tests; record exact model hashes, licence, tool/JSON accuracy, task planning, multilingual quality, latency, tokens/sec, peak VRAM/RAM, thermals and sustained stability. Start at 4K context/one generation; test partial offload and CPU fallback. No production model chosen until owner reviews results. Depends: P4-01/P4-02/P4-08/P0-08.
- [ ] P4-08 AI evaluation harness — tool accuracy, planning, refusal, hallucination, latency and resource metrics. Depends: P4-06.
- [ ] P4-09 Markdown memory store — stable IDs, frontmatter, provenance, importance/sensitivity, versioning and retention. Depends: P2-07.
- [ ] P4-10 Memory indexing — SQLite metadata, FTS5/BM25, WAL and rebuild from Markdown. Depends: P4-09.
- [ ] P4-11 Embedding pipeline — fastembed-rs with MIT-licensed multilingual-e5-small; 384-dimension normalised vectors, `passage:`/`query:` prefixes, stable overlapping chunks below the 512-token model limit, versioned metadata and bounded background batches. Embeddings are derived data, never canonical memory. Depends: P4-10.
- [ ] P4-12 Hybrid retrieval — SQLite FTS5/BM25 plus exact in-process cosine ranking over SQLite-stored float32 vectors; combine ranked lists with Reciprocal Rank Fusion, then apply temporal/context/importance filters and sensitivity/access checks before returning content. No vector extension or separate vector DB in 1.0 without benchmark evidence. Depends: P4-10/P4-11.
- [ ] P4-13 Memory lifecycle — review inbox, correction, supersession, consolidation, export/delete and deletion propagation. Depends: P4-09..P4-12.
- [ ] P4-14 Obsidian interoperability — optional external editor, conflict detection and reindex. Depends: P4-09/P4-10.
- [ ] P4-15 Audio I/O and ASR/VAD — CPAL/PipeWire, sherpa-onnx, Zipformer/Whisper and Silero. Depends: P2-03/P0-07.
- [ ] P4-16 TTS and turn-taking — benchmark Kokoro multilingual v1.0 first, Kokoro English v0.19 comparison and Matcha alternative through sherpa-onnx; owner-selectable persistent voice, barge-in, cancellation, pronunciation and lip-sync events. Audit exact voice-pack/phonemiser licences before bundling. Depends: P4-15/P3-09. Accept: language-specific quality, latency, interruption, resource use and voice consistency measured; no unreviewed voice assets shipped.
- [ ] P4-18 Ambient sound classification — YAMNet ONNX through ONNX Runtime CPU, separate opt-in microphone permission and event-confidence handling. Depends: P4-15/P2-03. Accept: model provenance verified, reference-output comparison passes, no raw audio retained, low-stakes labels only.
- [ ] P4-19 Wake controls — implement wake-key and optional local wake-word lifecycle, false-activation controls and visible listening state. Depends: P4-15/P4-16. Accept: wake-key and wake-word can be separately configured/revoked; no hidden recording or raw-audio retention.
- [ ] P4-23 Personality and behaviour runtime — structured identity/values, contextual conversational modes, uncertainty, respectful disagreement, emotional continuity, curiosity, apology/repair and non-intrusive proactivity. Preserve stable character principles and keep model outputs subordinate to Rust policy. Depends: P4-06/P4-08/P4-09/P3-09. Accept: Character Bible evaluation suite passes; no manipulative/dependent behaviour, fabricated lived experience or claims of human emotion.
- [ ] P4-17 Gate G4 — intelligence/memory/voice acceptance. Depends: P4-01..P4-23. Accept: policy isolation, provider eligibility, zero-spend, evaluation results and privacy tests pass.

## Phase 5 — Daily desktop operation

- [ ] P5-01 ScreenCast — XDG portal/PipeWire sessions, selected sources, visible state and revocation. Depends: P0-08/P2-03.
- [ ] P5-02 AT-SPI — semantic UI tree, events and accessible actions. Depends: P0-08/P2-05.
- [ ] P5-03 RemoteDesktop/EIS — separately authorised keyboard/pointer control. Depends: P5-01/P2-03.
- [ ] P5-04 Clipboard — separate capability, bounded reads/writes and audit. Depends: P2-03.
- [ ] P5-05 File tools — scoped list/read/create/edit/move operations with undo/recovery. Depends: P2-12.
- [ ] P5-06 Terminal tool — argv-only execution, task workspace, Bubblewrap, limits and cancellation. Depends: P2-10/P2-12.
- [ ] P5-07 Browser worker — Playwright Chromium, dedicated profile, ephemeral contexts, download isolation and navigation policy. Depends: P1-02/P2-10.
- [ ] P5-08 App/window adapter — launch apps, observe accessible windows and KDE-specific adapter only where needed. Depends: P5-02/P3-01.
- [ ] P5-09 Notifications/reminders — priorities, DND/focus modes and action routing. Depends: P3-03/P2-08.
- [ ] P5-10 Security/privacy centre — active grants, audit, data flows, revocation and emergency pause. Depends: P2-03/P2-13/P2-15.
- [ ] P5-11 Unified search — memory, projects, files, conversations, skills and authorised sources. Depends: P4-12/P5-05.
- [ ] P5-12 Resource/home dashboard — system monitor, Helena state, tasks, project progress and widgets. Depends: P2-14/P3-03.
- [ ] P5-14 Camera portal capture — XDG Camera portal request, authorised PipeWire remote, device lifecycle, visible indicator and immediate revoke. Depends: P2-03/P0-08. Accept: no direct V4L2 consent bypass; capture stops on revoke/logout.
- [ ] P5-15 Local vision worker — MediaPipe Holistic Tasks for bounded pose/hand/face landmarks and coarse person-presence/gesture context. Depends: P5-14/P1-02. Accept: frames are downsampled, no raw-frame retention, no identity inference, outputs carry uncertainty.
- [ ] P5-16 Social introduction flow — detect only coarse presence when camera is enabled; wait for owner introduction, do not autonomously greet or identify guests. Depends: P5-15/P4-06. Accept: no stranger profiling and no identity claim without explicit enrolment/consent.
- [ ] P5-17 Scheduling and reminders — user-created one-off/recurring reminders, time-zone aware scheduling, snooze/dismiss, priority/DND handling and durable recovery. Depends: P2-08/P3-03/P5-09. Accept: timezone/DST, duplicate delivery, restart, missed reminder and cancellation tests pass; calendar sync remains a separate connector grant.
- [ ] P5-13 Gate G5 — desktop-operation security review. Depends: P5-01..P5-17. Accept: all sensors/tools separate, visible, revocable and tested.

## Phase 6 — Autonomy, integrations and extensions

- [ ] P6-01 MCP client — rmcp, protocol negotiation, stdio/Streamable HTTP and schema validation. Depends: P2-03/P2-10.
- [ ] P6-02 WASM plugin runtime — Wasmtime, versioned capability host API and resource budgets. Depends: P2-03/P2-10.
- [ ] P6-03 Plugin manager — discovery, publisher/source, signatures, manifests, install/enable/grant/update/revoke/quarantine. Depends: P6-01/P6-02.
- [ ] P6-04 Native/Python plugins — out-of-process sandbox, no ambient credentials/network and fail-closed launch. Depends: P2-10/P2-11.
- [ ] P6-05 Skills and tool discovery — indexed skills, provenance, compatibility and trust warnings. Depends: P6-03.
- [ ] P6-06 Agent network — specialist registry, delegation, reliability history and privacy-minimised shared context. Depends: P4-07/P6-01.
- [ ] P6-07 Projects dashboard/autonomous work — long-running goals, checkpoints, owner-priority scheduling and activity summaries. Depends: P4-06/P2-08/P3-03.
- [ ] P6-08 Astral Studio — original creative work, versioning, provenance and private-by-default storage. Depends: P3-03/P4-09.
- [ ] P6-09 Controlled self-improvement — isolated worktree/prototype, tests, review and rollback; no self-modifying protected core. Depends: P2-10/P6-03.
- [ ] P6-10 Approved integrations — scoped accounts/connectors, identity transparency, message/post approval and zero-spend enforcement. Depends: P2-09/P4-04/P6-01.
- [ ] P6-12 Familiar-person recognition gate — optional separate capability; do not implement identity recognition until owner explicitly approves a separate ADR and enrolled people give informed consent. Depends: P5-15/P2-03. Accept: disabled by default; local-only; deletion/revocation and privacy review pass, otherwise remains deferred.
- [ ] P6-13 OAuth connector framework — Rust oauth2 5.x + openidconnect 4.x where needed; external browser, Authorization Code + PKCE S256, ephemeral loopback callback, strict state/issuer validation, keyring token storage, refresh/revoke lifecycle and minimal scopes. Depends: P2-03/P2-09/P2-13. Accept: OAuth security tests pass; no embedded login, password collection, cookie import or tokens in logs/model context.
- [ ] P6-14 Service connector lifecycle — official API adapters with per-service scopes, age/audience/region manifest, read/write capability separation, connector disable/revoke and audit. Depends: P6-13/P4-20/P2-03. Accept: incompatible/unknown services remain disabled; sending/publishing requires point-of-action owner confirmation; no autonomous external account creation.
- [ ] P6-11 Gate G6 — autonomy/plugin adversarial review. Depends: P6-01..P6-14. Accept: no self-granted permissions, no secret leakage and reversible autonomy.

## Phase 7 — Helena Desktop 1.0 release

- [ ] P7-01 Requirements traceability — every feature maps to implementation and tests. Depends: G6.
- [ ] P7-02 Full regression/E2E — core, UI, renderer, AI, memory, voice, tools and integrations. Depends: P7-01.
- [ ] P7-03 Security/privacy review — permissions, sandbox, data flows, credentials, plugins and threat model. Depends: P7-02.
- [ ] P7-04 Reliability — long-run, crash, recovery, duplicate-action, backup and restore tests. Depends: P7-02.
- [ ] P7-05 Performance — target-laptop CPU/RAM/VRAM/GPU/thermal/battery/latency report. Depends: P7-02.
- [ ] P7-06 Packaging — PKGBUILD, dependencies, desktop entry, systemd user units and clean uninstall. Depends: P7-03/P7-04.
- [ ] P7-07 Release integrity — SBOM, licence notices, model/asset provenance and GitHub attestations. Depends: P7-06. Accept: every shipped visual/audio/text asset has creator/source/hash/licence/attribution and redistribution record.
- [ ] P7-08 Update/rollback — package-manager-led updates, verification, user approval and data-preserving rollback. Depends: P7-06.
- [ ] P7-09 Documentation — setup, user guide, troubleshooting, developer guide, privacy and release notes. Depends: P7-01..P7-08.
- [ ] P7-11 First-run installer/setup wizard — compatibility check, components, model/voice selection, permissions, API setup, self-test and guided introduction. Depends: P7-06/P7-09. Accept: optional permissions are separate, no automatic model download, no paid setup and recovery path exists.
- [ ] P7-13 Public-release IP/brand review — review project name, logo, character design, voice profile, game-inspired references, bundled art/audio/text and third-party assets for rights and redistribution compatibility. Depends: P0-10/P3-08/P7-07. Accept: written provenance/rights checklist complete; unresolved rights block Stable release.
- [ ] P7-12 Data import/export and portability — documented Markdown/JSON export, validated import preview, provenance preservation, sensitive-data exclusions and encrypted full backup option. Depends: P2-17/P4-13/P7-03. Accept: round-trip tests preserve IDs/links/versions; secrets and credentials are never exported by default.
- [ ] P7-10 Gate G7 — owner 1.0 acceptance and Stable release approval. Depends: P7-01..P7-13.

## Global completion evidence
For every task, attach requirement links, branch/commit, changed files, commands, build/lint/type/security/test results, acceptance evidence, resource measurements, licence/privacy/security review, deviations and rollback point. Never mark Verified without review.

## Helena OS
Helena OS is not part of this checklist. It begins only after Helena Desktop 1.0 is stable and the owner explicitly authorises a separate project.
