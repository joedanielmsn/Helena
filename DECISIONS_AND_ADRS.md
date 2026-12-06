# Helena Decisions and Architecture Decision Records

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


## Governance
Product requirements are recorded in PROJECT_SPECIFICATION.md, FEATURE_LIST.md and CHARACTER_BIBLE.md. Technical selections and their validation gates are recorded below. The owner delegated research and technical selection to ChatGPT during planning; Hermes is an implementation executor and must not reopen or replace selected architecture without evidence and owner approval. Each ADR records rationale, trade-offs, licence/security/privacy impact, validation evidence and reversal path. Keep superseded decisions and link replacements.

## Confirmed decisions index
| ID | Decision | Status |
|---|---|---|
| D-001 | Helena Desktop first; future OS exploration deferred, no base distribution selected | Superseded in part by D-055; Desktop-first remains |
| D-002 | CachyOS/Linux first target | Superseded by D-055 for Desktop 1.0; historical Linux-port direction retained |
| D-003 | Modular architecture and explicit versioned interfaces | Confirmed |
| D-004 | One local central coordinator; online specialist models/agents | Confirmed |
| D-005 | Hybrid local-first memory; Markdown canonical records, SQLite indexes; Obsidian optional | Selected direction |
| D-006 | Copyleft project direction: GPL-3.0-or-later code; CC BY-SA 4.0 documentation | Selected direction; final provenance audit pending |
| D-007 | Stable and Experimental release channels only | Confirmed |
| D-008 | Dedicated replaceable holographic renderer | Confirmed |
| D-009 | Central permission enforcement outside model authority | Confirmed |
| D-010 | Zero spending without explicit owner approval | Confirmed |
| D-011 | Feature-rich Helena Desktop 1.0 baseline | Confirmed |
| D-012 | GitHub primary project tracker; owner may request ChatGPT review | Confirmed |
| D-013 | Hermes handles implementation; major architecture/system changes and spending require owner approval | Confirmed |
| D-014 | Owner-reported ASUS TUF A15, Ryzen 7 170 (verify exact identifier), 16 GB RAM, RTX 3050 Laptop 4 GB VRAM | Reported; target preflight pending |
| D-015 | Rust core runtime | Selected |
| D-016 | Tokio async runtime | Selected |
| D-017 | Protobuf/gRPC backend; JSON-RPC local UI/renderer bridges | Selected |
| D-018 | CPython workers with asyncio/grpc.aio; no framework owns orchestration | Selected |
| D-019 | llama.cpp/llama-server with GGUF local inference | Selected |
| D-020 | Markdown canonical memory + SQLx/SQLite FTS5; no separate vector DB by default | Selected |
| D-021 | sherpa-onnx local speech toolkit | Selected |
| D-022 | Godot 4 separate-process holographic renderer | Selected direction; prototype pending |
| D-023 | Wasmtime/WASM plus Bubblewrap/Landlock/seccomp layered isolation | Wasmtime retained; Linux sandbox layers superseded for Windows Desktop 1.0 by D-055 |
| D-024 | CachyOS/Arch PKGBUILD; signed release provenance/attestations | Superseded for Windows Desktop 1.0; retained only as a possible future Linux packaging direction |
| D-025 | GPL-3.0-or-later source; CC BY-SA 4.0 docs; contributor copyright retained | Selected direction; full audit pending |
| D-026 | Secret Service/keyring credentials; age-format encrypted backups | Linux keyring direction superseded for Windows Desktop 1.0; use Windows vault adapter per D-055 |
| D-027 | Rust Model Gateway; fail-closed zero-spend policy | Selected |
| D-028 | Granite 4.2 3B Q4_K_M primary benchmark; Qwen3.5 2B comparison | Shortlist; production model pending benchmark |
| D-029 | Zipformer streaming ASR, multilingual Whisper fallback, Silero VAD; Kokoro multilingual TTS primary benchmark and Matcha alternative | Selected direction; exact voice/model licence and pronunciation tests pending |
| D-030 | fastembed-rs + multilingual-e5-small embeddings | Selected direction; retrieval evaluation pending |
| D-031 | CPAL 0.18.x audio I/O; PipeWire preferred on Linux | CPAL retained; Windows WASAPI backend is the Desktop 1.0 target per D-055 |
| D-032 | Qt 6.12.x + thin C++17 host + Qt Quick/QML; Qt Widgets only for QSystemTrayIcon/QMenu | Selected direction; target/GTK4 comparison pending |
| D-033 | Official Rust rmcp MCP client for external tool servers | Selected |
| D-034 | sysinfo + optional NVML; Rust-owned resource scheduler | Selected direction; target validation pending |
| D-035 | SQLx 0.9.x + bundled SQLite; Apalis SQLite durable jobs | Selected direction; integration validation pending |
| D-036 | Buf schema governance; Tonic/Prost and grpcio-tools generation | Selected |
| D-037 | tracing/structlog diagnostics; cargo-deny/pip-audit security checks | Selected |
| D-038 | CPython 3.14 GIL-enabled + uv lockfile | Selected |
| D-039 | XDG portals + PipeWire/EIS; AT-SPI; cap-std | Superseded for Windows Desktop 1.0; Windows UIA/capture adapters per D-055 |
| D-040 | Playwright Python dedicated Chromium; Tokio process + Bubblewrap/cap-std | Playwright retained; Windows worker isolation replaces Linux sandbox layers for Desktop 1.0 |
| D-041 | XDG Camera portal + PipeWire; MediaPipe Tasks for local pose/hand/face landmarks | Superseded for Windows Desktop 1.0; permissioned Windows capture adapter required |
| D-042 | YAMNet ONNX + ONNX Runtime CPU for opt-in ambient sound classification | Selected direction; model/provenance validation pending |
| D-043 | Dated provider eligibility/data-use manifests; fail-closed age, audience, region, pricing and privacy policy | Confirmed; compliant provider allowlist pending review |
| D-044 | FreeLLMAPI as optional OpenAI-compatible upstream router behind Rust Model Gateway | Candidate only; security and provider-policy feasibility pending |
| D-045 | OAuth Authorization Code + PKCE S256 via system browser; scoped/revocable connector grants | Selected architecture; connector-specific reviews pending |
| D-046 | llama.cpp/llama-server as supervised local inference runtime; Rust retains all policy authority | Selected; target performance and security validation pending |
| D-047 | Godot Mobile renderer initial hologram profile; Compatibility fallback; Forward+ only if justified | Selected starting profile; Windows 11 overlay/compositor and resource prototype pending |
| D-048 | Markdown canonical memory + SQLite FTS5/BM25 and exact local vector ranking; RRF hybrid retrieval; no vector DB/extension by default | Selected direction; recall/rebuild evaluation pending |
| D-049 | sherpa-onnx audio stack; Kokoro multilingual TTS primary benchmark, English Kokoro comparison, Matcha alternative; voice assets individually licensed | Selected direction; pronunciation/voice and target tests pending |
| D-050 | SQLx-executed SQLite VACUUM INTO snapshots; age-format encryption behind a reviewed adapter | Selected direction; crash/WAL/performance and crypto validation pending |
| D-051 | Original Helena character/voice/creative assets with complete provenance; no redistributed game assets or voice cloning | Confirmed release policy; final brand/IP review pending |
| D-052 | TypeScript UI plugins run as isolated Node.js 26 LTS workers; WASM components remain a separate portable plugin runtime | Selected direction; worker/sandbox/UI conformance pending |
| D-053 | Weather widget uses local world clock and optional Open-Meteo non-commercial API adapter with manual city selection and CC BY attribution | Selected direction; current terms and offline/cache tests pending |
| D-054 | Use MPRIS 2.2 over the session D-Bus for opt-in local media metadata and basic playback controls | Superseded for Windows Desktop 1.0; retained as historical Linux-port decision |
| D-055 | Windows 11 x64 first platform; preserve Rust/Qt/Godot architecture and use Windows-native adapters | Confirmed; see PLATFORM_WINDOWS.md and Windows prototype gates |

## Remaining ADR validation map
| ADR | Area | Current status |
| ADR-001 | Project licensing and contribution provenance | D-025 selected direction; complete exact dependency/asset audit before shipping |
| ADR-002 | Core/runtime/language/toolchain | D-015, D-016, D-018, D-038 selected |
| ADR-003 | Qt desktop shell | D-032 selected direction; Qt/GTK4 target prototype pending |
| ADR-004 | Holographic renderer | D-022 and D-047 selected directions; Godot Mobile/Compatibility target prototype pending |
| ADR-005 | Local inference and coordinator model | D-019 and D-046 selected; D-028 model benchmark pending |
| ADR-006 | Speech and audio | D-021, D-029, D-031, D-042, D-049 selected; exact voice assets and target tests pending |
| ADR-007 | Memory and Obsidian integration | D-020, D-030, D-048 selected; recall/rebuild evaluation pending; Obsidian optional |
| ADR-008 | IPC and schema governance | D-017, D-036 selected |
| ADR-009 | Tool/plugin security and desktop control | D-023, D-033, D-039, D-040, D-041 selected; sandbox/portal tests pending |
| ADR-010 | Packaging, updates and rollback | D-024 selected direction; PKGBUILD validation pending |
| ADR-011 | CI, dependency security and release integrity | D-024, D-036, D-037 selected; CI implementation pending |
| ADR-012 | Credential storage and encrypted backups | D-026 selected direction; KWallet/restore validation pending |
| ADR-013 | Remote model-provider eligibility, audience and privacy | D-027 and D-043 confirmed; compliant provider allowlist empty pending review |
| ADR-014 | Account connector OAuth/OIDC architecture | D-045 selected; service-specific API/terms reviews pending |
| ADR-015 | Backup snapshot, encryption and portability | D-026 and D-050 selected direction; implementation/security validation pending |
| ADR-016 | Original character, voice and creative asset provenance | D-051 confirmed; public-release brand/IP review pending |
| ADR-017 | TypeScript UI plugin worker and declarative UI contract | D-052 selected; sandbox/ABI validation pending |
| ADR-018 | Weather/world-clock widget and data provider | D-053 selected; non-commercial eligibility and terms recheck required |
| ADR-019 | Local media-control widget | D-054 selected; MPRIS player compatibility pending |

## ADR template
### ADR-NNN: [Title]
- Status: Proposed / Accepted / Rejected / Superseded
- Date:
- Owner approval:
- Related requirements/tasks:

**Context:**  
**Constraints/evaluation criteria:**  
**Options and evidence:**  
**Decision:**  
**Rationale/trade-offs:**  
**Security/privacy/licence review:**  
**Migration and reversal plan:**

## ADR governance and completion rule
The selected directions are recorded in D-015 through D-050. A validation-pending ADR is not an invitation for Hermes to choose a replacement: Hermes must run the prescribed test, record exact versions/results and report pass/fail. If a material requirement fails, stop that workstream and ask the owner/ChatGPT to review the evidence and decide whether to amend the ADR. No silent substitutions. Mark an ADR Accepted for release only when its stated validation gates, licence review and evidence are complete.


## Desktop framework research update — 2026-12-06
**Selected implementation direction; target validation pending.** Qt 6.12.x with Qt Quick/QML is the chosen primary desktop-shell direction. Reasons: mature declarative animated UI, native desktop toolkit, C++ integration, and a cleaner separation from the Rust core than embedding all product UI in a webview. Tauri remains viable but its Linux WebKitGTK/NVIDIA rendering caveats are a notable risk for the target laptop. GTK 4 is a strong Linux-native alternative. Slint is promising but needs more validation for the required desktop-window behaviours.

Qt licensing is module-specific. GPLv3-only Qt modules may fit the intended copyleft direction, but the exact module set and all transitive dependencies must be audited. Do not assume all Qt modules share one licence.

Before accepting ADR-003 for Desktop 1.0, run the Windows 11 prototype on the actual target machine and NVIDIA driver. Validate transparent alpha windows, always-on-top, click-through/input regions, multi-monitor/scaling, animation/GPU use, accessibility, packaging, startup/recovery and exact dependency licences. Compare Qt with at least one alternative. Capture measurements and reproducible evidence.

Official research links:
- Qt Quick/QML: https://doc.qt.io/qt-6/qtquick-index.html
- Qt licensing: https://doc.qt.io/qt-6/licensing.html
- Tauri Linux graphics: https://tauri.app/develop/debug/linux-graphics/
- GTK Wayland/opacity: https://docs.gtk.org/gtk4/wayland.html and https://docs.gtk.org/gtk4/method.Widget.set_opacity.html
- Slint API/licensing: https://docs.slint.dev/latest/docs/slint/reference/window/window/ and https://github.com/slint-ui/slint/blob/master/LICENSE.md


## Owner decision — 2026-12-06
The owner approved Qt 6 with Qt Quick/QML as the desktop-shell direction. For Windows Desktop 1.0, validate the Windows 11/NVIDIA/window-manager acceptance tests in PLATFORM_WINDOWS.md; the older CachyOS prototype notes apply only to a possible future Linux port or exact Qt-module/dependency licence audit. Keep ADR-003 open until those checks are evidenced. Retain at least one alternative for comparative prototype testing.


## Confirmed owner decisions

### D-015 rationale and boundaries
Owner selected Rust for Helena's core runtime. It will own lifecycle, central orchestration authority, permission/policy enforcement, resource management, trusted tool boundaries, typed contracts and platform integration. This does not mean all components must use Rust. Python remains the AI/intelligence candidate, Qt/QML is the approved leading desktop-shell candidate, and the holographic renderer remains separate and replaceable. Async runtime, IPC, FFI/bindings and crate choices remain open ADR-level decisions. Keep unsafe code exceptional, minimal, isolated, documented and reviewed.



### D-016 rationale and boundaries
Owner approved Tokio as the Rust core's async runtime. Use it for async scheduling, timers, I/O and network services. CPU-heavy work must not block async worker threads; use bounded blocking execution or dedicated workers. Define concurrency limits, cancellation, deadlines, backpressure and graceful shutdown. This decision does not require every function to be async. Validate selected Tokio ecosystem crates, licences, maintenance and compatibility before adoption.


### D-017 rationale and boundaries
The owner delegated technology selection and approved autonomous research/selection. The selected architecture is:
- Canonical backend contracts: proto3 Protobuf.
- Rust backend RPC: Tonic on Tokio.
- Python worker RPC: official gRPC Python runtime and generated bindings.
- Linux local transport: filesystem-backed Unix domain sockets.
- Qt/QML and renderer bridge: JSON-RPC 2.0 over QLocalSocket/QLocalServer, served by a narrow Rust-owned gateway.
- External model APIs: HTTPS/HTTP provider adapters, never direct exposure of internal gRPC services.

This avoids a bespoke backend RPC protocol while avoiding gRPC client dependencies in the UI and renderer. The gateway is not a security authority; every privileged action returns to the Rust policy engine. UDS paths must be in a private per-user runtime directory, use restrictive permissions and peer-credential checks where supported. Windows later uses named-pipe transport with current-user ACLs. Durable task state belongs in persistent storage, not transient RPC streams. Validate performance, compatibility, reconnection, cancellation, backpressure and shutdown on target hardware before 1.0.


### D-018 rationale and boundaries
The owner delegated technology selection. Rust remains the central coordinator and permission authority. Python is limited to AI adapters, specialist integrations and skills. Use stable gRPC AsyncIO for Protobuf service contracts; keep blocking/CPU-heavy work off the event loop and use bounded process workers. Start with a small managed worker service and split only for a demonstrated isolation/dependency/resource reason. Avoid a general agent framework as a source of truth for planning, permissions, memory or model routing. Use Pydantic selectively for untrusted JSON/config validation, not as a replacement for Protobuf. Use uv with pyproject.toml and a committed lockfile; do not pollute system Python. Exact interpreter minor version is selected after compatibility checks.

### D-019 rationale and boundaries
Select llama.cpp as the initial local inference runtime, using its standalone llama-server process and GGUF models. It supports CPU and GPU inference, quantized weights, configurable GPU layer offload, OpenAI-compatible API endpoints, parallel decoding and continuous batching. The server is supervised by the Rust core and exposed only through a local-only endpoint; Python and Rust clients use a provider-neutral model adapter. This fits a modest VRAM target better than assuming a full model must reside entirely on GPU. The exact model, quantisation, context length, GPU offload and concurrency are hardware benchmark outcomes, not fixed assumptions. Model weights have independent licences and must be reviewed individually; the MIT licence of llama.cpp does not license model weights.


### D-020 rationale and boundaries
Use private, human-readable Markdown records as the canonical portable memory representation; SQLite is a rebuildable index and metadata/query store, not the only copy of memory. The Rust memory service owns writes and index consistency. Use FTS5 for lexical search and WAL for local reader/writer concurrency, with one controlled writer queue. Store embeddings in SQLite with model/version metadata and start with exact similarity search for a bounded corpus; add a vector extension or dedicated vector store only when benchmarks justify it. Obsidian may be used as an optional external editor but is not a runtime dependency. Preserve provenance, confidence, sensitivity, importance, retention, version/supersession links and deletion propagation. Do not save full conversation transcripts by default. Backups include the Markdown tree and a consistent SQLite backup, including WAL state as appropriate.


### D-021 rationale and boundaries
Use sherpa-onnx for the first local audio pipeline because it covers streaming/non-streaming ASR, TTS, VAD and related tasks, supports Linux and Rust/Python APIs, and is Apache-2.0. Keep audio capture, permission indicators and retention policy in Helena's own trusted layers. Do not select specific speech models or voice assets until quality, latency, language coverage, resource use and individual licences are evaluated. whisper.cpp remains an alternative transcription benchmark/fallback. Piper is not selected as the default engine: its current code is GPL-3.0-or-later, its maintainers are seeking help, and each voice has separate dataset/licence obligations. Speaker recognition remains off by default and requires explicit informed consent.
## Renderer decision update — 2026-12-06

### D-022 rationale and boundaries
Select Godot 4 as the leading renderer for Helena's separate 3D hologram process. Its documented feature set includes Linux/X11/Wayland transparent windows, always-on-top, polygon mouse passthrough, focus controls, screen-reader support and built-in 3D animation facilities. Use GDScript for ordinary scene/animation/presentation logic. Avoid adding C# or C++ absent measured need. The renderer is presentation-only and cannot own personality, memory, planning, permissions, tools, credentials or sensor policy. Rust supervises it and provides validated state/animation commands.

Use JSON-RPC 2.0 over an authenticated loopback WebSocket endpoint for Godot-to-Rust gateway communication. Bind only to loopback, use an ephemeral port and per-launch random capability token, validate every message, enforce payload/concurrency limits, and expose no remotely reachable listener. Qt continues to use QLocalSocket. Renderer restart must not interrupt core conversation; on reconnect, request a fresh presentation snapshot.

Godot is MIT-licensed, but its bundled third-party components and all character assets, models, animations, textures, fonts and audio require separate notices/licence review. Bevy remains a possible future replacement; custom Vulkan is rejected as unnecessary for 1.0. ADR-004 remains conditional on transparent overlay, compositor, click-through, multi-monitor, performance, recovery, IPC and accessibility tests on the actual CachyOS/NVIDIA setup.
## Plugin and tool sandbox decision — 2026-12-06

### D-023 rationale and boundaries
The Rust permission engine remains the sole authority. Prefer Wasmtime and a small versioned capability-based host API for new third-party plugins. Do not expose ambient filesystem, network, process, credential, desktop-session or sensor access. Apply bounded execution/memory/output/concurrency budgets.

Native/Python plugins run out-of-process in Bubblewrap namespaces with minimal read-only runtime, task-scoped writable workspace, no home/session-bus/display access by default, and network disabled by default. Add Landlock where supported and reviewed seccomp filters where available. Probe and verify effective restrictions; if required isolation cannot be established, refuse untrusted execution rather than silently running unsandboxed. systemd user services may manage lifecycle/restarts/cgroups, but systemd documentation notes limitations for some sandbox features in user services; it is not the sole security boundary.

All network use is brokered and destination-scoped; credentials remain in trusted connectors. File access is narrowly scoped and path-validated. Plugin signatures prove provenance/integrity, not safety. Install, enable, permission grant and update are separate operations. Plugins cannot load into the Rust core process. Prototype exact runtime/ABI, kernel support and sandbox profiles on CachyOS before release.
## Deployment and release-integrity decision — 2026-12-06

### D-024 rationale and boundaries
Windows 11 is the first supported target, so use a native Windows installer for Desktop 1.0. Linux packaging is deferred. Follow Arch packaging conventions for dependencies, filesystem layout, checksums and source signature verification where available. Keep model weights and voice/assets out of the base package and manage their licences/provenance separately.

Use GitHub Actions for clean release builds, SBOM generation and GitHub artifact attestations. Verify expected repository/workflow identity and artifact digests. Attestations prove provenance, not security. Initial install and system package changes require explicit user action. Helena may notify and prepare verified updates but must not silently install packages or modify protected OS files. Use package-manager-managed updates and document rollback.

Launch through user-controlled desktop autostart; supervise background components with systemd user services where appropriate. Do not enable lingering by default; background services should normally follow the desktop session. AppImage/Flatpak and other platforms remain future compatibility work after native 1.0 is stable.
## Project licence and contribution policy — selected direction

### D-025 rationale and boundaries
The owner prefers copyleft. Use GPL-3.0-or-later for Helena application code. This works with Qt modules used under LGPLv3 or GPLv3, but not automatically with GPLv2-only components; audit the exact Qt module and dependency licence choices. Use CC BY-SA 4.0 for project documentation. Original shipped creative assets may use CC BY-SA 4.0 only where the contributor has rights and explicitly agrees. Never apply project licences to user-generated/private content or third-party models/assets by default.

Contributors retain copyright; no assignment or CLA. Keep provenance and licence declarations for all contributions. Do not require DCO sign-offs until a privacy-conscious process is defined, because DCO 1.1 states public contribution records, including submitted personal information, may be retained indefinitely. Use SPDX identifiers and a complete licence inventory/SBOM. Do not ship unclear-provenance assets. Final licence files follow the repository and dependency audit. This is an engineering recommendation, not legal advice.
## Credential vault and backup encryption decision — 2026-12-06

### D-026 rationale and boundaries
Use the freedesktop Secret Service API on Linux, with KDE KWallet compatibility on the target desktop, accessed through the Rust `keyring` crate after version/licence review. Future Windows/macOS implementations use native credential-store backends. No plaintext fallback if the credential service is missing or locked. Secrets stay in trusted core/provider connectors; plugins and general workers use brokered operations only. Never log secrets or decrypted private content.

Use restrictive XDG data/config/state directory permissions. Do not claim this protects against malicious processes already running as the same user. Use age format for encrypted backup archives with user-controlled passphrase or recipient encryption; never store the only recovery key in the same backup. The Rust age crate is documented as pre-1.0/beta, so its use as a core dependency is not approved without further maturity review; choose a vetted compatible implementation or CLI. Test locked keyrings, provider absence, revocation, encrypted backup integrity and restore.
## AI provider routing and zero-spend decision — 2026-12-06

### D-027 rationale and boundaries
Keep provider registry, model routing, credentials access, quotas, retries and spending policy in the trusted Rust core. Use Tokio-compatible reqwest for provider HTTPS calls. Python workers request model operations through versioned gRPC; they do not store general provider credentials or independently bypass routing. Use HTTPX for other authorised Python HTTP integrations.

Provider-neutral adapters declare and test each model's capabilities. OpenAI-compatible interfaces are used only where documented and tested. Remote model calls default to blocked. Permit only providers/models whose pricing is explicitly verified as zero for the intended usage. Unknown/ambiguous pricing, changed terms, uncertain billing, quota exhaustion, missing usage data or policy failure blocks the request before transmission. Enforce local quotas and audit usage; never trust provider-reported cost alone. Spending changes require explicit owner approval and cannot be initiated by agents/plugins. Apply privacy filtering and current provider eligibility/age terms before external disclosure.

LiteLLM was evaluated but not selected for 1.0 because a separate proxy duplicates the Rust gateway and adds configuration/operational complexity. Reconsider if provider breadth materially warrants it.
## Local coordinator model shortlist — 2026-12-06

### D-028 rationale and boundaries
Granite 4.2 3B is the primary benchmark candidate because its official model card lists reasoning, tool calling, agentic workflows and multilingual dialogue, and IBM publishes an official GGUF distribution for llama.cpp. Q4_K_M is approximately 2.24 GB. Begin with a 4,096-token context and adaptive CPU/GPU offload; do not assume full GPU residency on the reported 4 GB VRAM laptop. Initial targets are <=13 GB total system RAM, <=3.2 GB model VRAM with the hologram active, p50/p95 short-task TTFT of <=3/8 seconds and p50 output throughput >=8 tokens/second; these are measured targets, with stability and OS headroom taking priority.

Qwen3.5 2B is a smaller Apache-2.0 comparison candidate with published tool-use evaluations, but its official model card frames intended use primarily as prototyping/research, so it is not assumed suitable for production coordination. Evaluate both using Helena-specific tool, planning, permission, instruction-following, multilingual, latency and resource tests. No production default is locked until target-machine evidence exists. Model weights are downloaded only after user selection and are never committed to Git.
## Voice model shortlist — 2026-12-06

### D-029 rationale and boundaries
Use the documented sherpa-onnx streaming Zipformer English INT8 model as the primary low-latency ASR candidate. It is English-only and trained on LibriSpeech, so test conversational speech, accents and noise. Use a small multilingual Whisper model as a non-streaming fallback for completed utterances/language coverage. Use Silero VAD locally for speech segmentation. For TTS, benchmark Kokoro 82M English v0.19 through sherpa-onnx as the quality/multi-speaker candidate and Matcha English LJSpeech as the smaller fallback. Let the user select a speaker; do not hardcode a voice identity or clone real people.

Kokoro weights/voicepacks are Apache-2.0, but eSpeak NG phonemisation/data has a separate GPLv3 licence. Audit all files in the actual archive and include correct notices; do not attribute one licence to an entire archive without verification. Rust owns mic permission, visible indicator, buffers, retention, VAD/ASR/TTS lifecycle, barge-in and cancellation. No raw-audio retention by default; speaker identification remains off unless explicitly enabled with informed consent.
## Memory embedding runtime and model — 2026-12-06

### D-030 rationale and boundaries
Use fastembed-rs (Apache-2.0) to run ONNX embeddings inside the Rust-owned memory service. Use intfloat/multilingual-e5-small (MIT), 384 dimensions, 512-token maximum and support for about 100 languages (with low-resource language quality caveats). Prefix stored chunks with `passage: ` and queries with `query: `; normalize consistently. Keep SQLite FTS5/BM25 as the lexical retrieval path and store vectors/version metadata in SQLite. Start with bounded exact similarity ranking; no separate vector DB or vector extension until benchmarks justify it. Embeddings are derived data and must follow canonical-record correction/deletion. Test chunking, multilingual retrieval, CPU/RAM, stale-vector invalidation and rebuild.
## Audio device I/O decision — 2026-12-06

### D-031 rationale and boundaries
Use CPAL as the cross-platform audio input/output abstraction. On Windows validate CPAL's WASAPI backend and device lifecycle; Linux audio backends are future-port concerns. CPAL 0.18 adds native PipeWire and PulseAudio backends. Keep audio callbacks real-time safe and minimal; transfer samples through bounded preallocated buffers to worker threads. Never run inference, blocking I/O, network requests or heavy processing in the callback. Device availability is not microphone permission; Rust's permission/audio state machine owns consent and visible indicators. Test device changes, suspend/resume, formats, latency and fallbacks.
## Qt desktop shell implementation direction — 2026-12-06

### D-032 rationale and boundaries
Use Qt 6.12.x for the prototype. Keep C++17 limited to bootstrap, native desktop/window integration and the local IPC bridge. QML owns presentation and ephemeral view state only. Initial modules: Core, Gui, Qml, Quick, QuickControls2, QuickLayouts, Network and Widgets. Qt Widgets is used only for the stable C++ QSystemTrayIcon/QMenu integration; the product UI remains QML. Use QApplication for the Qt host. Use CMake and qt_add_qml_module. Avoid Qt Quick 3D (Godot is the renderer), Qt GRPC/HTTP Server/QML Compiler/Lottie/Timeline and unnecessary modules. QML talks only to a narrow typed C++ facade; QLocalSocket carries JSON-RPC 2.0 to Rust. Rust remains the sole permission/state authority.

Prefer Qt modules under LGPLv3, but audit each exact module/version; some Qt modules are GPLv3-only or offer GPLv2 choices. Do not assume the entire Qt distribution shares one licence. Prototype transparent windows, focus/taskbar/workspaces, DPI/multi-monitor, GPU use, accessibility and IPC reconnect on CachyOS/NVIDIA; compare an alternative before final ADR acceptance.
## External tool interoperability decision — 2026-12-06

### D-033 rationale and boundaries
Use MCP as the external integration protocol only. Internal component communication remains Protobuf/gRPC, QLocalSocket JSON-RPC and renderer WebSocket JSON-RPC. Use the official Rust `rmcp` SDK with a reviewed stable release and negotiated protocol versions. Support local stdio and remote Streamable HTTP transports. MCP server metadata, tool descriptions/annotations and outputs are untrusted; validate schemas, arguments, response sizes, timeouts and cancellation. Every tool call passes the Rust permission engine at execution time.

Local MCP servers run inside the selected Wasmtime/Bubblewrap sandbox with sanitized environment, no general credentials, no home/session/display access and no network by default. Remote servers connect only through approved Rust network policy; use current MCP authorization/OAuth requirements where applicable and store scoped credentials in the OS keyring. Connection, installation and capability grants are separate actions. Existing grants can cover routine tasks; sensitive/high-impact actions still require confirmation. Disable server-initiated sampling by default. Exposing Helena as an MCP server is deferred beyond 1.0 pending separate security review.
## Hardware telemetry and resource manager decision — 2026-12-06

### D-034 rationale and boundaries
Use sysinfo for CPU/RAM/process/disk/network/component metrics and keep one long-lived instance with targeted refreshes. Use nvml-wrapper for optional NVIDIA VRAM/utilisation/temperature/power/clock telemetry; it loads NVML at runtime and does not require CUDA Toolkit. Use read-only queries only. Missing driver/sensor information must degrade gracefully and be shown as unavailable. Add AMD SMI as a future adapter, not a 1.0 dependency.

Rust owns resource policy. Prioritise core/active conversation and permission checks, owner foreground work, active voice/hologram, background agents, then maintenance. Bound concurrency and memory/VRAM use; start with one local generation; pause/throttle background work under pressure; checkpoint before unload/reload. Telemetry remains local and is not sent externally by default.
## Database driver and durable job queue decision — 2026-12-06

### D-035 rationale and boundaries
Use SQLx consistently rather than mixing rusqlite and SQLx, avoiding duplicate SQLite FFI/linkage complexity and keeping database operations asynchronous with Tokio. Use separate memory and runtime SQLite files, WAL mode, small bounded pools, short transactions and a controlled write path. Require FTS5 and verify it in CI/startup. Use SQLx versioned migrations and keep offline query metadata current if query macros are used.

Use Apalis SQLite for persistent background jobs, retries, scheduling, priority, idempotency and orphan recovery. Apalis executes jobs; Helena's Rust core still owns task graphs, permission checks, agent policy and result validation. Job payloads are typed/versioned references, not credentials. External side effects require idempotency keys and explicit approval/outbox handling. No Redis or external broker for 1.0. Test crash/restart recovery, duplicate suppression, migration/backup/restore and WAL consistency.
## Protobuf schema governance decision — 2026-12-06

### D-036 rationale and boundaries
Keep shared .proto files as the single source of truth. Use Buf CLI v1.x for lint, format, compile and strict breaking-change detection in CI. Use versioned packages (for example, helena.core.v1); never reuse field numbers or names. Generate Rust bindings with pinned tonic-prost-build and Python bindings with pinned grpcio-tools. Generated files are not manually edited; CI regenerates and checks freshness. No Buf Schema Registry account or remote plugin is required for local development.
## Observability and dependency-security tooling — 2026-12-06

### D-037 rationale and boundaries
Use structured, correlated local logs with non-blocking rolling file output. Do not log raw prompts/responses, private memories, credentials, auth headers, raw audio or sensor payloads. Logs are separate from the user activity timeline and security audit events. Diagnostic export is opt-in and sanitised; no telemetry is transmitted by default.

Run cargo-deny for Rust licences/advisories/bans/sources and pip-audit for Python known vulnerabilities. Pin Cargo.lock and uv.lock; use locked installs. Scanners do not prove a dependency is safe, so retain provenance review and sandboxing.
## Python worker runtime decision — 2026-12-06

### D-038 rationale and boundaries
Use CPython 3.14 GIL-enabled because published Windows x86-64 wheels are available for grpcio and sherpa-onnx, and Pydantic/uv support the baseline. Pin the patch version and lock dependencies with uv. Use asyncio/grpc.aio for internal workers and Pydantic 2.x for payload validation. Protobuf remains the cross-language contract. Do not add FastAPI for internal APIs already served by gRPC. Do not use free-threaded Python by default. Keep worker process count small and isolate native speech/ML workloads where appropriate. PydanticAI is optional experimental tooling only; it cannot own provider routing, permissions or spend policy.
## Historical Linux desktop awareness and control research — future port only

### D-039 rationale and boundaries
Prefer standard desktop permission/accessibility systems. Screen capture uses XDG ScreenCast and PipeWire with a user-authorised session, visible indicator, selected sources, opt-in persistence and immediate revocation. Semantic UI access uses AT-SPI via Rust `atspi`; prefer accessible names/roles/actions over screenshots. Input uses XDG RemoteDesktop and EIS, with user authorisation; viewing and input control are separate capabilities. Clipboard is separately authorised.

Use cap-std directory capabilities for scoped filesystem operations; no unrestricted paths for plugins or model-generated tool code. Validate symlink/path traversal and re-check access at execution time. Prefer XDG standards; a KDE/KWin adapter is allowed only behind a replaceable window-manager interface for operations not covered by standards. No hidden input injection or silent screen capture.
## Browser and terminal automation decision — 2026-12-06

### D-040 rationale and boundaries
Use Playwright Python with bundled Chromium in a supervised worker. Never attach to or import the user's default browser profile. Use ephemeral contexts for unauthenticated work and a dedicated Helena profile for authenticated work after explicit sign-in/grants. Persistent auth state is allowed only if bundled Chromium's OS keyring integration is verified; otherwise disable persistent authenticated storage. Downloads go to task workspaces and are never auto-executed. Browser navigation is restricted by default; page content is untrusted; consequential external actions require point-of-action confirmation.

Use tokio::process::Command with executable + argv, never model-built shell strings. Commands run in task-scoped Bubblewrap sandboxes with cap-std filesystem capabilities, sanitised environment, bounded output/time/resources and cancellation. New executables, network, system package changes, privileged operations and writes outside the workspace require separate grants. Never invoke sudo automatically.
## Camera awareness decision — 2026-12-06

### D-041 rationale and boundaries
Use the XDG Camera portal to request camera access and consume the authorised PipeWire remote through the Rust PipeWire bindings. Do not bypass portal consent with direct V4L2 access. Use MediaPipe Tasks in the Python 3.14 worker for local holistic landmarks and coarse presence/posture/gesture/head orientation. No raw frame/video retention by default; bounded frame rate/resolution and visible, revocable camera indicator. Landmark results are uncertain and must not be presented as factual emotion/health/intent. No stranger profiling. Familiar-person recognition remains disabled by default and requires a separate explicit decision, informed consent from enrolled people, local-only processing and privacy review.

**Compatibility research:** PyPI currently publishes CPython 3.14 Linux x86_64 wheels for grpcio 1.86.0 and grpcio-tools 1.86.0. MediaPipe Tasks' official setup guide lists Python 3.9–3.14 and Linux x86_64 with glibc >=2.28. This supports the selected Python 3.14 direction, subject to a clean uv install and import/worker smoke test on the actual CachyOS machine. Sources: https://pypi.org/project/grpcio/1.86.0/ ; https://pypi.org/project/grpcio-tools/ ; https://developers.google.com/edge/mediapipe/solutions/setup_python


## Environmental sound recognition decision — 2026-12-06

### D-042 rationale and boundaries
Use a provenance-verified ONNX conversion of YAMNet with ONNX Runtime CPU in a bounded worker. It processes roughly 0.975-second windows and its class scores are not calibrated probabilities. Use results only as uncertain low-stakes observations; never trigger consequential actions from a sound label alone. Ambient-sound listening is a separate opt-in microphone capability from voice conversation. Discard raw audio by default. YAMNet model/code are Apache-2.0; AudioSet class map is CC BY-SA 4.0 and needs a separate notice. Compare ONNX output with the reference model and audit conversion provenance before use.


## Online model-provider eligibility and disclosure policy — 2026-12-06

### D-043 rationale and boundaries
The Rust Model Gateway must evaluate more than price. Each provider/model manifest records account-age requirements, permitted application audience (including restrictions on services likely accessed by under-18s), geography, model-specific terms, pricing and charge triggers, free-tier quotas/expiry, retention, human review, training/improvement use, data location/subprocessors where published, tool capabilities and last verification date. If required information is unknown, stale, contradictory or incompatible with the account holder or Helena's audience, block the request before network transmission.

Research checked 2026-12-06:
- Gemini API Additional Terms require users to be 18+, prohibit API clients directed toward or likely accessed by under-18s, and state that unpaid-service prompts and responses may be used to improve Google products and may be reviewed by humans; sensitive/confidential/personal information must not be submitted to unpaid services: https://ai.google.dev/gemini-api/terms
- Groq Services Agreement requires users to be 18+ and states the Cloud Services are not for consumer use: https://console.groq.com/docs/legal/services-agreement
- OpenRouter Terms require users to be 18+ and flow through underlying model-provider terms: https://openrouter.ai/terms

Accordingly, Gemini API, Groq Cloud and OpenRouter are not approved for the current project configuration. Keep their adapters disabled; do not configure credentials or route requests to them. An adult account/API key is not a workaround for an application-audience restriction. Do not automate account creation, misstate age, bypass access controls or use proxies to evade provider restrictions. Reconsider only after a fresh terms review establishes compatibility. No paid fallback, automatic billing activation, auto-recharge or over-quota charge is permitted.

Private memory, credentials, files, account content and sensor data remain local-only by default. External context requires minimisation, explicit disclosure permission and provider-specific data-use compatibility. A provider that may use unpaid prompts for product improvement or human review must not receive sensitive, confidential or personal data.


## FreeLLMAPI integration evaluation — 2026-12-06

### D-044 evidence and assessment
The upstream project is MIT-licensed and self-hosted. Its current README reports approximately 87 providers, 1,313 provider/model endpoints and 10.1 billion tokens/month of aggregate listed free-tier capacity. That is the sum of catalogue-listed provider capacities, not a per-user guarantee or quota. Actual access depends on eligible provider keys/keyless routes and each provider's changing limits. The router exposes an OpenAI-compatible API and supports routing, fallback chains, per-key rate tracking, streaming and tool calls.

The project explicitly describes itself as intended for personal experimentation rather than a production SLA. Its documentation warns that quotas and availability change without notice, latency varies, and effective model quality can fall as stronger models exhaust daily caps. Free catalogue updates lag the live feed by 30 days; paid Premium access is excluded by Helena's zero-spend policy. Its privacy policy says prompts/completions are sent to configured upstream providers, not to FreeLLMAPI's own servers. Its router stores provider keys encrypted in a separate SQLite database, creating a credential-store duplication that needs review.

Sources checked 2026-12-06:
- Official repository and README: https://github.com/tashfeenahmed/freellmapi
- Official privacy policy: https://freellmapi.co/privacy
- Official Premium terms/pricing (paid live catalogue excluded): https://freellmapi.co/terms
- Architecture and limitations overview: https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/architecture/00-high-level-index.md

### Required conditions before selection
1. Rust Model Gateway remains the sole authority for provider eligibility, privacy, routing and zero-spend.
2. Every actual upstream provider/model must be approved using current first-party terms; aggregator metadata or third-party ToS summaries are not sufficient.
3. Provider/model pinning and fallback chains must be constrained so no unapproved provider receives data. Every fallback is re-authorised before dispatch.
4. Local service binds to loopback only; dashboard/API/MCP/admin surfaces are not exposed to LAN or internet.
5. Audit upstream code, pinned release/commit, MIT licence, dependencies, security, update-signature verification, authentication, CSRF/origin protections and local port ownership.
6. Review duplicate credential storage; confirm key encryption, key derivation, backup and deletion behaviour.
7. No paid Premium feed, paid endpoints, paid fallback, auto-recharge or over-quota charges.
8. Benchmark against native Rust provider adapters. If provider identity cannot be controlled before dispatch, FreeLLMAPI cannot be used as a runtime backend.

Until all conditions pass, FreeLLMAPI remains an optional research/prototype candidate, not a production dependency.


## Account connector authorization architecture — 2026-12-06

### D-045 rationale and boundaries
Use RFC 8252 and RFC 9700 native-app guidance: external browser, Authorization Code + PKCE S256, ephemeral loopback callback, one-time state, exact callback validation, issuer binding and immediate callback listener shutdown. Never embed provider login pages, use implicit/password grants, scrape login forms, import browser cookies or collect account passwords. Use Rust `oauth2` 5.x for OAuth primitives and `openidconnect` 4.x for OIDC only when required; pin/audit dependencies and configure reqwest with redirects disabled and strict HTTPS/host allowlists.

Store tokens only through the Secret Service/keyring abstraction. Minimise scopes; separate read from write/send/publish grants; support refresh-token rotation and revocation where available. Connector installation, account authorization and capability grants are distinct steps. Default to read-only. Sending messages, publishing, contacting people or other consequential external actions require owner confirmation at the point of action. Do not autonomously create external accounts or social profiles in Desktop 1.0. Every connector must pass D-043 age/audience/region/privacy/terms review; an OAuth grant does not override platform age or product restrictions.

Research references:
- RFC 9700: https://www.rfc-editor.org/rfc/rfc9700.html
- RFC 8252: https://www.rfc-editor.org/rfc/rfc8252.html
- OpenID Connect Core 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- Rust oauth2: https://docs.rs/oauth2/latest/oauth2/
- Rust openidconnect: https://docs.rs/openidconnect/latest/openidconnect/


## D-046: Local inference runtime and model boundary
- Status: Accepted direction; target-machine validation pending
- Date: 2026-12-06
- Decision: Use upstream llama.cpp/llama-server with GGUF as the initial local inference engine. Rust owns lifecycle, model selection, resource limits, cancellation, health and the sole Model Gateway.
- Rationale: llama.cpp supports quantised GGUF, CPU/GPU inference, an OpenAI-compatible server API, schema-constrained JSON and tool use.
- Security boundary: Treat llama-server and model outputs as untrusted. Bind loopback only; do not expose its web UI or API to the LAN. The inference subprocess receives no credentials or direct tool permissions. Rust validates every output and independently authorises every proposed tool call. The model cannot write memory, change permissions, select remote providers or spend money.
- Resource profile: Begin at 4K context, one generation at a time, bounded prompt/batch sizes and adaptive partial GPU offload. Reserve capacity for Qt, Godot, audio and the OS. CPU fallback must work. No automatic model download, hot-swap or active-model change without owner approval.
- Initial model benchmark: IBM Granite 4.2 3B GGUF Q4_K_M (published file approximately 2.24 GB) is the primary candidate; Qwen3.5 2B remains a smaller comparison candidate. Neither is a production selection. Evaluate tool-call accuracy, structured output, task planning, permission compliance, multilingual performance, latency, RAM/VRAM, thermal behaviour and long-run stability on the actual laptop.
- Reversal: Keep the Model Gateway API stable and replace llama.cpp only through a new ADR backed by target-hardware and compatibility evidence.
- Sources: https://github.com/ggml-org/llama.cpp/tree/master/tools/server ; https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md ; https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF ; https://huggingface.co/ibm-granite/granite-4.2-3b


## D-047: Godot renderer profile for the hologram
- Status: Accepted starting profile; target-machine validation pending
- Date: 2026-12-06
- Decision: Start with Godot 4's Mobile renderer. Keep Compatibility as the first fallback for simpler visuals. Use Forward+ only if a required feature cannot be delivered by Mobile and measured resource headroom permits it.
- Rationale: Godot documents Mobile as suitable for modern desktop hardware with lower baseline cost than Forward+, while preserving a substantial feature set. Helena's renderer shares a modest 4 GB VRAM laptop with local inference and the desktop shell, so reducing baseline GPU pressure matters.
- Risk: Per-pixel transparency and window behaviour vary by GPU driver, display manager and compositor, even though Godot documents Linux X11/Wayland support. This must be validated on the actual CachyOS session.
- Acceptance: Prototype transparent window, always-on-top/workspace behaviour, click-through and hit regions, multi-monitor/DPI, animation smoothness, idle/active GPU and VRAM while local inference is loaded, frame pacing, crash recovery and reduced-motion. Record exact compositor/driver/Godot versions and measurements.
- Sources: https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html ; https://docs.godotengine.org/en/4.6/classes/class_displayserver.html


## D-048: Memory retrieval and derived indexes
- Status: Accepted direction; retrieval and recovery evaluation pending
- Date: 2026-12-06
- Decision: Markdown remains canonical and portable. Use SQLite/FTS5 for lexical search and metadata; store normalised 384-dimensional float32 multilingual-e5-small embeddings in SQLite and perform exact in-process cosine ranking for the initial single-user corpus. Combine lexical and semantic ranked lists using Reciprocal Rank Fusion (RRF). Do not add a vector extension or separate vector database in 1.0 by default.
- Rationale: The memory corpus is initially local and single-user. Exact ranking avoids another extension/daemon and keeps the database rebuildable. FTS5 provides BM25 lexical retrieval; E5 provides multilingual semantic retrieval. RRF avoids combining raw BM25 and cosine values on incomparable scales.
- Model handling: multilingual-e5-small is MIT-licensed, has 384-dimensional embeddings, a 512-token input limit and supports multilingual retrieval. Use the required passage-prefix for stored chunks and query-prefix for search queries, including non-English inputs. Normalise vectors consistently. Keep exact model revision/hash and chunker/preprocessing version.
- Data integrity: Markdown records are the source of truth; SQLite, FTS and embeddings are derived. Rebuild all derived indexes from canonical records. Corrections, supersession and deletion must propagate to FTS and embeddings and be verifiable. Do not store full conversation transcripts by default.
- Reversal: Add sqlite-vec or another vector index only when measured corpus size, latency and memory thresholds are exceeded and a benchmark proves the benefit.
- Sources: https://www.sqlite.org/fts5.html ; https://huggingface.co/intfloat/multilingual-e5-small


## D-049: Voice and speech model profile
- Status: Accepted direction; exact model/voice assets and target performance pending
- Date: 2026-12-06
- Decision: Keep sherpa-onnx as the replaceable local audio toolkit. Benchmark streaming Zipformer English INT8 ASR, multilingual Whisper fallback and Silero VAD. Benchmark Kokoro multilingual v1.0 as the primary TTS candidate, Kokoro English v0.19 as a comparison/fallback, and Matcha as an alternative. Voice selection is owner-controlled and persistent.
- Rationale: Kokoro's published Apache-2.0 model has multilingual voice options and sherpa-onnx documents a multilingual Kokoro package. The exact quality varies by language and voice, so this is a benchmark direction rather than a promise of equal language quality.
- Licence boundary: Audit each model archive, voice/speaker pack, phonemiser, pronunciation dictionary and dependency independently. Do not bundle assets without exact provenance and licence notices. Piper may be evaluated for language coverage, but its engine is GPL-3.0-or-later and every voice's complete training chain needs review before redistribution.
- Behaviour boundary: TTS style/prosody is controlled by Helena's presentation-state system. A speech model cannot change identity, personality, memory, permissions or tool policy. Microphone capture, recording indicators, retention and consent remain Rust-owned and independent from model selection.
- Acceptance: Compare naturalness, intelligibility, latency, interruption, multilingual pronunciation, CPU/RAM use, sustained operation and voice consistency on the target laptop. No default voice asset is shipped until the exact pack passes provenance/licence review.
- Sources: https://github.com/k2-fsa/sherpa-onnx ; https://github.com/k2-fsa/sherpa-onnx/blob/master/sherpa-onnx/c-api/docs/tts.dox ; https://huggingface.co/hexgrad/Kokoro-82M ; https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md ; https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md


## D-050 — SQLite backup snapshot strategy

### D-050 rationale and boundaries
SQLite documents `VACUUM INTO` as an alternative to the Online Backup API for producing a consistent snapshot of a live database. It produces a compact copy and purges deleted-content remnants, but an interrupted operation may leave an incomplete/corrupt destination. Use a unique temporary destination, never treat it as valid until the command completes, run integrity checks, fsync/atomically promote it, and discard incomplete files. Set an explicit durability policy. Benchmark against the Online Backup API if performance or concurrency is unacceptable.

Keep SQLx as the sole SQLite driver unless measured evidence justifies a separate driver. Backup the memory/runtime databases, canonical Markdown and approved attachments using a manifest. Credentials/keyring secrets and browser profiles are excluded by default. Restore into staging, validate, preview and preserve rollback.

The age file format remains the selected encryption direction from D-026, but the current Rust `age` crate documentation warns that pre-1.0 versions are beta. Do not select that crate for production without a security review; use a narrow crypto adapter and require interoperability, recovery and failure-mode tests before 1.0.

Research references:
- https://www.sqlite.org/backup.html
- https://www.sqlite.org/lang_vacuum.html
- https://docs.rs/age/latest/age/


## D-051 — Original character, voice and asset provenance
| ID | Decision | Status |
|---|---|---|
| D-051 | Public Helena releases use original or explicitly licensed character, voice and creative assets; no redistributed ARK assets, dialogue, music or voice cloning | Confirmed release policy; final brand/IP review pending |

### D-051 rationale and boundaries
The ARK Helena reference is a broad private creative direction reference, not a licence to reproduce or redistribute protected game expression. Keep the broad astral/holographic aesthetic, but create an original character design, 3D model, textures, rig, animation, writing and synthetic voice. Do not extract, trace, bundle or closely recreate ARK game assets, dialogue, music, logos or voice recordings; do not clone or closely imitate the original voice actor. Every asset must have documented creator, source, version/hash, licence, attribution and redistribution rights. Unknown or incompatible rights block inclusion in Stable releases. Conduct a project-name/brand and character/IP review before public 1.0.


## D-052 — TypeScript UI plugin runtime
| ID | Decision | Status |
|---|---|---|
| D-052 | TypeScript UI plugins run as isolated Node.js 26 LTS workers; WASM components remain a separate portable plugin runtime | Selected direction; worker/sandbox/UI conformance pending |

### D-052 rationale and boundaries
Research found that AssemblyScript is a TypeScript-like subset and does not compile all ordinary TypeScript. Javy's current documentation states that its output is a core WebAssembly module, not a WebAssembly Component Model component. Do not promise that arbitrary TypeScript can compile directly to Helena's WASM component plugin ABI.

Use TypeScript -> JavaScript in the SDK build pipeline and execute it in a separate Node.js 26 LTS worker under Bubblewrap. The worker communicates over bounded JSON-RPC 2.0 on stdio and returns a validated declarative UI tree plus typed action requests. It has no home/session-bus/display/keyring access, no network, no inbound listener and no direct QML/Qt API. Rust remains the permission authority; the QML host renders only an allowlisted component vocabulary. Node runtime permissions are defence in depth, not a sandbox boundary. Node 26 is current LTS as of 2026-12-06; pin a reviewed patch and load this runtime only when a TypeScript plugin is enabled.

Sources:
- AssemblyScript limitations: https://www.assemblyscript.org/concepts.html
- Javy output format: https://bytecodealliance.github.io/javy/using/exports/
- Node.js releases: https://nodejs.org/en/about/previous-releases


## D-053 — Weather and world-clock widget
| ID | Decision | Status |
|---|---|---|
| D-053 | Local IANA world clock plus optional Open-Meteo weather adapter using manual city selection, non-commercial use and CC BY 4.0 attribution | Selected direction; terms/cache/offline validation pending |

### D-053 rationale and boundaries
World-clock display uses the local IANA timezone database and requires no network. Weather is optional and uses a provider-neutral adapter, with Open-Meteo as the initial non-commercial candidate. The free API requires non-commercial use, has published rate limits and serves CC BY 4.0 data requiring attribution. Use a manually selected city/coarse coordinates only; do not request GPS or precise location. Cache conservatively, display source/update time and uncertainty, and fall back to cached/unavailable state offline. If app distribution or use becomes commercial, terms change, or the provider cannot be used compliantly, disable Open-Meteo and require a separately reviewed provider; no paid route or account creation.

Sources:
- Terms and rate limits: https://open-meteo.com/en/terms
- API and attribution summary: https://open-meteo.com/
- Data licence: https://open-meteo.com/en/license


## D-054 — Local media controls
| ID | Decision | Status |
|---|---|---|
| D-054 | Use MPRIS 2.2 over the session D-Bus for opt-in local media metadata and basic playback controls | Selected direction; player compatibility and permission tests pending |

### D-054 rationale and boundaries
MPRIS 2.2 is the standard D-Bus interface for discovering compliant media players, reading playback metadata/state and issuing basic playback controls. Use it rather than app-specific integrations. The 1.0 widget is per-player opt-in and limited to metadata plus Play/Pause/Next/Previous and optional seek. Do not expose OpenUri, Quit, playlist modification or media-file access in 1.0. Keep all operations local; never send track metadata to remote models unless separately authorised as personal data.

Source: https://specifications.freedesktop.org/mpris/latest/

## D-055 — Windows 11 x64 first platform — 2026-12-06

**Status:** Owner-directed and confirmed as the new initial platform baseline. Supersedes D-001/D-002 only where they designate CachyOS/Linux as the first Desktop target. Historical ADRs remain preserved for traceability.

- Helena Desktop 1.0 targets Windows 11 x64 first.
- The future Linux port is optional and follows a successful Windows Desktop release.
- The separate CachyOS-based Helena OS concept is deferred; no base distribution is selected.
- Preserve Rust/Tokio, Qt/QML, Godot separate renderer, Python workers, Protobuf/gRPC and the Rust-owned permission authority.
- Replace Linux-only system integrations with the Windows-native mappings in PLATFORM_WINDOWS.md.
- Do not replace Qt with Tauri without a new evidence-based ADR and owner approval.
- Validate Windows named-pipe/loopback IPC, AppContainer/restricted-token sandbox profiles, UIA/capture, WASAPI, camera, media-session, credential vault, packaging and Godot overlay behavior before marking those areas complete.

This decision does not change product features, single-user scope, local-first privacy, zero-spend policy, licensing direction or Stable/Experimental channels.
