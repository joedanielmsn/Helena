# Helena Coding Standards

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


## General
- Follow approved specifications, architecture contracts and ADRs. If ambiguous or contradictory, stop and ask.
- Prefer simple modular designs; avoid premature abstractions and unnecessary microservices.
- Keep interfaces typed, explicit, versioned and documented.
- Keep changes reviewable; preserve existing behaviour unless the task explicitly changes it.
- Never silently remove requirements, features, tests, documentation or safeguards.

## Repository
- Inspect Git status, branch and history before edits; never overwrite owner work.
- Use task branches/worktrees for parallel work; one writer per shared file/schema/interface.
- Do not force-push, rewrite shared history or bypass review protections without approval.
- Commit coherent changes with task IDs and descriptive messages.
- Exclude secrets, credentials, private memories/vaults, user files, model weights and unlicensed assets.
- Keep generated artifacts out of source unless explicitly required.

## Security and permissions
- Deny by default; enforce policy in trusted code, not prompts.
- Separate read/create/edit/execute/move/delete/share/transmit/sensor/settings permissions.
- Validate untrusted model, agent, plugin, browser and tool output.
- Use safe APIs and parameterised operations; never interpolate untrusted text into shell commands.
- Apply timeouts, resource limits, cancellation and bounded retries.
- Never expose credentials in logs, errors, prompts, fixtures or commits.
- Sandboxing is defence in depth; document residual risk.
- Do not weaken security/privacy controls without owner approval.

## Privacy and data
- Minimise collection, retention and external disclosure.
- Keep private memory and credentials out of Git.
- Online workers receive only task-specific, minimised, authorised context.
- Redact sensitive log values.
- Sensor use must be visible, separately permissioned, pausable and revocable; no raw audio/video retention by default.
- Document data location, purpose, retention, deletion and export.

## Reliability and resources
- Handle errors explicitly; never claim success without verification.
- Use bounded retries, cancellation and idempotency where applicable.
- Checkpoint long tasks and prevent duplicate external actions.
- Validate configuration and persisted data at boundaries.
- Provide graceful degradation and recovery paths.
- Measure before optimising; respect CPU/RAM/VRAM/disk/network/battery/thermal limits.
- Owner activity takes priority; avoid unbounded models or agents.
- Benchmark on the actual target laptop.

## Dependencies and licences
- Pin versions and record provenance.
- Review maintenance, vulnerabilities, transitive dependencies and licence compatibility.
- Maintain SBOM and notices.
- Audit model weights, datasets, voices, fonts, artwork and icons separately from source-code licences.
- No unknown binaries, system-wide installs or chargeable dependencies without approval.

## Tests and documentation
- Add regression tests with behaviour changes.
- Test denial/error paths as well as success paths.
- Use synthetic/disposable test data; never destructive-test live user files/accounts.
- Document public interfaces, configuration, data formats and operational assumptions.
- Never weaken tests just to make CI green without explanation and approval.

## AI/agent contributions
- Treat generated code and agent outputs as untrusted until reviewed, built and tested.
- Verify API/version/security/licence claims against authoritative sources.
- Give workers only task-required access; review their changes and evidence.

## Definition of done
Scope met; tests and acceptance criteria evidenced; security/privacy/resource impact reviewed; docs updated; changes committed and recoverable; no concealed blockers.


## Multi-language codebase
- Multiple languages are permitted when each has a clear subsystem responsibility and measurable benefit.
- Avoid adding a language for convenience in one small feature if it creates disproportionate build, security, packaging or maintenance burden.
- Every language boundary must have documented schemas/contracts, ownership, error handling, versioning and tests.
- Keep hot-path interfaces efficient and minimise unnecessary serialization/process hops.
- Maintain consistent formatting, linting, dependency pinning, security scanning and CI coverage for every language.


## Rust core requirements
- Rust owns trusted core responsibilities and the authoritative permission boundary.
- Keep unsafe code exceptional; isolate it, document the invariant/safety argument and require review.
- Use Rustfmt and Clippy in CI; deny or explicitly justify important lint exceptions.
- Pin and audit dependencies; review licences and security advisories.
- Use typed errors and explicit cancellation/timeouts; avoid panics as routine control flow in production paths.
- Test permission decisions, state transitions, concurrency, recovery and resource limits.


## Tokio and asynchronous Rust requirements
- Use Tokio for asynchronous runtime services; do not introduce a second async runtime without an approved ADR and a compelling interoperability reason.
- Never perform unbounded CPU-heavy work or blocking system calls directly on Tokio worker threads.
- Bound spawned tasks, queues, blocking work and external concurrency.
- Propagate cancellation and enforce operation deadlines/timeouts.
- Design for backpressure and graceful shutdown; avoid detached tasks with unclear ownership.
- Prefer structured task ownership and explicit error propagation over panics or silent task failure.
- Test cancellation, overload, timeout, shutdown and recovery behaviour.

## IPC and API contract standards
- Define backend service contracts in shared proto3 .proto files; never hand-maintain separate Rust and Python message definitions.
- Generate and validate bindings as part of CI; enforce Protobuf compatibility checks and never reuse deleted field numbers.
- Use gRPC for backend service calls. Every call must have a deadline, bounded message sizes, explicit cancellation behaviour and typed error mapping.
- Use streaming only when justified; respect flow control and implement bounded queues/backpressure.
- Use JSON-RPC 2.0 only for the narrow Qt/renderer presentation bridge over QLocalSocket. Validate every method and payload against versioned schemas; include request IDs and protocol version.
- The UI gateway is not trusted to authorise privileged actions. Re-check every command in the Rust policy engine.
- Linux sockets must be filesystem-backed under a private per-user runtime directory with restrictive permissions; validate peer credentials where available. Do not use abstract UDS for privileged APIs.
- Do not expose internal gRPC endpoints to public networks. External services use outbound HTTPS provider adapters.
- Never log credentials, tokens, private prompts, raw sensor data or sensitive payloads. Log safe metadata and security-relevant decisions.
- Persist durable jobs and state in the database; RPC delivery is not durable storage.
- Keep transport behind interfaces so Windows named pipes and future platform transports can be added without changing business logic.

## Python worker standards
- Python workers are untrusted, replaceable workers; Rust owns central planning, permissions, memory policy, spending limits and final task authority.
- Use CPython asyncio and grpc.aio for internal service communication; pin compatible dependencies and generate Protobuf bindings from shared schemas.
- Never block the asyncio event loop with CPU-heavy or blocking work. Use bounded process pools or separately supervised workers.
- Bound worker concurrency, queues, memory, execution time and external API calls. Propagate cancellation and deadlines.
- Use uv, pyproject.toml and committed uv.lock; use isolated environments and never mutate the system Python environment; use the project-managed Windows virtual environment.
- Do not introduce a general-purpose agent framework as an authority for orchestration, permissions or memory. Prefer small explicit adapters.
- Validate untrusted JSON/configuration at ingress; use Protobuf as the canonical internal service contract.
- Test worker crash/restart, cancellation, overload, dependency failure and graceful shutdown.

## Local inference service standards
- Run llama.cpp inference as a separately supervised llama-server process; do not embed model inference in the Rust core or Python worker event loops.
- Bind only to a local interface/private local transport; never expose the inference endpoint to the LAN or public internet by default.
- The Rust core owns process lifecycle, health checks, resource budgets, model selection and access policy.
- Enforce model-specific context, parallelism, GPU offload and memory limits. Avoid loading multiple large models concurrently on the 4 GB VRAM target unless benchmarks demonstrate safe headroom.
- Treat model files, templates, metadata and outputs as untrusted inputs; verify provenance and record model name, revision, quantisation and licence.
- Do not assume a model's licence follows the inference engine's licence.

## Memory storage and retrieval standards
- Markdown memory records are canonical user data; never store them in the Git repository or package them into releases.
- Use stable record IDs and explicit metadata for type, timestamps, provenance, confidence, importance, sensitivity, retention/status, tags and supersession.
- Treat SQLite indexes as derived and rebuildable. Keep the Rust memory service as the controlled writer and enforce transactional index updates.
- Use FTS5 for lexical retrieval; parameterise all SQL and validate FTS query syntax.
- Use SQLite WAL only on local filesystems; do not place the database on network filesystems. Keep transactions short and checkpoint deliberately.
- Store embeddings with the embedding model identifier/version and dimensions. Never compare vectors produced by incompatible embedding spaces.
- Keep vector search behind an interface; do not add a separate database or extension until benchmark thresholds justify it.
- Deletion/correction must remove or update Markdown records, FTS entries, vectors, caches and derived summaries; provide integrity checks.
- Importance never overrides sensitivity or consent. Preserve provenance, confidence and revision history. Do not retain full transcripts by default.
- Backups must capture a consistent SQLite state and the complete Markdown memory tree; test restore and index rebuild.

## Voice and audio standards
- Keep microphone capture, playback, permissions, visible recording indicators and retention policy outside speech-model code.
- Use sherpa-onnx behind a replaceable Rust-owned audio inference interface; do not couple application logic to one model architecture.
- Use bounded audio buffers, streaming backpressure, cancellation, barge-in and explicit device lifecycle management.
- Do not persist raw audio by default. Any optional recording/transcription retention must be visible, purpose-limited and permission-controlled.
- Do not enable speaker identification/verification by default; require explicit informed consent and provide immediate pause/revocation.
- Track model, voice, dataset provenance and licence separately from the engine licence. Preserve required model cards and attribution notices.
- Do not bundle a speech model or voice until its licence and training-data provenance have been reviewed.
## Plugin and tool security requirements
- Never load third-party/native plugin code into the Rust core process.
- Every tool/plugin operation must be authorised by the Rust policy engine at execution time with exact capability and resource scope.
- Default-deny filesystem, network, process, credential, session-bus, display, microphone, camera and device access.
- Prefer the versioned Wasmtime/WASM capability API for new community plugins.
- Run native/Python workers out-of-process with verified Bubblewrap isolation; add Landlock and reviewed seccomp filters where supported.
- Never silently fall back to unsandboxed execution when kernel features or sandbox setup fail.
- Keep secrets in trusted connectors/vault; never pass general credentials to plugin workers.
- Treat signatures as provenance/integrity evidence, not proof of safety.
- Separate plugin installation, activation, permission grants and updates; support revocation and quarantine.
- Bound CPU, memory, process count, file descriptors, disk, output, concurrency and wall-clock time.
## Packaging and update standards
- Keep PKGBUILD source inputs pinned and verified with checksums/signatures where available; never remove verification merely to make a broken source build pass.
- Declare runtime/build dependencies accurately and use standard Arch filesystem locations.
- Never include user memory, credentials, private files, model weights or voice assets in source packages by default.
- Produce an SBOM and build provenance for release artefacts; verify expected repository/workflow identity and digest.
- Treat attestations as provenance evidence, not proof of safety.
- Never silently invoke privileged package installation, alter protected OS files or replace running binaries.
- Preserve user data/configuration during upgrades and provide tested rollback/uninstall procedures.
- Do not enable systemd user lingering automatically.
## Licensing and provenance standards
- Use GPL-3.0-or-later for Helena application source and CC BY-SA 4.0 for project documentation, subject to final repository audit.
- Never apply Helena's project licence to user-generated/private content or third-party assets/models/voices/datasets by assumption.
- Every bundled asset and model must have recorded creator/source, version/hash, licence, attribution requirements and redistribution permission.
- Audit exact Qt module licences; do not combine GPLv3 application code with GPLv2-only components without a verified compatible licence path.
- Use SPDX identifiers where appropriate and maintain complete third-party notices/SBOM.
- Contributors retain copyright; no copyright assignment or CLA is required.
- Do not require DCO sign-offs until a privacy-conscious contribution process is approved; never demand public personal information without a clear, documented need.
- Reject dependencies/assets with unknown or incompatible licences from release builds.
## Credential and private-data handling
- Store external credentials only in the OS credential store through the trusted Rust vault abstraction.
- On Linux use freedesktop Secret Service; verify KWallet and other provider behaviour.
- Fail closed: never write credentials to plaintext config, environment files, logs or database columns as a fallback.
- Keep raw credentials inside trusted core/provider connectors; plugins/workers receive only scoped brokered operations.
- Use restrictive permissions for XDG data/config/state directories; do not claim this protects against same-user malware.
- Never log secrets, auth headers, private memory payloads or decrypted backup contents.
- Use age-format encryption for backups containing private data; store recovery keys/passphrases separately and test restoration.
- Do not implement cryptographic primitives or key derivation manually; use vetted, maintained implementations and reviewed parameters.
## AI provider and zero-spend requirements
- All remote model calls pass through the Rust-owned Model Gateway.
- Python workers cannot independently route to providers or persist general provider credentials.
- Default-deny remote calls; allow only explicitly reviewed providers/models whose cost is verified as zero for the intended use.
- Unknown/ambiguous pricing, changed terms, missing usage data, quota exhaustion or policy failure must block before network transmission.
- Enforce local request/token/concurrency quotas; do not trust provider-reported costs as the sole spend control.
- No model, agent, tool or plugin may change spending policy or approve chargeable use.
- Apply privacy filtering and provider eligibility/age terms before external disclosure.
- Use strict TLS validation, bounded responses, timeouts, cancellation and redirect restrictions for provider HTTP.
## Memory embedding standards
- Generate embeddings locally through the Rust memory service; do not send memory text to external embedding APIs by default.
- Use the selected E5 query/passage prefixes exactly and normalize consistently.
- Store model revision/hash, dimension, normalization and chunker version with every embedding set.
- Treat embeddings as derived data; corrections, supersession and deletion must propagate to vectors and indexes.
- Never allow semantic retrieval to bypass sensitivity, permissions or provenance checks.
- Do not silently truncate long records; chunk within the model token limit and version the chunker.
## Real-time audio callback standards
- Audio callbacks must be bounded and real-time safe.
- Never perform inference, file/network I/O, blocking locks, unbounded allocation or blocking logs inside callbacks.
- Transfer audio through bounded preallocated/ring buffers to worker threads.
- Device availability does not grant microphone permission; permission and visible capture state remain in Rust policy.
## Qt/QML shell standards
- Keep C++ as a thin host/adapter; business logic and permissions remain in Rust.
- Keep QML declarative and presentation-focused; do not perform blocking I/O or expensive loops on the UI thread.
- QML accesses core only through the narrow typed facade; never open arbitrary sockets, execute shell commands or access secrets.
- Use CMake and qt_add_qml_module; centralise theme tokens and reusable accessible components.
- Avoid Qt Quick 3D; Godot owns the hologram renderer.
- Audit and record the exact licence for every Qt module/version; do not assume a uniform Qt licence.
## MCP integration standards
- Use the official Rust rmcp SDK only at the external integration boundary.
- Do not use MCP for internal Helena IPC.
- Treat tool descriptions, annotations, prompts, resources and outputs as untrusted.
- Validate schemas, arguments, response sizes, timeouts and cancellation.
- Re-authorise every tool call through Rust at execution time.
- Local MCP servers run sandboxed with sanitized environment, no general credentials and network denied by default.
- Remote MCP endpoints require explicit connection approval and Rust-controlled network policy.
- Never enable server-initiated model sampling by default.
## Resource monitoring and scheduling standards
- Use targeted, bounded telemetry polling; keep long-lived sysinfo instances and refresh only needed metrics.
- Treat missing/unavailable sensors explicitly; never invent or silently substitute values.
- Use NVIDIA NVML in read-only mode for telemetry; do not change fan curves, power limits or clocks.
- Keep vendor-specific GPU APIs behind a stable provider interface.
- Enforce resource budgets and priority scheduling in Rust, not in AI models or plugins.
- Bound concurrency, queues, memory/VRAM, CPU, deadlines and retries; support cancellation and pause/resume.
- Keep telemetry local and avoid transmitting process/system inventory by default.
## Database and durable job standards
- Use SQLx as the single Rust SQLite access layer; do not add rusqlite alongside it without an explicit dependency/linkage review.
- Use bounded pools, WAL mode, short transactions and controlled write concurrency.
- Never hold a database write transaction while awaiting model/network/tool work.
- Require FTS5 and test the actual bundled SQLite build.
- Use versioned migrations; keep SQLx offline query metadata synchronised when using macros.
- Use Apalis SQLite for durable jobs, but keep task meaning, policy and permissions in Helena's Rust core.
- Job payloads must be typed/versioned and contain IDs/references rather than credentials.
- All retried external side effects require idempotency keys and duplicate-suppression safeguards.
- Back up SQLite databases consistently with WAL state and canonical Markdown records.
## Protobuf and generated contract standards
- Shared .proto files are the single source of truth for cross-language gRPC contracts.
- Use Buf format/lint and breaking-change checks in CI.
- Use versioned package namespaces and never reuse field numbers or removed field names.
- Generate Rust with tonic-prost-build and Python with grpcio-tools using pinned versions.
- Never manually edit generated code; CI must detect stale generated outputs.
- Version durable job payloads independently from RPC message schemas.
## Logging and dependency-security standards
- Use structured logs with task/correlation IDs; redact secrets and private content at source.
- Never log raw prompts/responses, memory text, credentials, auth headers, raw audio or sensor payloads.
- Use non-blocking rolling file output with bounded retention.
- Keep diagnostic logs separate from activity timeline and security audit records.
- Diagnostic export is opt-in and sanitised; no external telemetry by default.
- Run cargo-deny and pip-audit in CI; pin lockfiles and use frozen installs.
- Treat dependency scanners as known-issue detectors, not proof of package trustworthiness.
## Python worker standards
- Pin CPython 3.14 GIL-enabled and commit uv.lock.
- Use asyncio/grpc.aio for internal service concurrency; never block the event loop with CPU-heavy work.
- Validate worker/model payloads with Pydantic 2.x while keeping Protobuf as the cross-language contract.
- Do not create parallel FastAPI endpoints for internal gRPC services.
- Keep worker processes few, supervised and fault-isolated; bound CPU/process pools.
- Python workers must call remote models through the Rust Model Gateway and cannot store general provider credentials.
## Desktop awareness and filesystem capability standards
- Use XDG portals for screen capture and remote input; never bypass compositor consent with hidden input injection.
- Screen capture, input control and clipboard are separate, visible and revocable capabilities.
- Prefer AT-SPI semantic UI access over screenshots; treat app-provided UI text as untrusted.
- Use cap-std directory capabilities for scoped file operations; avoid unrestricted filesystem paths in tools/plugins.
- Re-check permissions at execution time and defend against path traversal/symlink escapes.
- Stop capture/control immediately on revocation, pause, logout or session termination.
## Browser and process execution standards
- Use Playwright in a dedicated browser profile; never attach to the user's default browser profile or import its cookies.
- Do not persist authenticated browser state unless OS keyring-backed storage is verified; otherwise use ephemeral sessions.
- Treat page content, DOM snapshots and downloads as untrusted; never auto-execute downloads.
- Require confirmation for consequential external submissions, messages, publishing or purchases.
- Spawn processes with explicit executable + argv; do not interpolate model output into shell strings.
- Run commands in Bubblewrap task sandboxes with cap-std file capabilities, sanitised environment, bounded output/time/resources and cancellation.
- Never invoke sudo automatically or modify system packages/protected files without explicit approval.
## Camera and ambient-audio standards
- Acquire Linux camera access through the XDG Camera portal and authorised PipeWire remote; never bypass consent with direct V4L2 access.
- Camera and ambient-sound recognition are separate opt-in capabilities with visible indicators and immediate revocation.
- Process bounded/downsampled frames locally; do not retain raw frames/video by default.
- Treat face/pose/hand landmarks as uncertain observations; do not infer identity, health, emotion or intent as facts.
- Do not profile strangers. Familiar-person recognition stays disabled until a separate consent/privacy approval.
- Ambient sound event classification must not be used as the sole basis for consequential actions; discard raw audio by default.


## Remote provider eligibility and data disclosure
- A remote provider is unavailable until its dated, source-linked manifest passes account-age, application-audience, regional, model-term, pricing, quota, retention, human-review and training-use checks.
- Fail closed on unknown, stale, contradictory or incompatible terms before network transmission.
- Never automate account creation, misstate age, bypass age checks, route through proxies to evade restrictions or use an adult's credentials to work around an application-audience restriction.
- No paid fallback, auto-recharge, billing activation or over-quota charge. Unknown charge triggers mean deny.
- Private memory, personal files, credentials, account content and sensor data are local-only by default; external payloads must be task-scoped, minimised and explicitly authorised.
- Never send sensitive/confidential/personal data to providers whose unpaid-tier terms allow product-improvement use or human review.


## OAuth and account connector standards
- Use Authorization Code + PKCE S256 through the system browser; never embed provider login pages in a WebView.
- Bind each callback to a one-time state, expected issuer and exact loopback callback; shut down the callback listener immediately after completion.
- Do not use implicit/password grants, scrape login forms, collect account passwords or import browser cookies.
- Store access/refresh tokens only in the OS credential vault; never log, export, expose to QML/plugins or include in model context.
- Request minimum scopes; keep read, write, send and publish capabilities separate and revocable.
- Validate each connector's age/audience/region/terms/privacy manifest under D-043 before enabling it.
- Require owner confirmation at the point of sending messages, publishing, contacting people or other consequential external actions.
- Do not autonomously create external accounts or social profiles in Desktop 1.0.


## Backup and recovery standards
- Never copy only the main SQLite database file while WAL state may be active.
- Use a documented consistent snapshot method; verify completion and integrity before promotion.
- Keep incomplete backup files in a temporary state and discard them after interruption.
- Encrypt backups using the approved age-format adapter; never invent custom cryptography or silently fall back to plaintext.
- Keep credentials, OAuth tokens, browser profiles and API keys out of backups by default.
- Restore into staging, validate, preview and retain a rollback point before replacing live data.


## Original character and creative asset provenance
- Public Helena releases must use original character design, models, rigs, animations, textures, writing, music and voice assets, or assets with explicit compatible redistribution rights.
- A broad aesthetic reference does not grant rights to reproduce protected game characters, dialogue, music, logos, extracted assets or voice performances. Do not trace, extract, bundle or closely recreate protected source material.
- Do not clone or closely imitate a real voice actor or other person's voice. Use properly licensed synthetic voices and keep the voice selection owner-controlled.
- Every shipped asset/model/voice records creator, source URL or origin, exact version/hash, licence, attribution and redistribution rights. Unknown or incompatible provenance blocks Stable release.
- Run the public-release IP/brand checklist before packaging; unresolved rights are release blockers.


## Permission implementation reference
PERMISSION_CATALOG.md is authoritative for capability names, risk levels, default states, scope semantics and confirmation rules. Do not create undocumented capability shortcuts. Every permission check must identify principal, resource, operation, purpose, data class and grant; recheck immediately before execution. Grants never propagate implicitly to child agents or plugins.


## Data retention and deletion
DATA_RETENTION_POLICY.md is authoritative for default retention, storage location, raw sensor handling, backups and deletion propagation. Do not persist raw audio/video/screen frames by default. Separate conversation history from long-term memory. Sensitive memory requires explicit permission. Canonical-record deletion must invalidate SQLite/FTS/embeddings/caches and report copies that remain in backups or external services.


## Licensing and contribution requirements
LICENSING_POLICY.md is authoritative for code, documentation, dependency, model, voice, dataset, plugin and creative-asset licensing. Use SPDX identifiers, preserve upstream notices, pin dependencies and block unknown/incompatible provenance. Do not relicense user data or third-party model assets under Helena's code licence. Contributions require a rights/provenance declaration but no copyright assignment or CLA.

## Windows-first coding requirements

For Desktop 1.0, all new platform code must target Windows 11 x64 and remain behind explicit platform interfaces. Use Rust MSVC, PowerShell-compatible scripts, native path APIs, Windows ACLs, Job Objects and Windows process APIs as appropriate. Do not add Linux-only dependencies to the Windows core path. Use Windows UI Automation, user-authorized capture, CPAL/WASAPI, Windows media-session APIs and Credential Manager/DPAPI adapters as specified in PLATFORM_WINDOWS.md. Never assume POSIX permissions, XDG paths, UDS, systemd or shell syntax. Security isolation must be verified on Windows; do not claim Bubblewrap/Landlock/seccomp coverage on Windows.
