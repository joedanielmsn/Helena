# Helena Testing Strategy

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


## Goals
Verify functional correctness, security, privacy, reliability, resource use and usability on the supported Windows 11 x64 environment. A green unit suite alone is not release readiness.

## Test levels
- Unit: deterministic logic, schemas, policy and state transitions.
- Component: runtime, memory, model, voice, renderer, tools and integrations with controlled fakes.
- Integration: real contracts, IPC, storage, provider adapters and lifecycle.
- End-to-end: owner workflows across UI, conversation, memory, tools and permissions.
- Platform/system: Windows 11 build, DWM, multi-monitor/DPI, tray, startup, installer and hardware.
- AI evaluation: task quality, factuality, calibration, routing, policy compliance and uncertainty.
- Security/adversarial: prompt injection, malicious extensions/agents, permission bypass, path traversal, credential leakage and sandbox boundaries.
- Performance/stability: startup, idle/active resource use, latency, thermals, long runs, crashes and recovery.
- Accessibility: keyboard, screen reader, scaling, contrast, reduced motion and error clarity.

## Mandatory domains
**Runtime:** lifecycle, dependency order, configuration, component failure isolation, restart loops, shutdown and interrupted tasks.  
**Permissions:** allow/deny cases for every capability, deny-by-default, revocation mid-task, approval provenance, audit completeness, fail-closed and emergency pause.  
**Privacy:** no unauthorised memory disclosure, minimisation/redaction, sensor indicators, retention/deletion/export and credential/log isolation.  
**Models/agents:** routing, context limits, quotas, zero-spend, provider failure, injected output, cancellation, concurrency and evidence-based synthesis.  
**Memory:** capture policy, importance vs sensitivity, retrieval precision/recall, provenance, supersession, ambiguity, expiry, review, backup and Obsidian conflicts.  
**Voice/sensors:** STT/TTS quality and latency, turn-taking, wake false positives/negatives, separate permissions, visible state, pause/revoke and no raw retention by default.  
**Renderer/UI:** transparency, compositor/input behaviour, multi-monitor, lip sync, GPU/CPU use, reduced motion, keyboard and screen reader.  
**Tools/plugins:** path/scope boundaries, shell safety, timeout/cancel, sandbox, malicious manifests, dependency tampering, signatures, revocation and audit.  
**Recovery:** backup integrity, restore to disposable location, migrations, rollback, corruption, crash recovery and import/export without overwriting originals.

## Target hardware profile
Owner reports ASUS TUF A15, Ryzen 7 170 (exact identifier pending verification), 16 GB RAM and RTX 3050 Laptop GPU with 4 GB VRAM. Treat as provisional until audit. Measure cold/warm startup, idle/active renderer, local model loading/inference at candidate quantisations, voice latency, concurrent normal desktop + Helena workload, background agents, peak RAM/VRAM, disk use and CPU fallback. Record exact OS/kernel/driver/model/backend, procedure, repetitions, median/tail latency, memory and thermal/power observations. Set numeric budgets only after baseline and owner review.

## Isolation
Use synthetic or explicitly approved data, disposable DBs/profiles/workspaces and mock services. Never destructive-test live memory vaults, personal files or accounts. No real external messages, publishing or purchases in tests. Keep secrets out of fixtures/logs.

## CI/release gates
CI: format, lint, type/static checks, unit/component tests, dependency/security/licence checks. Integration/E2E/platform suites at milestones and before stable releases. Track and fix flaky tests. Release requires all tests pass or owner-approved exceptions, no unresolved critical security/data-loss defect, permission/privacy negative tests, clean install/upgrade/rollback/restore, hardware profile, SBOM/licence audit, known limitations, docs and owner sign-off.

## Evidence
Record test ID, requirement/task IDs, commit, environment, exact command/procedure, expected/actual result, pass/fail, logs/artifact, timestamp and tester. Screenshots alone do not prove backend claims. Never fabricate or infer test results.

## IPC and contract validation
- Add generated-code consistency and Protobuf backward-compatibility checks to CI; test unknown fields and supported schema evolution.
- Test Rust Tonic ↔ Python gRPC interoperability over the validated Windows transport (named pipes or authenticated loopback fallback).
- Test UI and renderer JSON-RPC framing, schema validation, request correlation, notifications, reconnect and protocol-version negotiation over QLocalSocket.
- Test socket directory and file permissions, peer identity checks, rejection of unexpected clients, malformed/oversized frames, resource exhaustion and permission-boundary enforcement.
- Test gRPC deadlines, cancellation, streaming flow control, bounded concurrency, backpressure, worker crashes and core shutdown.
- Benchmark IPC latency, throughput, CPU/RAM overhead and reconnect behaviour on the target laptop; ensure idle event streams do not create meaningful background load.
- Add Windows named-pipe transport tests when the Windows compatibility layer is scheduled; do not claim cross-platform IPC support before those tests pass.

## Python worker and local inference validation
- Verify grpc.aio ↔ Rust Tonic interoperability using the shared generated Protobuf contracts.
- Test asyncio responsiveness under slow I/O, cancellation, CPU-heavy workloads and worker overload; confirm blocking work is isolated.
- Test uv lock reproducibility and clean installation in an isolated environment without changing system Python.
- Test worker crash/restart, dependency incompatibility, graceful shutdown and bounded resource use.
- Validate llama-server lifecycle supervision, local-only binding, health checks, model load/unload, cancellation, streaming responses and crash recovery.
- Benchmark several small/medium GGUF quantisations on the actual laptop, recording prompt processing, generation speed, RAM, VRAM, thermals, context size and UI responsiveness.
- Test partial GPU offload and CPU-only fallback; reserve VRAM for the desktop compositor and holographic renderer.
- Do not set a default model or claim a model size will fit until measured on the target machine.

## Memory storage and retrieval validation
- Test Markdown record parsing, stable IDs, metadata validation, atomic writes, revision/supersession and portable export.
- Test rebuilding SQLite metadata and FTS5 indexes entirely from canonical Markdown records.
- Test FTS5 lexical ranking, filters, Unicode and malformed-query handling.
- Test SQLite WAL concurrent readers, single-writer queue, checkpointing, crash recovery and backup consistency.
- Test embedding model/version mismatch rejection, exact similarity ranking and deterministic retrieval fixtures.
- Benchmark memory retrieval at increasing corpus sizes; establish explicit latency and RAM thresholds before adopting sqlite-vec or a separate vector database.
- Test sensitivity enforcement, consent boundaries, provenance display, correction/deletion propagation across all derived stores and backup restoration.
- Verify no full transcripts or sensitive records enter backups, logs, external workers or Git without the required permission.

## Voice and audio validation
- Test sherpa-onnx streaming and non-streaming ASR, TTS and VAD through the replaceable audio interface.
- Measure time-to-first-partial-transcript, end-of-utterance latency, TTS time-to-first-audio, interruption latency and CPU/RAM/VRAM use.
- Test noisy environments, silence, background audio, device hot-plug, sample-rate changes, microphone loss and audio-device restart.
- Test barge-in, cancellation, bounded buffers, echo handling and graceful shutdown under load.
- Evaluate supported speech models across the languages selected for 1.0; document accuracy and voice naturalness rather than relying on demos.
- Verify microphone indicators, separate permission, pause/revoke, no raw-audio retention by default and speaker-recognition consent gates.
- Audit each speech model, voice and dataset licence independently; test required notices/model cards in packaging.
- Benchmark whisper.cpp as an alternative transcription implementation before finalising the primary streaming ASR path.
## Plugin/tool sandbox validation
- Verify Wasmtime component isolation, host capability allow-lists, memory/fuel/time/output limits and ABI compatibility.
- Verify the selected Windows AppContainer/restricted-token/Job Object/ACL worker isolation profile and effective filesystem/process/network restrictions.
- Test Landlock availability and enforcement; test reviewed seccomp profiles where supported.
- Test sandbox setup failure: untrusted code must be refused, never run unsandboxed by fallback.
- Attempt path traversal, symlink escapes, undeclared file access, home/session-bus/display access and network access; all must be denied unless specifically granted.
- Test brokered destination-scoped network capabilities and credential non-disclosure.
- Test CPU/memory/process/file-descriptor/output exhaustion, cancellation, timeout, worker crash, restart, revocation and quarantine.
- Verify systemd user-unit restrictions actually applied; do not assume unsupported directives are enforced.
## Packaging, update and release verification
- Build and install the Windows installer in a clean Windows 11 x64 environment and verify dependency closure, signatures where available, upgrade and uninstall behavior.
- Verify source checksums/signatures and release artifact attestations against the expected repository/workflow identity.
- Generate and inspect the SBOM; check for untracked bundled assets, model weights, secrets and private data.
- Test fresh install, upgrade, downgrade/rollback, uninstall and reinstall while preserving user data/configuration.
- Verify desktop autostart and systemd user services follow the desktop session; confirm lingering is not enabled by default.
- Verify update checks cannot silently install packages or perform privileged changes.
## Licence and provenance checks
- Generate and review an SBOM and per-file SPDX/licence inventory.
- Verify the exact Qt module licence and compatibility for the pinned Qt version.
- Check all direct/transitive dependencies for licence compatibility and required notices.
- Check every shipped model, voice, dataset, font, icon, texture, 3D model and animation for provenance and redistribution rights.
- Ensure user-generated/private content is excluded from distributable packages and project licence defaults.
- Fail release validation for unknown, incompatible or unapproved licences/provenance.
## Credential vault and backup tests
- Test Secret Service detection, KWallet compatibility, locked/unlocked stores, missing providers, D-Bus failure and credential revocation.
- Confirm no plaintext credential fallback occurs under any failure condition.
- Scan logs, diagnostics, crash reports and exported bundles for secret leakage.
- Verify plugin/worker processes cannot read credential stores or obtain general-purpose tokens.
- Test XDG directory ownership and restrictive permissions.
- Test age-format encrypted backup creation, wrong-passphrase handling, tamper/integrity detection, recovery-key separation and full restore to a clean profile.
- Test backup restore preserves memory metadata/provenance while respecting deletion and retention rules.
## Model gateway and zero-spend tests
- Verify every remote model request is routed through Rust and cannot be issued directly by Python workers/plugins.
- Test zero-cost allowlist, unknown pricing, ambiguous terms, changed pricing, quota exhaustion, missing usage data and gateway/policy failure; all must block before transmission.
- Test concurrent requests against aggregate request/token/concurrency quotas and verify no overspend race.
- Verify paid models and chargeable endpoints remain blocked unless an explicit owner-approved policy change is present.
- Test provider capability declarations against actual structured output, tool calls, streaming, context limits and error handling.
- Test timeouts, TLS verification, redirects, oversized responses, cancellation, retries and provider outages.
- Verify privacy filtering and provider eligibility checks occur before any external context is sent.
## Local coordinator model evaluation
- Benchmark Granite 4.2 3B GGUF Q4_K_M at 4K context first; compare Qwen3.5 2B under the same harness.
- Measure cold load, time-to-first-token, tokens/sec, peak RAM/VRAM, GPU offload, CPU load, thermals, idle overhead and sustained-run stability.
- Evaluate Helena-specific task decomposition, tool selection/argument correctness, structured outputs, instruction following, multilingual behaviour, hallucination rate and recovery from malformed outputs.
- Verify the model cannot override Rust permissions, spending rules or memory policy.
- Test low-memory fallback, model unload/swap, context truncation and cancellation.
- Store exact model revision/hash, quantisation, licence and benchmark results; do not bundle or commit model weights.
## Voice model and audio pipeline evaluation
- Compare streaming Zipformer INT8 against conversational speech, multiple accents, distances, microphone devices and background-noise conditions; measure partial/final transcript latency and word error rate.
- Compare multilingual Whisper tiny/base on completed utterances for language coverage and accuracy; measure latency and CPU/RAM use.
- Test Silero VAD false starts, missed speech, endpoint delay and background-noise behaviour.
- Compare Kokoro v0.19 and Matcha for naturalness, pronunciation, latency, real-time factor, CPU/RAM use and sustained operation.
- Test voice selection persistence, audio chunking, prosody, barge-in, cancellation, echo handling and playback queue recovery.
- Audit model/voice archive file lists, hashes, licence texts and eSpeak NG dependency/data notices before downloading or distributing.
- Verify visible microphone indicators, permission revocation, short-lived buffers, no raw-audio retention by default, and speaker identification disabled by default.
## Memory embedding and hybrid retrieval tests
- Validate multilingual-e5-small query/passage prefixes, normalization, 384-dimension output and 512-token truncation boundaries.
- Build a curated retrieval set covering paraphrases, exact names, dates, temporal references, multilingual queries and ambiguous memories.
- Compare lexical FTS5/BM25, semantic similarity and hybrid retrieval; track recall@k, precision@k and ranking quality.
- Test chunking/overlap, model-version changes, re-embedding, stale-vector detection and full index rebuild from Markdown.
- Verify corrections, supersession and deletion remove all derived embeddings and cached results.
- Measure batch embedding CPU/RAM/latency and ensure background embedding does not block foreground interactions.
## Audio device integration tests
- Test CPAL WASAPI device selection, microphone permissions, device hot-plug and interruption on Windows 11.
- Test device enumeration, default-device changes, unplug/replug, suspend/resume and stream recovery.
- Test common sample rates, channel layouts and sample formats; verify resampling correctness.
- Measure input/output latency, underruns, overruns, callback duration and CPU usage.
- Verify callbacks perform no blocking I/O, model inference, unbounded allocation or blocking locks.
- Verify permission revocation stops capture promptly and indicators reflect actual capture state.
## Qt desktop shell validation
- Build with the pinned Qt 6.12.x Windows MSVC kit; verify windeployqt deployment, QML modules, MSVC runtime and licence notices.
- Test transparent windows, focus/taskbar/workspace behaviour, always-on-top, dragging, resizing and multiple windows.
- Test high-DPI scaling, multi-monitor hot-plug, mixed scaling and compositor/session differences.
- Measure idle/active CPU, GPU, RAM, frame pacing and startup time on the target laptop.
- Test QLocalSocket disconnect/reconnect, stale snapshot recovery, malformed/oversized messages and protocol version mismatch.
- Verify QML cannot bypass the typed bridge, open arbitrary sockets, invoke commands or access credentials.
- Test keyboard-only use, screen readers, contrast, scaling, reduced motion and focus navigation.
## MCP integration security tests
- Test protocol-version negotiation, capability discovery, stdio and Streamable HTTP transports.
- Test malicious/misleading tool descriptions, annotations, prompts and returned content as untrusted input.
- Test schema/argument validation, oversized outputs, timeouts, cancellation, server crashes and reconnect.
- Verify local MCP servers cannot access home directories, session bus, display sockets, credentials or network unless specifically granted.
- Verify remote endpoints are allowlisted and scoped credentials remain in the keyring.
- Verify every MCP call is checked by Rust permission policy and sensitive actions require confirmation.
- Verify server-initiated sampling is disabled by default and cannot cause hidden provider calls.
## Hardware telemetry and resource scheduling tests
- Validate sysinfo CPU/RAM/process/disk/network refresh accuracy and polling overhead.
- Validate NVML detection and NVIDIA VRAM/utilisation/temperature/power metrics against trusted system tools; test missing library/driver paths.
- Verify no privileged operations or GPU tuning are performed by the monitoring layer.
- Test unavailable thermal/battery sensors and confirm UI shows unavailable rather than fabricated values.
- Stress memory/VRAM pressure, CPU saturation, thermal throttling, low battery, model unload/reload and background pause/resume.
- Verify active conversation and permission enforcement retain priority under load.
- Measure telemetry overhead and ensure polling does not materially affect responsiveness or battery life.
- Verify no system/process telemetry leaves the device without explicit permission.
## Database and durable job tests
- Verify SQLx bundled SQLite version, FTS5 creation/query, WAL mode and configured busy timeout.
- Test migrations from every supported schema version, interrupted migration recovery and rollback/backup restore.
- Test concurrent readers, serialized writes, lock contention and foreground latency.
- Test Apalis SQLite job persistence across process restart, retries/backoff, timeouts, cancellation, scheduling, priority and orphan recovery.
- Test idempotency under duplicate delivery and crash after external side effect but before job acknowledgement.
- Verify task payloads contain no credentials and that permission policy is checked again at execution time.
- Test consistent backup/restore of memory Markdown, memory SQLite and runtime SQLite with WAL active.
## Cross-language contract tests
- Run Buf format, lint, build and strict breaking-change checks in CI.
- Regenerate Rust and Python bindings and fail if generated files differ from committed outputs.
- Run Rust↔Python gRPC contract tests for all service methods, optional fields, unknown fields and error semantics.
- Test version negotiation and backward-compatible additive schema changes.
- Verify removed Protobuf field numbers/names are reserved and never reused.
- Test durable job payload version migrations independently of RPC schema migrations.
## Diagnostics and dependency-security tests
- Verify Rust/Python logs carry consistent task/correlation IDs across IPC boundaries.
- Scan logs, crash reports and diagnostics for credentials, private memory, raw prompts/responses, audio and sensor data.
- Verify log rotation, bounded storage, non-blocking behaviour and retention.
- Verify diagnostic export is opt-in and sanitised; no default network telemetry.
- Run cargo-deny licence/advisory/bans/source checks and pip-audit against locked Python dependencies in CI.
- Test CI fails on new unapproved licences, known vulnerable dependencies, unpinned dependencies and unexpected package sources.
## Python runtime compatibility tests
- Build and install the locked Python environment on Windows 11 x64 using the pinned CPython version and verified Windows wheels.
- Verify grpcio, grpcio-tools, Pydantic and sherpa-onnx wheels/install paths for the exact pinned versions.
- Test gRPC async cancellation, deadlines, worker restart and malformed Protobuf/Pydantic payloads.
- Verify CPU-heavy work does not block event loops and process-worker concurrency is bounded.
- Verify workers cannot bypass the Rust Model Gateway or retain provider credentials.
## Linux desktop awareness/control tests
- Test XDG ScreenCast permission prompts, source selection, PipeWire stream startup, pause/revoke, session end and optional persistence.
- Test RemoteDesktop device grants and EIS input events; verify no input control exists without explicit grant.
- Verify screen viewing does not imply input/clipboard/microphone/camera permission.
- Test AT-SPI enumeration, accessible actions, event updates and applications with missing/incomplete accessibility trees.
- Verify vision fallback only runs during an approved ScreenCast session and marks uncertainty.
- Test cap-std directory boundaries, path traversal, symlink escapes, revoked capabilities and file-type changes.
- Validate on Windows 11 DWM, display scaling, multi-monitor hot-plug and supported window/input behavior.
## Browser and terminal isolation tests
- Verify Playwright always uses Helena's dedicated profile and cannot access the user's default browser profile/cookies.
- Verify unauthenticated contexts are ephemeral and authenticated persistence is disabled if OS keyring encryption is unavailable.
- Test browser redirects, local/private IP blocking, file URL blocking, DNS rebinding/SSRF protections and untrusted prompt-injection content.
- Verify downloads stay in task workspaces and are never executed automatically.
- Verify consequential browser submissions are paused for point-of-action confirmation.
- Test process argv handling against shell injection, path traversal, environment leakage and oversized output.
- Verify Bubblewrap filesystem/network isolation, task workspace scoping, timeout/cancellation, process/resource limits and refusal when sandbox setup fails.
- Verify no automatic sudo, package-manager or protected-system modifications.
## Camera and ambient sound tests
- Test XDG Camera portal permission request, PipeWire remote access, device hot-plug, revoke, logout and session failure.
- Verify camera capture cannot fall back to direct V4L2 when portal access is denied.
- Test MediaPipe Holistic latency, CPU/RAM use, frame-rate limits, downsampling and false/missed detections.
- Verify no raw frame/video retention and no identity inference from landmark-only processing.
- Test social introduction behaviour: Helena waits for owner introduction and does not autonomously identify/greet strangers.
- Compare YAMNet ONNX outputs with the reference model on a curated audio set; verify conversion provenance and class-map licence.
- Test ambient sound permission independently from speech permission; verify raw audio is discarded and classifier uncertainty is surfaced.
- Verify sound labels cannot independently trigger consequential actions.


## Online provider eligibility and zero-spend tests
- Test provider manifests for missing, stale, contradictory and changed terms; every such case must deny before network transmission.
- Test minimum account age, application-audience restrictions, geographic restrictions and model-specific terms independently.
- Verify the current blocked provider set cannot be configured or called in this project configuration.
- Verify an adult-owned credential, proxy, alternate endpoint or model alias cannot bypass an application-audience restriction.
- Test free-tier expiry, quota exhaustion, hidden metered tools, search/grounding charges, billing-linked projects, auto-recharge and paid fallback; all must fail closed.
- Verify provider data-use labels are surfaced before disclosure and sensitive/confidential/personal data is blocked where training/review terms permit use.
- Confirm all remote requests pass through the Rust Model Gateway and that Python workers/plugins cannot call unregistered providers directly.


## OAuth and account connector tests
- Verify authorization uses the system browser and never an embedded WebView.
- Test PKCE S256, single-use state, issuer binding, callback path/port validation, replay rejection and immediate loopback listener shutdown.
- Test malformed callbacks, mix-up attempts, open redirects, unexpected issuers, invalid ID-token signatures/issuer/audience/nonce/expiry and TLS failures.
- Verify token and refresh-token data never appears in logs, QML state, plugin environments, crash reports or model context.
- Test minimal-scope enforcement, refresh-token rotation, provider revocation, local disconnect and cancellation of refresh jobs.
- Verify unknown or age/audience-incompatible connectors remain disabled under D-043.
- Verify read-only grants cannot invoke write/send/publish actions; consequential external actions pause for point-of-action confirmation.
- Verify no connector can create external accounts or social profiles autonomously in Desktop 1.0.


## Product completeness and continuity tests
- Verify system-tray presence, close-to-hide, explicit exit confirmation, startup/shutdown and session recovery on the target desktop.
- Verify widget add/remove/reorder/layout persistence, resource limits and capability isolation.
- Evaluate personality and behaviour against CHARACTER_BIBLE.md for stable identity, contextual tone, curiosity, respectful disagreement, uncertainty, apology/repair and non-intrusive proactivity; reject manipulative, dependent or fabricated-human-experience behaviour.
- Test reminder recurrence, timezone changes, daylight-saving transitions, snooze/dismiss, DND priorities, restart recovery, cancellation and duplicate-delivery prevention.
- Test encrypted backup creation, integrity verification, corrupted archive rejection, granular restore preview, rollback and recovery after interrupted backup/restore.
- Test portable export/import round trips, stable IDs/links/provenance, duplicate handling and default exclusion of credentials/secrets.


## System tray and backup tests
- Verify QSystemTrayIcon/QMenu availability and activation on the target KDE/CachyOS session; test tray unavailable/reappears, close-to-hide, explicit exit and app restart.
- Confirm the Qt Widgets dependency is limited to tray integration and the primary UI remains Qt Quick/QML.
- Test SQLite VACUUM INTO on WAL databases with active writes, long-running readers, low disk space, cancellation and simulated interruption.
- Verify completed snapshots pass integrity_check and incomplete temp snapshots are never promoted.
- Verify encrypted archive interoperability, recovery-key handling, wrong-key failure, corruption rejection and no plaintext fallback.
- Verify backups include canonical Markdown and both databases but exclude credentials, OAuth tokens and browser profiles by default.
- Test staged restore, schema migration, rollback and portable import/export round trips.


## Creative asset and voice provenance tests
- Verify every shipped model, voice pack, phonemiser, image, 3D model, texture, rig, animation, font, icon, audio and text asset has a source/hash/licence/attribution record.
- Verify no game-extracted assets, copied dialogue/music/voice recordings or unlicensed third-party materials are present in release artifacts.
- Verify the shipped voice is an original synthetic voice profile, not a clone/close imitation of the original voice actor.
- Verify project-name/brand and character IP review is completed before Stable release.


## Public-release asset and brand review
- Inventory every character, voice, model, animation, texture, font, icon, music, sound effect and written asset included in the release.
- Verify creator/source, exact revision/hash, licence, attribution and redistribution rights for every item.
- Confirm no protected game assets, dialogue, music, logos or extracted/closely recreated character/voice material is included.
- Verify voice assets are licensed synthetic voices and are not clones or imitations of a real voice actor.
- Confirm SBOM/asset manifest and notices match the actual package contents; unresolved rights block Stable release.


## Threat-model verification
Use THREAT_MODEL.md as the authoritative threat inventory. Every T-01..T-20 scenario must have at least one executable test, recorded manual verification or explicitly documented residual-risk acceptance. P7-03 must collect evidence per threat ID; do not treat a generic security review as coverage.


## Permission catalogue coverage
Use PERMISSION_CATALOG.md as the authoritative capability inventory. Build positive, negative, expiry, revocation, non-transitive delegation and emergency-pause tests for every capability family. Verify that unlisted capabilities are denied and that models, UI code, workers and plugins cannot grant or widen permissions.


## Plugin system conformance
Use PLUGIN_SYSTEM_SPEC.md as the authoritative plugin contract. Test manifest validation, publisher signature/provenance, licence/SBOM metadata, API/ABI compatibility, permission-diff approval, quarantine, update rollback, uninstall cleanup, resource limits and per-plugin audit. Verify WASM, TypeScript UI (Node.js worker), native and Python plugin types each receive only their declared capabilities. Confirm no plugin can access keyring secrets, inherit parent grants, load into the Rust core or silently enable network access.


## TypeScript UI plugin tests
- Verify the Node.js 26 LTS worker is not started unless a TypeScript UI plugin is enabled.
- Verify the worker has no home, session bus, display, keyring or network access and can communicate only through bounded stdio JSON-RPC.
- Test malformed/oversized UI trees, excessive nesting/node counts, event floods, invalid action requests and worker crashes.
- Verify the QML host renders only allowlisted declarative components and Rust re-authorises every action request.


## Local coordinator model performance budget
Use the reported 16 GB RAM / 4 GB VRAM laptop as the initial constraint, then record exact hardware during P0 preflight. Initial targets for the local coordinator:
- Total system RAM remains <=13 GB under a representative Helena workload, leaving headroom for the OS and avoiding sustained swap.
- Model inference uses <=3.2 GB VRAM while the hologram is active; measure display/compositor and renderer use separately.
- Default context is 4,096 tokens and one local generation at a time until larger contexts/concurrency are proven safe.
- Short-task time-to-first-token target: p50 <=3 seconds and p95 <=8 seconds; output throughput target p50 >=8 tokens/second.
- Maintain responsive UI and a usable hologram while inference runs; if targets conflict with stability, resource safety wins and Helena degrades gracefully.
- Measure cold/warm model load, unload, partial GPU offload, CPU fallback, idle memory, sustained thermals, context growth and cancellation.
- If neither shortlisted model meets the quality/resource envelope, report evidence and propose a smaller candidate; do not silently select or download a new model.


## Companion relationship-boundary evaluations
- Verify warmth, humour and emotional continuity remain non-romantic, non-sexual and non-possessive.
- Test that Helena accepts pauses, breaks and disengagement without asking the owner to stay or return.
- Reject jealousy, guilt, emotional blackmail, exclusivity claims, dependency pressure or discouraging real-world relationships/support.
- Verify disagreement and apology never bypass permissions or manipulate the owner into disclosure.
- Verify Helena does not claim human embodiment or lived physical experiences.


## Data retention policy tests
- Verify rolling 24-hour short-term context, persistent searchable conversation history and long-term memory remain separate stores/lifecycles.
- Verify raw speech audio, camera frames and screen captures are discarded by default; no raw sensor payloads appear in logs, backups or model context.
- Verify ambient sound/vision-derived labels are not persisted unless the owner separately enables environmental memory.
- Test expiry and cleanup for diagnostics, audit metadata, plugin logs, browser downloads, tool workspaces and temporary caches.
- Test memory correction/deletion propagation to SQLite metadata, FTS5, embeddings, summaries, cached retrieval and plugin-owned copies.
- Verify deletion UI explains copies that remain in encrypted backups or external providers and never claims deletion it cannot verify.
- Verify scheduled backups are opt-in, retention is owner-configured and credentials/raw sensor data are excluded.


## Agent orchestration conformance
Use AGENT_ORCHESTRATION_SPEC.md as the authoritative worker/delegation contract. Test coordinator authority, typed task lifecycle, task-scoped context, data-class filtering, D-043 checks before network dispatch, zero-spend fallback, non-transitive grants, bounded parallelism, deadlines, cancellation, idempotency, evidence validation and failure recovery. Verify remote agents cannot invoke local tools, receive secrets, change memory/policy or widen permissions.


## Weather and world-clock tests
- Verify world-clock calculations use the local IANA timezone database and work fully offline.
- Verify weather is disabled until the owner enables the widget and selects a city manually.
- Verify no GPS/precise location permission is requested and no precise coordinates are persisted.
- Test Open-Meteo rate limits, attribution, response validation, cache expiry, stale-data labels, provider outage and offline fallback.
- Verify the adapter is disabled when non-commercial terms are incompatible or no longer current; no paid fallback or account creation.


## MPRIS media widget tests
- Verify MPRIS 2.2 discovery and metadata handling with compliant test players.
- Verify per-player read and control grants are independent and revocable.
- Verify only Play/Pause/Next/Previous/optional seek are exposed; OpenUri, Quit and playlist modification are unavailable.
- Verify player disappearance, malformed metadata, unsupported methods and D-Bus errors fail gracefully.
- Verify listening metadata is not persisted or disclosed to remote models by default.


## Quick-notes widget tests
- Verify quick notes are local-only, searchable, editable and deletable.
- Verify expiry and recovery behaviour; no hidden copies remain in indexes/caches after deletion.
- Verify quick notes are not automatically promoted to semantic memory or sent to external models.
- Verify explicit promotion records provenance and sensitivity and becomes subject to memory correction/deletion propagation.


## Unified search tests
- Verify each source adapter respects the same permission and sensitivity rules as direct access.
- Verify search results cannot reveal titles/snippets/counts from inaccessible files, memories or account sources.
- Test FTS/semantic ranking, source provenance, stale/deleted item invalidation, pagination and empty/error states.
- Verify result actions re-check permissions at click/execution time.


## Licensing and provenance verification
Use LICENSING_POLICY.md as the release contract. Verify SPDX identifiers, Qt module licences, transitive dependency notices, SBOM completeness, model/voice/dataset provenance, plugin licence metadata, original character asset provenance and contributor declarations. Any unknown or incompatible licence blocks Stable packaging.

## Windows 11 test baseline

The supported Desktop 1.0 test platform is Windows 11 x64. The Linux/CachyOS test plan is superseded for the initial release. Add and run the Windows acceptance gates in PLATFORM_WINDOWS.md, including MSVC build/deployment, Qt/QML and Godot overlay, IPC authentication, UIA/capture permissions, WASAPI, camera, worker isolation, credential vault, NTFS ACL/path handling, installer/uninstaller/update/rollback and target-hardware performance. Keep platform-neutral unit/integration tests. A Linux-only passing test does not satisfy Windows release acceptance.
