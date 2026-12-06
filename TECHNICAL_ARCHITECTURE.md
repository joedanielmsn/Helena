# Helena Technical Architecture

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Status:** Selected implementation architecture for Helena Desktop 1.0. Qt/Godot/model/voice choices have explicit target-machine prototype or benchmark gates; these are validation tasks, not open-ended architecture planning. Hermes must not redesign the stack without reporting evidence and obtaining owner approval.

## Principles
Modular, replaceable components; explicit versioned contracts; one local central coordinator; online models/agents as untrusted specialists; independent permission enforcement; local-first privacy; fault isolation without premature microservices; resource-aware operation on the reported 16 GB RAM / 4 GB VRAM laptop; Windows 11 x64 first; Linux is a possible later port; open-source and licence compliance.

## Logical layers
These are responsibilities, not a requirement for ten separate processes:
1. Core Runtime — lifecycle, configuration, registry, health.
2. Intelligence — local coordinator, inference, model/provider registry, routing and context.
3. Memory — memory types, consolidation, retrieval, retention, provenance and versioning.
4. Agent — task decomposition, delegation, worker sessions, evaluation and synthesis.
5. Tool — capability registry, manifests, execution and validation.
6. Interface — desktop shell, hologram, conversation, voice, notifications and accessibility.
7. Integration — browser, APIs, accounts and desktop connectors.
8. Security — policy, permissions, credentials, privacy firewall and audit.
9. Resource Manager — CPU/GPU/RAM/VRAM/storage/network/battery/thermal scheduling.
10. Communication Bus — typed events/commands, IPC adapters and versioned schemas.

## Authority and trust
Owner approves spending, protected system changes and material architecture. Local coordinator plans/delegates/synthesises but cannot grant permissions. A deterministic policy engine authoritatively enforces permissions outside model control. Online workers, plugins, tool outputs and retrieved web content are untrusted. UI displays approvals but is not the enforcement boundary. Deny by default when identity, scope or authority is unclear.

Operations should carry principal, task, requested capability, resource scope, purpose, approval evidence and audit correlation ID where appropriate.

## Component boundaries
- **Runtime:** startup/shutdown, dependency ordering, health, configuration, crash containment.
- **Intelligence:** model catalogue, capability metadata, context budgets, routing, fallback and result evaluation. Paid/chargeable use blocked without explicit approval.
- **Memory:** Markdown canonical records, SQLx/SQLite FTS5 and metadata indexes, fastembed-rs with multilingual-e5-small, hybrid lexical/semantic retrieval. Obsidian is an optional external editor, not a runtime dependency.
- **Agent:** task graph, worker selection, concurrency, cancellation, retries, evidence and synthesis.
- **Tools/extensions:** manifests, scopes, execution, sandbox, timeouts, audit and validation. Installing is not blanket activation/permission.
- **Desktop shell:** navigation, panels, settings, notifications and OS integration.
- **Holographic renderer:** separate replaceable component for astral character, rig, face, gaze, gestures, lip sync and effects; renderer failure must not crash conversation.
- **Voice:** replaceable STT/TTS/VAD/turn-taking/wake interfaces; microphone permission and visible state are independent.
- **Integrations:** explicit scopes, credential handling, data-flow declarations, rate limits and revocation.
- **Security/privacy:** trusted policy decision/enforcement, credential vault, privacy filtering, audit and emergency pause.
- **Resource manager:** measured hardware limits; owner work takes priority; avoid unbounded model/agent concurrency.

## Communication
- Rust ↔ Python/backend workers: proto3 Protobuf + gRPC (Tonic on Tokio; grpc.aio in Python) over a validated Windows local transport; see PLATFORM_WINDOWS.md.
- Qt/QML ↔ Rust: JSON-RPC 2.0 over QLocalSocket through a narrow Rust-owned gateway.
- Godot ↔ Rust: JSON-RPC 2.0 over an authenticated loopback-only WebSocket endpoint.
- TypeScript UI plugin ↔ Rust: bounded JSON-RPC 2.0 over child-process stdio; no network listener.
- External tool servers: MCP through the Rust integration layer; MCP is not internal IPC or a permission authority.
- External model APIs: Rust-owned Model Gateway using reqwest/Tokio; Python workers cannot bypass it.
- Durable jobs: Apalis SQLite backed by SQLx/SQLite. Important state is persisted; transient RPC streams are not durable queues.
- Protobuf schemas are governed by Buf; Rust/Python bindings are generated from the same versioned .proto files.
All boundaries enforce versioning, validation, deadlines, cancellation, bounded payloads, idempotency, backpressure and audit correlation.

## Data boundaries
Keep separate: public source/docs; app config; private memories/conversation records; credentials/keys; user files/account data; model weights/datasets/voices/assets; logs/diagnostics; Helena-owned workspace. Never commit secrets or private categories. Follow DATA_RETENTION_POLICY.md for retention, PERMISSION_CATALOG.md for access scopes and THREAT_MODEL.md for trust boundaries. Define XDG data/config/state/cache/runtime directories, encryption, backups and migrations.

## Selected technology stack
| Area | Selected direction |
|---|---|
| Core runtime | Rust + Tokio |
| Python workers | CPython 3.14 GIL-enabled, uv, asyncio/grpc.aio, Pydantic 2.x |
| Desktop shell | Qt 6.12.x prototype target, C++17 thin host, Qt Quick/QML; Qt Widgets only for QSystemTrayIcon/QMenu |
| Hologram | Godot 4 separate process, GDScript |
| Backend contracts | Protobuf/gRPC, Tonic, grpcio; Buf governance |
| UI bridge | QLocalSocket + JSON-RPC 2.0 |
| Renderer bridge | Authenticated loopback WebSocket + JSON-RPC 2.0 |
| External tools | MCP client via official Rust rmcp SDK |
| Local inference | llama.cpp/llama-server, GGUF |
| Local coordinator model | Granite 4.2 3B Q4_K_M primary benchmark candidate; Qwen3.5 2B comparison |
| Memory | Markdown canonical records; SQLx/SQLite FTS5; fastembed-rs + multilingual-e5-small |
| Durable tasks | Apalis SQLite + SQLx |
| Voice | sherpa-onnx; Zipformer/Whisper ASR; Kokoro/Matcha TTS; Silero VAD; CPAL audio I/O |
| Audio devices | CPAL 0.18.x; validate WASAPI backend on Windows |
| Resource monitoring | sysinfo + optional NVML backend |
| Desktop awareness | Windows UI Automation; user-authorized Windows Graphics Capture; scoped filesystem capabilities |
| Camera/ambient awareness | MediaPipe Tasks local landmarks; YAMNet ONNX + ONNX Runtime CPU, separately permissioned |
| Weather/world clock | Local IANA timezone database; optional Open-Meteo non-commercial adapter, manual city only, CC BY attribution |
| Media controls | Windows media-session APIs / SystemMediaTransportControls, per-player capability grants |
| Browser | Playwright Python + dedicated Chromium profile |
| Process execution | Tokio process API + validated Windows worker isolation profiles; see PLATFORM_WINDOWS.md |
| TypeScript UI plugins | Optional Node.js LTS worker with validated Windows isolation, stdio JSON-RPC and declarative UI tree |
| Credentials | Secret Service via Rust keyring abstraction |
| Encrypted backups | age-format archives, implementation subject to maturity review |
| Packaging | Windows installer; user-controlled startup integration |
| Diagnostics | Rust tracing; Python structlog |
| Dependency checks | cargo-deny; pip-audit |
| Project licences | GPL-3.0-or-later code; CC BY-SA 4.0 documentation; asset-specific licences |

## Remaining implementation validation gates
These gates validate the selected architecture; they do not authorise Hermes to independently redesign it:
1. Qt 6.12.x transparency, window behavior, accessibility, multi-monitor/DPI and performance on Windows 11/NVIDIA; GTK4 is not a Desktop 1.0 dependency.
2. Godot 4 overlay, compositor, input passthrough, recovery, multi-monitor and resource use on the same target.
3. Granite 4.2 3B Q4_K_M and Qwen3.5 2B model quality/resource benchmarks after model-download approval.
4. sherpa-onnx ASR/VAD/TTS quality, latency, audio device integration and exact asset licence audit.
5. Bubblewrap/Landlock/seccomp and XDG portal/AT-SPI support on the target kernel/session.
6. SQLx/Apalis migrations, FTS5, WAL backup/restore, crash recovery and idempotency.
7. Secret Service/KWallet integration and persistent browser-profile keyring behaviour; disable persistent browser authentication if encryption is not verified.
8. Exact Qt/Godot/model/voice/dependency licences and package provenance/SBOM.

If a gate fails, Hermes must stop the affected workstream, preserve evidence and report the failure. It may propose alternatives but must not silently change a selected component or weaken a security boundary.

## Acceptance
Every 1.0 requirement maps to a component/contract; trust boundaries and permissions are explicit; critical prototypes pass on Windows 11 x64; resource feasibility and licence compatibility are evidenced; material ADRs have owner approval.


## Language strategy — selected
Use Rust for the trusted core, orchestration authority, permissions, process supervision, resource management and platform integration. Use Python for specialist AI/ML and skill workers. Use C++ only as a thin Qt host/adapter. Use QML for desktop presentation and GDScript for Godot renderer behaviour. TypeScript is permitted only for UI plugins compiled to JavaScript and executed in the isolated optional Node.js 26 LTS worker defined by D-052; it is not a core/service language and cannot load QML or run inside the trusted process. Do not introduce Go, Java or additional languages without an approved ADR. Every language boundary uses generated/versioned contracts and has a named build/test owner.

## Desktop framework research and validation gate — 2026-12-06
### Current recommendation
Qt 6 with Qt Quick/QML is the leading candidate for the primary desktop shell. Keep the holographic renderer as a separate replaceable component (Godot remains a candidate). Do not lock the framework until a small CachyOS prototype passes the acceptance tests below.

### Comparison
- **Qt 6 / Qt Quick / QML:** Strong fit for custom, animated desktop interfaces; QML and C++ integration are first-class. Qt Quick provides visual components, animation, input, models/views and delayed instantiation. Licensing is module-specific: Qt Quick is available under LGPLv3 or GPLv2 terms, while modules including Qt Quick 3D, Qt Quick 3D Physics and Qt Quick Timeline are GPLv3-only in the current licensing documentation. Helena's intended copyleft licensing may be compatible, but the exact selected module/dependency inventory must be audited.
- **Tauri 2:** Attractive Rust + web UI architecture and exposes transparent-window and always-on-top APIs. On Linux it uses WebKitGTK; Tauri documents NVIDIA/WebKitGTK graphics issues including blank windows, flicker and resize crashes on some configurations. Window effects such as blur are documented as unsupported on Linux. This is a material risk for the reported NVIDIA laptop and persistent hologram use; it is not proof Tauri cannot work.
- **GTK 4:** Native Linux toolkit with Wayland backend support. GTK documents widget opacity and notes toplevel transparency depends on window-system capabilities; opacity is documented to work on Wayland. Strong Linux integration, but custom high-motion UI polish may require more bespoke work.
- **Slint:** Declarative UI with Rust/C++/JavaScript/Python integration. GPLv3 and royalty-free desktop/mobile/web licensing options exist, with attribution requirements for the royalty-free option. Its documented window API includes always-on-top, but available evidence is insufficient to assume it meets Helena's complete transparent-window, input, multi-monitor and compositor requirements. Prototype before considering selection.

### Why Qt currently leads
Helena's main shell is a highly custom, animated, multi-section desktop application. Qt Quick/QML is a mature fit for that workload and avoids making the primary UI dependent on a browser engine. A Rust core can remain a separate authority and communicate through a documented local interface. This adds a language boundary, so the IPC/in-process design must be deliberately chosen and tested.

### Required Windows 11 prototype before ADR acceptance
Build minimal equivalent prototypes for Qt Quick/QML and at least one alternative (Tauri or GTK; Slint can be a lightweight challenger). Test on the actual target desktop session/compositor and NVIDIA driver:
1. Transparent floating window with correct alpha compositing and no opaque/white flash.
2. Always-on-top and normal-window modes; focus, taskbar and workspace behaviour.
3. Click-through/interactive-region switching, dragging and resizing.
4. Multi-monitor placement, scaling/DPI, hot-plug and display changes.
5. Smooth animation and GPU usage at idle and during activity.
6. Keyboard navigation, screen-reader semantics and reduced-motion support.
7. Startup, shutdown, crash recovery and memory footprint.
8. Packaging and runtime dependencies on Windows 11 x64.
9. Licence/SBOM audit of exact modules and bundled assets.

Record measured results, exact OS/desktop/compositor/driver versions, test code and screenshots/logs. Do not infer success from documentation alone.

### Research sources
- Qt Quick and QML: https://doc.qt.io/qt-6/qtquick-index.html and https://doc.qt.io/qt-6/qtqml-index.html
- Qt licensing and third-party inventory: https://doc.qt.io/qt-6/licensing.html and https://doc.qt.io/qt-6/licenses-used-in-qt.html
- Tauri Linux runtime and graphics issues: https://v3.tauri.app/develop/webview-runtime/ and https://tauri.app/develop/debug/linux-graphics/
- Tauri window API: https://v2.tauri.app/reference/javascript/api/namespacewindow/
- GTK Wayland and opacity: https://docs.gtk.org/gtk4/wayland.html and https://docs.gtk.org/gtk4/method.Widget.set_opacity.html
- Slint window API and licensing: https://docs.slint.dev/latest/docs/slint/reference/window/window/ and https://github.com/slint-ui/slint/blob/master/LICENSE.md

**Status:** Qt 6.12.x + thin C++17 host + QML/Quick Controls is the selected implementation direction. Final release acceptance remains conditional on the specified Windows 11/NVIDIA prototype and exact-module licence audit.


## Core runtime language — owner-approved
**Rust is selected for Helena's core runtime.** Responsibilities include application lifecycle, central orchestration authority, permission/policy enforcement, resource management, trusted tool execution boundaries, typed contracts and platform integration. Rust is not a requirement to rewrite every subsystem in Rust: Python remains the candidate for AI/model adapters and intelligence workflows; Qt/QML remains the desktop UI; the holographic renderer remains independently replaceable. Choose async runtime, IPC, bindings and crate ecosystem in separate evidence-backed decisions. Avoid unsafe Rust except where strictly necessary, isolated, documented and reviewed. Enforce formatting, linting, dependency audits and tests in CI.


## Rust asynchronous runtime — owner-approved direction
**Tokio is selected as the asynchronous runtime for the Rust core.** Use it for asynchronous task scheduling, timers, I/O and network services where async execution is appropriate. Keep CPU-heavy work off Tokio's async worker threads using bounded blocking pools or dedicated worker processes. Apply explicit concurrency limits, cancellation, deadlines, backpressure and graceful shutdown. Do not make every operation asynchronous by default; use straightforward synchronous code for simple bounded work.

## Inter-process communication and contracts — selected architecture
**Decision:** Use Protocol Buffers (proto3) as the canonical typed contract format and gRPC for service-to-service RPC between backend components. On Windows, validate named-pipe transport across the exact Rust/Python gRPC libraries; use the authenticated loopback fallback only as specified in PLATFORM_WINDOWS.md. The Rust core uses Tokio + Tonic; Python AI/worker services use the official gRPC Python runtime and generated Protobuf bindings. Keep schemas in one version-controlled shared contract package and generate language bindings in CI/builds rather than hand-maintaining duplicate message definitions.

**Desktop and renderer bridge:** Qt/QML and the separate holographic renderer use a narrow Rust-owned local UI gateway over Qt's QLocalSocket/QLocalServer transport abstraction. Use JSON-RPC 2.0 request/response/notification envelopes with explicit protocol version, request IDs, bounded payloads and validated method-specific schemas. This avoids forcing gRPC libraries into QML or the renderer and uses Qt's native local-socket API (Unix domain sockets on Unix; named pipes on Windows). The gateway is a deliberately small presentation API, not a second authority: all commands still pass through Rust's central policy/permission engine.

**Transport boundaries:**
- Rust ↔ Python/backend workers: gRPC + Protobuf over validated Windows named pipes or authenticated loopback transport.
- Qt/QML ↔ Rust UI gateway: JSON-RPC 2.0 over QLocalSocket.
- Holographic renderer ↔ Rust UI gateway: same narrow JSON-RPC local bridge; no direct access to privileged tools.
- External model/provider APIs: provider-specific HTTPS/HTTP APIs through adapters; do not expose internal gRPC services to the internet.
- Durable jobs/events: persist important work state in the core's database/queue; do not treat an in-memory RPC stream as a durable message broker.

**Security and reliability requirements:** Put filesystem sockets under a private Windows named pipes with explicit restrictive ACLs or authenticated loopback transport, use filesystem-backed sockets rather than abstract namespace sockets, validate peer credentials where supported, reject unexpected clients, cap message/frame sizes and concurrent requests, apply deadlines/timeouts and cancellation, and log security-relevant operations without logging secrets or sensitive payloads. On Windows, implement the transport abstraction with named pipes and current-user ACLs; do not assume Linux UDS APIs are portable. The gateway must expose only presentation-level methods and must never bypass policy checks.

**Why this combination:** Protobuf provides generated cross-language contracts and an explicit compatibility discipline; gRPC provides unary and streaming RPC, deadlines and flow control; Tokio/Tonic integrate with the Rust async core; gRPC Python has generated-code support and documented UDS examples. Qt exposes QLocalSocket as Unix local domain sockets on Unix and named pipes on Windows, making it a natural UI bridge. A single JSON-over-socket design would be simpler initially but would require us to invent and maintain backend RPC semantics, streaming, cancellation and schema discipline. A single gRPC design would impose gRPC client dependencies and integration work on the Qt/QML and renderer layers. The split keeps the backend strongly typed while keeping the presentation bridge lightweight.

**Scope:** This is the selected 1.0 architecture, subject to implementation validation on the target Windows 11 x64 machine. Benchmark connection setup, sustained event streaming, latency, CPU/RAM use, reconnection, cancellation, overload and shutdown. Do not replace it based on preference alone; record measured blockers and propose an ADR if necessary.

Research references:
- Protobuf schema evolution: https://protobuf.dev/programming-guides/editions/ and https://protobuf.dev/programming-guides/json/
- gRPC Python generated services and streaming: https://grpc.io/docs/languages/python/basics/
- gRPC deadlines and flow control: https://grpc.io/docs/guides/deadlines/ and https://grpc.io/docs/guides/flow-control/
- Tonic async gRPC implementation: https://docs.rs/tonic/latest/tonic/
- Tonic UDS support and peer credentials: https://docs.rs/tonic/latest/src/tonic/transport/server/unix.rs.html
- Tokio UnixListener: https://docs.rs/tokio/latest/tokio/net/struct.UnixListener.html
- Qt local sockets: https://doc.qt.io/qt-6/qlocalsocket.html and https://doc.qt.io/qt-6/qlocalserver.html
- gRPC UDS addressing: https://github.com/grpc/grpc/blob/master/doc/naming.md

## Python intelligence services — selected architecture
Use CPython with asyncio and the stable gRPC AsyncIO API (grpc.aio) for Python-based AI adapters, specialist-worker integrations, and skills that genuinely benefit from Python libraries. Rust remains the sole central coordinator and policy authority. Python services are workers: they receive bounded jobs through versioned Protobuf/gRPC contracts, return structured results with provenance, and cannot directly alter core identity, memory policy, permissions or spend limits.

Prefer a small set of long-lived, purpose-specific worker processes over one process per skill or one enormous Python monolith. Start with a single managed Python worker service and split services only when dependency conflicts, fault isolation, GPU/resource contention or security boundaries justify it. Keep CPU-heavy or blocking operations out of asyncio event-loop threads; use bounded process pools or dedicated external worker processes. Use explicit concurrency limits, deadlines, cancellation and graceful shutdown. Do not make free-threaded CPython a 1.0 requirement.

**Framework policy:** Do not adopt a general-purpose agent framework (for example, a framework that owns planning, tool permissions, memory or routing) as Helena's orchestration foundation. Implement orchestration and policy in Rust. Python should use direct provider SDKs/adapters and small focused libraries. Use Pydantic only at untrusted JSON/configuration boundaries where schema validation adds value; Protobuf remains the canonical service contract. Do not add FastAPI for internal RPC because gRPC is already the selected service interface.

**Python environment:** Use pyproject.toml plus uv for Python project/dependency management and a committed uv.lock for reproducible environments. Keep the interpreter version and dependency groups explicitly pinned/validated in CI. Do not install project dependencies into CachyOS's system Python; use isolated project/runtime environments. Select the exact CPython minor release after checking wheel availability for the chosen AI dependencies on CachyOS.

Research references:
- gRPC Python AsyncIO API (stable API, thread affinity and blocking-call caveats): https://grpc.github.io/grpc/python/grpc_asyncio.html
- Python threading/GIL and process guidance: https://docs.python.org/3.13/library/threading.html
- Python free-threading status and extension compatibility: https://docs.python.org/3.13/howto/free-threading-python.html and https://docs.python.org/3.13/howto/free-threading-extensions.html
- uv project management and lock/sync: https://docs.astral.sh/uv/guides/projects/ and https://docs.astral.sh/uv/concepts/projects/sync/

## Memory persistence and retrieval — selected architecture
**Canonical memory format:** Human-readable Markdown files are the canonical, portable memory records. Store them in Helena's private user-data directory, not in the source repository. Each record has a stable ID and structured frontmatter for type, timestamps, provenance, confidence, importance, sensitivity, retention/status, tags and supersession links. Keep records inspectable and editable; Helena's Memory interface is the primary management UI, with optional opening/editing through Obsidian or another Markdown editor. Obsidian is not a runtime dependency.

**Index and query store:** Use SQLite as a rebuildable derived index and metadata/query store, implemented behind a Rust-owned memory service. Enable FTS5 for lexical search, filters and BM25 ranking. Use WAL mode for reader/writer concurrency, with one controlled writer queue and short transactions. Keep the Markdown files as source of truth so the index can be reconstructed. Backups must include the Markdown memory tree and a consistent SQLite backup; never copy only the main SQLite database while WAL state is active.

**Semantic retrieval:** Define a vector-index interface, but do not add a separate vector database or SQLite vector extension to 1.0 by default. Store normalised 384-dimensional float32 embeddings and model/version/chunker metadata in SQLite. Begin with exact in-process cosine similarity over the bounded local corpus. Combine lexical BM25 and semantic results with Reciprocal Rank Fusion (RRF), rather than adding raw BM25 and cosine scores with incompatible scales. Tune retrieval cut-offs and RRF parameters against a labelled Helena memory-recall evaluation set. Apply sensitivity/access filters before content is returned; importance and recency may influence ranking but never override access rules. Establish measured thresholds for corpus size, query latency and memory use; only then enable a replaceable SQLite vector extension or dedicated vector store. This avoids prematurely adding another daemon, network surface and operational dependency. The embedding model is a separately replaceable component and its licence must be reviewed.

**Memory safety and integrity:** Keep working, short-term, long-term, semantic, episodic, procedural and associative memory as logical categories, not separate databases. Importance and sensitivity are distinct fields. Sensitive records require explicit consent and stricter access; importance never overrides sensitivity. Every record retains provenance/confidence and revision/supersession history. User corrections and deletions must propagate to indexes and embeddings; deletion must remove derived copies and be verifiable. Do not store full conversation transcripts by default.

Research references:
- SQLite FTS5 lexical search and BM25 ranking: https://www.sqlite.org/fts5.html
- SQLite WAL concurrency and checkpointing: https://www.sqlite.org/wal.html
- SQLite durability trade-offs for synchronous modes: https://www.sqlite.org/pragma.html
- SQLite vec1 documentation on exact versus approximate nearest-neighbour search: https://www.sqlite.org/vec1doc.html

## Local voice and audio foundation — selected direction
Use **sherpa-onnx** as Helena's initial replaceable local audio inference toolkit for speech recognition, speech synthesis, voice activity detection and related audio tasks. It supports streaming and non-streaming ASR, TTS, VAD and multiple language/runtime targets, including Linux and Rust/Python APIs. The project is Apache-2.0. Keep audio capture/playback and the speech inference engine behind stable Rust-owned interfaces; do not make the AI model or voice engine responsible for microphone permission, recording indicators, retention or consent.

**Model policy:** The 1.0 benchmark shortlist is selected: streaming Zipformer English INT8 ASR, multilingual Whisper fallback, Silero VAD, Kokoro multilingual v1.0 TTS as the primary synthesis candidate, Kokoro English v0.19 as a fallback/quality comparison, and Matcha as an alternative benchmark. Kokoro's published voice catalogue spans multiple languages, but coverage and pronunciation quality vary by language and voice. Voice selection remains user-controlled and the chosen voice remains stable until the owner changes it. Every model/voice archive, speaker pack, phonemiser and pronunciation dictionary requires its own licence and provenance review; do not bundle unreviewed assets by default. Piper may be evaluated as a language-coverage alternative, but its engine is GPL-3.0-or-later and every voice's full training chain must be reviewed independently before redistribution.

**Audio behaviour:** Build a streaming, interruptible pipeline with VAD, bounded audio buffers, echo/noise handling where appropriate, partial transcripts, barge-in, cancellation and deterministic shutdown. Microphone access must be visibly indicated and separately permissioned; no covert capture or default retention of raw audio. Speaker recognition/identification remains off by default and requires explicit informed consent. TTS prosody/expression is driven by Helena's approved presentation state and bounded style controls; the voice engine cannot modify character identity, permissions or behaviour policy.

Research references:
- sherpa-onnx capabilities, platforms, APIs and Apache-2.0 licence: https://github.com/k2-fsa/sherpa-onnx
- sherpa-onnx supported TTS models and languages: https://k2-fsa.github.io/sherpa/onnx/tts/all/
- whisper.cpp supported backends, quantisation, VAD and real-time example: https://github.com/ggml-org/whisper.cpp
- Piper engine and voice licensing: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md and https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md
## Holographic renderer — selected implementation direction
**Selection:** Godot 4 as the leading renderer for Helena's dedicated, replaceable 3D hologram process. Use GDScript for ordinary scene, animation and presentation logic; do not add C# or C++ unless a measured need justifies it. Keep the renderer separate from the Qt/QML desktop shell and Rust core. The renderer owns presentation only: 3D scene, rig, facial/eye animation, gaze, gestures, animation blending, lip-sync presentation and visual effects. It does not own identity, memory, task planning, permissions, tool execution or sensor policy.

**Integration:** The Rust core supervises renderer lifecycle and publishes validated presentation-state commands through the existing narrow UI gateway. Use JSON-RPC 2.0 messages over an authenticated loopback WebSocket endpoint for the Godot process (bound only to 127.0.0.1/::1, ephemeral port where practical, per-launch random capability token, strict origin/peer checks, payload limits and schema validation). The renderer must not expose a remotely reachable listener. The Qt shell continues to use QLocalSocket for its local UI bridge. The renderer has no direct access to privileged tools, memory stores, credentials or external network APIs. It must reconnect safely and request a fresh presentation snapshot after restart.

**Why Godot:** Godot documents transparent windows on Linux/X11/Wayland, always-on-top, polygon-based mouse passthrough, window focus controls and screen-reader support. It provides built-in 3D skeletal animation and animation blending, reducing the amount of custom rendering/animation infrastructure Helena would otherwise need. Godot is MIT-licensed; include its licence and required third-party notices. Character models, rigs, animations, textures, audio and other assets have separate provenance/licence records.

**Renderer profile:** Start the hologram prototype with Godot's Mobile renderer because it is designed for modern mobile/desktop hardware with a lower base cost than Forward+ while retaining a substantial 3D feature set. Keep Compatibility as the first low-overhead fallback for simpler scenes. Use Forward+ only if a required visual effect cannot be achieved in Mobile and measured resource headroom allows it. This is a starting profile, not a final lock: compare idle/active GPU usage, frame pacing, VRAM pressure while llama.cpp is loaded, visual quality and transparency on the actual CachyOS compositor. Godot documents per-pixel transparency on Linux/X11/Wayland but warns that support varies with GPU driver, display manager and compositor.

References: https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html ; https://docs.godotengine.org/en/4.6/classes/class_displayserver.html

**Alternatives considered:** Bevy offers a Rust-native engine and animation capabilities, but would couple the renderer more tightly to the Rust ecosystem and require more custom work for desktop-overlay behaviour and authoring workflows. A custom Vulkan renderer would create unnecessary engineering and maintenance burden. Godot is therefore the stronger initial productivity and feature-completeness choice; Bevy remains a future alternative if Godot proves incompatible or too resource-intensive.

**Prototype gate before final ADR-004 acceptance:** On the actual Windows 11 desktop session and NVIDIA driver, test per-pixel transparency/alpha edges, always-on-top, click-through and interactive hit regions, dragging/positioning, multi-monitor/DPI/hot-plug, animation smoothness, idle and active GPU/CPU/RAM usage, frame pacing, startup/shutdown/crash recovery, IPC reconnection, reduced-motion/accessibility, packaging and licence notices. Compare at least one simple Bevy or native-window challenger only if Godot fails a material requirement. Record exact versions, test project, measurements and logs. Keep renderer failure isolated from conversation and core operation.

Research references:
- Godot feature list (transparent overlays, polygon mouse passthrough, always-on-top, screen readers): https://docs.godotengine.org/en/stable/about/list_of_features.html
- Godot Window transparency and platform caveats: https://docs.godotengine.org/en/4.6/classes/class_window.html
- Godot scripting-language guidance: https://docs.godotengine.org/en/stable/getting_started/step_by_step/scripting_languages.html
- Godot MIT licence and third-party notices: https://godotengine.org/license/ and https://docs.godotengine.org/en/stable/about/complying_with_licenses.html

**Status:** Godot 4 selected as the leading implementation direction; final acceptance remains conditional on the target-machine prototype and asset/dependency licence audit.
## Plugin and tool execution security — selected layered design
**Authority:** The Rust permission engine is the sole policy decision/enforcement authority. Plugins, agents and models cannot grant themselves capabilities. Every tool invocation must carry a caller identity, task ID, requested capability, exact resource scope, purpose, approval evidence where required, expiry/deadline and audit correlation ID. Deny by default.

**Preferred community-plugin runtime:** Wasmtime with a deliberately small, versioned WASI/component host API. New portable community plugins should target WebAssembly components rather than load native code into the core process. The host grants explicit capabilities through imported interfaces; do not expose ambient filesystem, network, process, credential, desktop-session or sensor access. Apply execution time/fuel, memory, output-size and concurrency budgets. Pin and update the runtime deliberately; validate component ABI compatibility and licence notices.

**Historical Linux-port worker isolation design (not the Windows 1.0 implementation):** Execute untrusted native or Python plugins out-of-process. Use Bubblewrap user/mount/PID/IPC/network namespaces where supported, a minimal read-only runtime filesystem, a per-task writable workspace, no home-directory mount, no host session-bus or display socket by default, and network namespace disabled by default. Add Landlock restrictions when supported and seccomp syscall filtering where a reviewed profile is available. Grant only specific read/write paths and device access needed for the declared task. Do not assume a sandbox is effective merely because its launcher succeeded: probe kernel/user-namespace/Landlock/seccomp support and verify the effective restrictions. If the required isolation cannot be established, refuse untrusted plugin execution or offer an explicitly limited safe mode; never silently run it unsandboxed.

**Service lifecycle and resource controls:** Use systemd user services/transient units where appropriate for lifecycle, restart policy and cgroup resource controls, but do not treat systemd user-unit sandbox directives as the sole isolation boundary. systemd documents limitations for some filesystem-namespacing options in per-user services. Bubblewrap/Landlock/WASM remain the relevant execution boundaries. Apply per-plugin CPU, memory, process, file-descriptor, disk, output and wall-clock budgets; terminate runaway workers and preserve diagnostic evidence without capturing secrets.

**Network and external capabilities:** Plugins have no network access by default. Where a plugin needs an external service, expose a brokered, destination-scoped capability with explicit user permission, rate/size limits and audit. Do not pass general credentials or raw provider tokens to plugin processes. The core or a trusted connector performs authenticated requests on the plugin's behalf. File access is path-scoped and mediated; prevent symlink/path traversal escapes and re-check permissions at execution time.

**Trust and lifecycle:** Signatures establish publisher/integrity provenance, not safety. Installation, enabling, permission granting and updating are separate actions. Display publisher, version, source, requested capabilities, licence, dependency/security findings and review status. Support disable, revoke, quarantine, rollback and uninstall. Native plugins never load into the Rust core process. A failed or compromised plugin must not crash or gain control of the core.

Research references:
- Wasmtime security and capability-oriented WASI filesystem access: https://docs.wasmtime.dev/security.html
- Wasmtime introduction and Component Model: https://docs.wasmtime.dev/introduction.html
- Bubblewrap namespaces and filesystem isolation: https://github.com/containers/bubblewrap
- Linux Landlock unprivileged restrictions: https://www.kernel.org/doc/html/latest/userspace-api/landlock.html
- systemd service sandboxing and user-service limitations: https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html

**Status:** Selected security architecture for 1.0. Exact Wasmtime component ABI and Windows AppContainer/restricted-token/Job Object profiles must be prototyped and tested before release.
## Historical Linux packaging direction — future port only
**Primary packaging:** Native Arch-compatible PKGBUILD for CachyOS/Linux. Use standard package filesystem locations, explicit runtime/build dependencies, source checksums and upstream signature verification where available. Build in a clean, reproducible environment; pin toolchains and dependencies; generate an SBOM; retain build logs and artifact hashes. Do not bundle model weights, datasets or voice assets into the base package; their size, update cadence and independent licences require separate model/asset management.

**Release provenance:** Use GitHub Actions for CI and release builds. Generate GitHub artifact attestations for distributable binaries/packages and SBOMs, using Sigstore-backed provenance. Consumers and Helena's updater must verify the expected repository/workflow identity and artifact digest before accepting a release. Attestations establish provenance, not absence of vulnerabilities. Do not execute downloaded update payloads before verification.

**Installation/update model:** Initial installation and system package changes require explicit user action through the package manager. Helena may check for updates and present version/changelog/integrity information, but must not silently invoke privileged package installation or alter protected OS files. Prefer package-manager-managed updates; a future updater may prepare a verified package and hand it to the package manager for user approval. Maintain rollback guidance and preserve user data/configuration across upgrades.

**Startup/services:** Launch the desktop application through a freedesktop desktop entry/autostart integration controlled by the user. Use systemd user units for supervised background components where useful, scoped to the logged-in desktop session by default. Do not enable user lingering automatically; persistent post-logout services are not needed for the desktop companion. Core and workers shut down cleanly with the session and persist task checkpoints as required.

**Distribution scope:** Windows installer is the supported 1.0 route; Linux package formats are deferred. Keep the application architecture portable and document future Windows/macOS adapters, but do not promise untested platforms. Consider AppImage or Flatpak only after the native 1.0 is stable and desktop integration, Qt/Godot runtime, sandbox requirements and update semantics are validated.

Research references:
- Arch package guidelines: https://wiki.archlinux.org/title/Arch_package_guidelines
- PKGBUILD format: https://man.archlinux.org/man/PKGBUILD.5.en.html
- systemd user service lifecycle/lingering: https://www.freedesktop.org/software/systemd/man/latest/loginctl.html
- GitHub artifact attestations: https://docs.github.com/en/actions/concepts/security/artifact-attestations
- GitHub attestation generation and verification: https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations
- AppImage desktop integration (future option): https://docs.appimage.org/reference/desktop-integration.html

**Status:** Selected CachyOS/Arch-native packaging and user-session service model for 1.0. Final PKGBUILD, dependency closure, signatures/attestations, upgrade/rollback and clean-install/uninstall tests remain release gates.
## Project licensing and contribution provenance — selected direction
**Application source code:** GPL-3.0-or-later. This matches the project's copyleft preference and is compatible with Qt modules offered under LGPLv3 or GPLv3, provided the selected Qt module is actually used under an applicable compatible licence. Do not combine GPLv3 code with GPLv2-only components unless a separate compatible licensing path is verified. Audit every Qt module and transitive dependency at the exact pinned version.

**Documentation:** CC BY-SA 4.0 for Helena-authored project documentation. **Shipped original non-software creative assets** (for example, character artwork, models and animation assets) may use CC BY-SA 4.0 where the contributor has the rights and explicitly agrees. Do not apply these project licences automatically to user-created Astral Studio outputs, private memories, user files, model outputs, or third-party assets. Every third-party model, voice, dataset, font, icon, texture and other asset retains its own licence and provenance record.

**Contribution policy:** Contributors retain copyright; do not require copyright assignment. Maintain clear source/provenance records and require contributors to confirm they have the right to submit each contribution under its indicated licence. Do not require public legal names, personal email addresses or a DCO sign-off until a privacy-conscious contribution process has been reviewed. DCO 1.1 records that submitted personal information and sign-offs may be retained indefinitely; avoid imposing this without a clear need and transparent policy. No CLA is selected for 1.0.

**Compliance:** Use SPDX identifiers in file headers/metadata where appropriate and maintain a machine-readable licence inventory/SBOM. Include required licence texts and notices in distributions. Reject unlicensed or unclear-provenance assets from shipped builds until resolved. Model and voice licences must be evaluated independently of inference-engine code licences.

Research references:
- Qt licensing/module table: https://doc.qt.io/qt-6/licensing.html
- Qt open-source obligations: https://www.qt.io/development/open-source-lgpl-obligations
- GNU GPL compatibility FAQ: https://www.gnu.org/licenses/gpl-faq.html
- CC BY-SA 4.0 legal code: https://creativecommons.org/licenses/by-sa/4.0/legalcode.en
- DCO 1.1 and public-record implications: https://www.eclipse.org/legal/dco/dco.html and https://bestpractices.linuxfoundation.org/ip/contribution-mechanisms-dco.html

**Status:** GPL-3.0-or-later for code and CC BY-SA 4.0 for documentation are selected project directions. Complete a full repository/dependency/asset provenance and compatibility audit before adding final licence files or shipping bundled assets. This is an engineering recommendation, not legal advice.
## Credential vault and encrypted backups — selected direction
**Credential storage:** Use the freedesktop Secret Service API as the Linux desktop credential-store interface. On KDE, KWallet's current framework exposes a Secret Service-compatible interface; on other Linux desktops use the available Secret Service provider. In Rust, use the maintained `keyring` crate with its platform-appropriate backend after pin/version and licence review. This gives a path to Windows Credential Manager and macOS Keychain adapters later. Probe the actual provider at startup and handle locked/unavailable stores explicitly.

**Fail-closed rule:** Never silently fall back to plaintext files, environment variables, logs or database columns when the OS credential store is unavailable. If the store is unavailable, disable saving/using new external credentials and explain how to restore the desktop keyring. Keep credential metadata separate from secret values. Restrict secrets to trusted core/provider connectors; plugins and general AI workers receive only narrowly scoped brokered operations, never general-purpose tokens. Do not log secrets, request headers, raw auth payloads or decrypted private records.

**Local data protection:** Store Helena data in user-owned XDG data/config/state/cache directories with restrictive directory/file permissions. Do not treat file permissions or the desktop keyring as protection against malware already running as the same user; document the threat model. Use OS full-disk encryption where available but do not assume it is enabled. Sensitive-memory encryption at rest requires a separate design/benchmark and must not be improvised by application code.

**Encrypted backups:** Use the interoperable age file format as the selected direction for encrypted backup archives. Support user-controlled passphrase or recipient-based encryption, keep recovery material separate from the backup, verify archive integrity and perform restore tests. Do not store the only decryption key inside the same backup. The Rust age crate is currently pre-1.0/beta in its documentation; do not adopt it blindly as a core dependency. Select a vetted compatible implementation/CLI or re-evaluate the library when its maturity and maintenance are acceptable. Backups remain opt-in/configurable and external destinations require permission.

Research references:
- freedesktop Secret Service API: https://specifications.freedesktop.org/secret-service/latest/
- KDE KWallet Secret Service support: https://github.com/KDE/kwallet
- Rust keyring crate: https://docs.rs/keyring/latest/keyring/
- age format and Rust library: https://docs.rs/age/latest/age/ and https://github.com/FiloSottile/age

**Status:** Secret Service + Rust keyring integration and age-format encrypted backups selected as the direction. Verify KWallet/Secret Service behaviour on the target CachyOS desktop, locked/unavailable states, credential revocation and backup/restore before release.
## AI provider gateway and zero-spend policy — selected architecture
**Single authority:** Implement a Rust-owned Model Gateway and provider registry inside the trusted core. It owns provider selection, capability metadata, credentials access, quotas, request limits, retries/fallbacks and spend policy. Python workers request model operations through versioned Protobuf/gRPC contracts; they do not independently select providers or store general provider credentials. This keeps external model traffic and the zero-spend gate under one authority.

**HTTP clients:** Use Tokio-compatible Rust `reqwest` for provider HTTPS requests, with strict TLS verification, redirect restrictions, explicit connect/read/total timeouts, bounded response sizes and streaming cancellation. Python uses `httpx.AsyncClient` for other authorised asynchronous HTTP integrations where a Python library is appropriate. Do not add an independent API proxy/gateway for 1.0.

**Provider abstraction:** Define a small provider-neutral request/response interface and explicit capability declarations per model: context limits, input modalities, structured output, tool-call support, streaming, token accounting, rate limits, region/retention policy and cost classification. Use an OpenAI-compatible adapter only for documented compatible endpoints; implement native adapters when compatibility is incomplete. Never assume compatibility from a provider's marketing claim. Validate model capabilities with contract tests.

**Zero-spend enforcement:** Default-deny all remote model calls. A provider/model is eligible only when its current terms/pricing are reviewed and its cost is explicitly verified as zero for the intended usage. Unknown, missing, ambiguous or changed pricing; uncertain billing status; quota exhaustion; absent usage metadata; or policy-service failure means block the request before network transmission. Do not rely solely on provider-reported price or a third-party proxy's budget counter. Enforce local request/token/concurrency quotas and retain an auditable usage record. No paid/chargeable request can be made unless the owner explicitly changes the spending policy through a separate approval flow; no agent or plugin can do this.

**Privacy, eligibility and audience policy:** Before sending context, apply the local privacy firewall, classify data and minimise the payload. The provider registry must store a dated, source-linked compliance manifest per provider and per model: minimum account age; permitted application audience (including whether consumer-facing or under-18-accessible applications are prohibited); geographic availability; model-specific terms; pricing mode and charge triggers; free-tier quota/expiry; prompt retention, human review and training use; subprocessors/region where published; tool/data capabilities; and last-verified date. The Rust Model Gateway fails closed if any required field is unknown, stale, contradictory or incompatible with the intended user/application audience. A provider's "free" label is not sufficient evidence of zero cost; metered tools, search grounding, paid fallbacks, billing-linked projects, auto-recharge and over-quota behaviour must all be checked. No automatic upgrade, billing activation or paid fallback.

Do not automate account creation, bypass age checks, misstate age, route through proxies to evade restrictions, or represent a provider as available when its terms do not permit the account holder or the Helena application audience. Provider-specific eligibility decisions must be based on current first-party terms, not a third-party aggregator's compatibility list or an old terms summary. Any provider with an 18+ account requirement or an application-audience restriction incompatible with Helena is unavailable; do not configure credentials, misstate age, or route through a proxy to evade it. A third-party review is useful as a lead, never as a substitute for the provider's own terms. Revalidate each provider independently before enabling it.

**External data policy:** Local/private memory, credentials, personal files, sensor streams, camera/audio data and account content are local-only by default. Online workers receive only a task-specific, minimised context package after explicit disclosure permission. Provider-specific free-tier training/review terms must be reflected in the disclosure UI; do not send sensitive/confidential/personal data to any provider whose terms allow it to be used for model improvement or human review.

**Why no LiteLLM proxy in 1.0:** LiteLLM has broad provider support and budget/rate-limit features, but a separate proxy plus its configuration/database/cache would duplicate the Model Gateway and create another policy/configuration surface. A single-user local product benefits from a smaller Rust-owned authority. Reconsider only if provider breadth or operational needs materially justify it.

Research references:
- Reqwest async Tokio HTTP client: https://docs.rs/reqwest/latest/reqwest/
- HTTPX async client and streaming: https://www.python-httpx.org/async/
- LiteLLM budgets/rate limits (evaluated alternative): https://docs.litellm.ai/docs/proxy/budgets and https://docs.litellm.ai/docs/proxy/organization_budgets

**Status:** Rust-owned Model Gateway and fail-closed zero-spend policy selected. Exact provider allowlist, model catalogue and eligibility/pricing review are maintained as changeable data and must be revalidated before activation.
## Local inference engine boundary — selected direction
Use upstream `llama.cpp` with `llama-server` and GGUF as the initial local inference runtime. Rust owns process lifecycle, model selection, resource limits, request validation, health checks, cancellation and restart policy. The inference server is an untrusted model-execution subprocess: it has no credentials, filesystem authority, tool permissions, memory-write authority or provider-routing authority.

Bind the inference server to loopback only and do not expose its web UI in production. The Rust gateway sends only bounded, task-required context and validates structured output against versioned schemas. Tool calls emitted by a model are proposals; Rust independently checks tool existence, arguments, permissions and user-approval requirements.

Use CUDA when detected and stable; support partial layer offload, CPU-only fallback and controlled model unload. The scheduler reserves resources for the desktop shell, renderer, audio and OS. Begin with a 4K context, one active generation, bounded prompt/batch sizes and conservative GPU offload. A model's advertised maximum context is not the target laptop's usable context. Never silently download, hot-swap or change the active model; require owner approval. Record exact repository, revision, file SHA-256, quantisation, licence, provenance and evaluation result.

llama.cpp provides OpenAI-compatible endpoints, schema-constrained JSON, tool-use support and CPU/GPU inference. Its CUDA build is documented upstream. These capabilities do not replace Helena's Rust policy gateway.
- Server/API documentation: https://github.com/ggml-org/llama.cpp/tree/master/tools/server
- CUDA/backend build documentation: https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md

## Initial local coordinator model profile — benchmark shortlist
**Primary benchmark candidate:** IBM Granite 4.2 3B, official GGUF distribution, Q4_K_M quantisation. The official model card describes reasoning, tool calling, agentic workflows and multilingual dialogue; the GGUF repository provides a llama.cpp path. The Q4_K_M file is approximately 2.24 GB. Start evaluation with a 4,096-token context budget, one active generation and adaptive CPU/GPU layer offload. This is a starting profile, not a claim that the model will fit entirely in 4 GB VRAM or meet latency targets.

**Comparison candidate:** Qwen3.5 2B, Apache-2.0. It is smaller and publishes thinking/non-thinking modes and tool-use evaluations. However, its official card describes its intended use as prototyping, task-specific fine-tuning and research/development, so do not assume it is suitable as the production coordinator. Include it only as a low-memory comparison.

**Selection policy:** Do not lock a production default model until both candidates (and any later replacement) pass the same Helena-specific evaluation set: tool selection/argument accuracy, task decomposition, refusal/permission-boundary compliance, JSON/Protobuf planning output, instruction following, multilingual behaviour, hallucination rate, latency, tokens/sec, peak RAM/VRAM, thermal impact and long-run stability. Keep the model catalogue replaceable. Download weights only after explicit user selection; never commit weights to Git. Store model ID, exact revision/hash, quantisation, licence, provenance and evaluation results.

**Context/resource policy:** Begin at 4K context and measure. Test 8K only if RAM/VRAM and latency allow; do not use the advertised 128K/262K maximum as the laptop default. Use resource-manager-controlled offload and a single generation by default; pause or reduce background AI work when the owner is active or resources are constrained. Exact CPU identifier, GPU driver and available VRAM must be measured on the target machine.

Research references:
- Granite 4.2 3B model card: https://huggingface.co/ibm-granite/granite-4.2-3b
- Official Granite 4.2 3B GGUF: https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF
- Qwen3.5 2B model card and intended use: https://huggingface.co/Qwen/Qwen3.5-2B

**Status:** Granite 4.2 3B Q4_K_M is the primary benchmark candidate; Qwen3.5 2B is a comparison candidate. Production model selection is pending target-hardware and Helena-specific quality evaluation.
## Initial speech model profiles — benchmark shortlist
The speech runtime remains sherpa-onnx; this section selects initial model candidates, not a universal language promise.

**Streaming ASR primary candidate:** `csukuangfj/sherpa-onnx-streaming-zipformer-en-2023-06-26`, INT8 ONNX encoder/decoder/joiner. It is an English-only streaming transducer trained on LibriSpeech and supports microphone recognition. Because its training domain is read English speech, test conversational speech, varied accents, room noise and microphone quality; do not assume equal accuracy for every speaker. Keep partial transcripts revisable until endpoint/finalisation.

**Multilingual ASR fallback:** sherpa-onnx Whisper multilingual, beginning with a tiny/base-size model selected by benchmark. Whisper integration is non-streaming, so run it on bounded completed utterances or as an explicit multilingual mode rather than pretending it has the same streaming latency. Model identifiers ending in `.en` are English-only; select a multilingual checkpoint for fallback.

**VAD:** Silero VAD through sherpa-onnx, initially INT8 where supported. VAD runs locally, uses bounded ring buffers and only segments speech; it does not itself grant permission to record or retain audio.

**TTS primary candidate:** Kokoro 82M English v0.19 through sherpa-onnx, with one user-selected speaker ID saved in the voice profile. It has multiple speakers and Apache-2.0 model weights/voicepacks. The model's eSpeak NG phonemisation dependency has separate GPLv3 licensing; audit the exact sherpa model archive and its bundled `espeak-ng-data`, include correct notices, and prefer a verified system dependency/separate data package if supported by the pinned sherpa version. Do not mislabel the entire archive as Apache-2.0 without auditing all contents.

**TTS fallback candidate:** Matcha English LJSpeech through sherpa-onnx for lower-resource operation; benchmark quality and latency against Kokoro. It has a smaller model footprint but a limited speaker choice. The voice remains user-selectable; do not hardcode a gender or personality stereotype. Do not clone a real person's voice.

**Audio pipeline:** Rust owns microphone permission, visible recording state, device selection, audio buffering, VAD gating, ASR lifecycle, barge-in, playback cancellation, TTS queue and shutdown. Keep raw audio in short-lived bounded buffers; no raw-audio retention by default. Voice activity or speaker recognition never grants identity certainty; speaker identification remains off unless explicitly enabled with informed consent.

Research references:
- sherpa-onnx streaming Zipformer English and LibriSpeech domain: https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html
- sherpa-onnx Whisper multilingual/non-streaming support: https://k2-fsa.github.io/sherpa/onnx/pretrained_models/whisper/index.html
- Silero VAD models: https://k2-fsa.github.io/sherpa/onnx/vad/silero-vad.html
- Kokoro sherpa-onnx model variants and speaker IDs: https://k2-fsa.github.io/sherpa/onnx/tts/pretrained_models/kokoro.html
- Kokoro model licence and eSpeak NG dependency: https://huggingface.co/hexgrad/Kokoro-82M
- Matcha sherpa-onnx model catalogue: https://k2-fsa.github.io/sherpa/onnx/tts/pretrained_models/matcha.html

**Status:** Zipformer INT8 + Whisper multilingual fallback, Silero VAD, Kokoro English TTS + Matcha fallback are the 1.0 benchmark shortlist. Exact default voice and model pack are selected after quality, accent, language, latency, licensing and resource tests.
## Memory embedding runtime and model — selected direction
**Runtime:** Use `fastembed-rs` (Apache-2.0) inside the Rust-owned memory service. It provides local ONNX-based embeddings and supports `intfloat/multilingual-e5-small`; no Python embedding sidecar is required. Pin the crate/runtime and audit transitive dependencies.

**Model:** Use `intfloat/multilingual-e5-small` (MIT) as the initial embedding model: 384 dimensions, 12 layers, 512-token input limit, trained for roughly 100 languages. Low-resource languages may have reduced quality. Apply the required prefixes exactly: `passage: ` for stored memory chunks and `query: ` for retrieval queries, including non-English text. Normalize embeddings consistently and use cosine/dot-product ranking only with the matching normalization convention.

**Retrieval:** Keep SQLite FTS5/BM25 as the dependable lexical path. Store vectors and metadata (model ID, revision/hash, dimensions, normalization, chunker version, creation time) in SQLite. Begin with bounded exact in-process similarity ranking; do not add a separate vector database or SQLite vector extension until measured corpus size/latency justifies it. Hybrid retrieval combines lexical and semantic candidates, applies importance/sensitivity/temporal/context filters, and preserves provenance. No semantic result can bypass sensitivity or access controls.

**Chunking and migrations:** Split long records into stable, overlapping chunks before embedding; respect the model's 512-token limit and do not silently truncate away meaningful memory. Re-embed when model revision, chunking or preprocessing changes; retain model/version metadata so stale vectors can be identified and rebuilt. Embeddings are derived data and must be deleted/rebuilt when the canonical Markdown record is corrected, superseded or deleted. Generate embeddings in bounded background batches so memory capture and foreground interaction remain responsive.

Research references:
- FastEmbed Rust model list and ONNX runtime: https://docs.rs/fastembed/latest/fastembed/ and https://docs.rs/fastembed/latest/fastembed/enum.EmbeddingModel.html
- FastEmbed Rust repository/licence: https://github.com/Anush008/fastembed-rs
- Multilingual E5 model card, 384 dimensions, 100 languages, 512-token limit and query/passage prefixes: https://huggingface.co/intfloat/multilingual-e5-small

**Status:** FastEmbed Rust + multilingual-E5-small selected for the initial memory embedding path. Validate retrieval quality, multilingual behaviour, CPU/RAM use and index rebuilds on the target machine.
## Audio device I/O — selected implementation
Use **CPAL 0.18.x** as the Rust-owned cross-platform audio device I/O abstraction. On CachyOS/Linux enable the native PipeWire backend and prefer it at runtime; retain PulseAudio and ALSA as fallbacks. CPAL 0.18 adds native PipeWire and PulseAudio backends, with PipeWire preferred when available. Keep device enumeration, input/output stream lifecycle, sample-format negotiation and device-change handling behind a stable Helena audio interface. Windows compatibility uses CPAL's WASAPI backend; macOS uses CoreAudio.

Audio callbacks must remain real-time safe: no model inference, disk I/O, blocking locks, network operations, unbounded allocation or logging that can block. Use bounded preallocated/ring buffers to hand audio to worker threads. Handle device hot-plug, default-device changes, suspend/resume, sample-rate/channel conversion and stream errors. Resampling and denoising occur outside the callback. Microphone permission and visible indicators remain owned by the Rust permission/audio state machine; CPAL device availability is not permission.

Research references:
- CPAL supported platforms and backends: https://github.com/RustAudio/cpal
- CPAL 0.18 native PipeWire/PulseAudio release notes: https://github.com/RustAudio/cpal/releases

**Status:** CPAL 0.18.x selected; native PipeWire is the preferred CachyOS backend. Validate the actual PipeWire session, microphone/speaker devices, hot-plug, latency, suspend/resume and fallback behaviour on the target laptop.
## Qt desktop shell implementation — selected direction
**Prototype target:** Qt 6.12.x, C++17 host, Qt Quick/QML UI, CMake build. Pin the exact tested patch release and toolchain in CI once verified against CachyOS packages. Keep C++ limited to application bootstrap, native window/desktop integration (including QSystemTrayIcon/QMenu) and the QLocalSocket JSON-RPC bridge. Use QApplication because the tray integration uses Qt Widgets; do not use Widgets for Helena's main UI, which remains Qt Quick/QML. QML owns presentation and ephemeral UI state; Rust remains authoritative for application state, permissions, memory, task orchestration and all privileged operations.

**Initial Qt modules:** Qt Core, Gui, Qml, Quick, QuickControls2, QuickLayouts, Network (QLocalSocket) and Widgets (QSystemTrayIcon/QMenu only). Use Qt Quick Controls with a custom Helena theme and a conservative built-in style baseline. Avoid Qt Quick 3D because Godot owns the 3D hologram. Use the stable C++ QSystemTrayIcon/QMenu API for the tray; avoid the Qt Labs Platform QML SystemTrayIcon type because Qt Labs APIs are not guaranteed to remain compatible. QSystemTrayIcon uses the desktop's D-Bus StatusNotifierItem implementation on supported Linux desktops. Audit the exact Qt Widgets package/module licence and test the target compositor. Avoid adding Qt GRPC, Qt HTTP Server, Qt QML Compiler, Qt Lottie Animation, Qt Quick Timeline or other extra modules without a demonstrated requirement; the IPC design already uses QLocalSocket + JSON-RPC and QML animations. Keep dependencies and plugin deployment minimal.

**IPC boundary:** The C++ bridge connects to the Rust core through QLocalSocket and exchanges versioned JSON-RPC 2.0 messages. It validates message framing, size, protocol version and schema, but it is not a permission authority. QML calls only a narrow typed facade exposed by the C++ host; no QML component may open arbitrary local sockets, invoke shell commands or access secrets. All commands are authorised by Rust. UI state is a view of core events and must recover from reconnect by requesting a fresh snapshot.

**UI engineering:** Use `qt_add_qml_module` and CMake; keep QML modules/components feature-oriented and independently testable. Build accessible keyboard navigation, screen-reader labels, scaling, high contrast and reduced motion into the design system. Use virtualised lists for history/activity feeds and bounded rendering for widgets. Avoid expensive JavaScript loops or synchronous file/network work on the UI thread. Keep theme tokens and reusable components centralised.

**Licensing:** Use Qt modules under LGPLv3 where available (compatible with Helena's GPL-3.0-or-later application) and maintain the module-specific licence/notice inventory. Do not assume every Qt module is LGPLv3; some are GPLv3-only and some choices are offered under GPLv2. Do not use GPLv2-only components without a verified compatibility path. Do not use Qt Quick 3D or other unnecessary GPLv3 modules simply because the project is GPL.

Research references:
- Qt Quick Controls: https://doc.qt.io/qt-6/qtquickcontrols-index.html
- Qt Quick/QML: https://doc.qt.io/qt-6/qtquick-index.html and https://doc.qt.io/qt-6/qtqml-index.html
- Qt QLocalSocket: https://doc.qt.io/qt-6/qlocalsocket.html
- Qt QSystemTrayIcon: https://doc.qt.io/qt-6/qsystemtrayicon.html
- Qt Widgets/QML interoperability: https://doc.qt.io/qt-6/qtquick-quickwidgets-qmlpreviewer-example.html
- Qt CMake QML modules: https://doc.qt.io/qt-6/qt-add-qml-module.html
- Qt licensing/module table: https://doc.qt.io/qt-6/licensing.html

**Status:** Qt 6.12.x + C++17 thin host + QML/Quick Controls selected for the prototype. Final shell ADR remains conditional on CachyOS/NVIDIA/compositor tests, module licence audit, UI responsiveness/accessibility and a meaningful alternative comparison.
## External tool interoperability — MCP adapter
Use the official Rust `rmcp` SDK as the MCP client inside the trusted Rust integration layer. Pin a reviewed stable SDK release and negotiate protocol versions/capabilities with each server. Use stdio transport for local MCP servers and Streamable HTTP for remote MCP servers; do not add MCP to internal Helena component communication, which remains Protobuf/gRPC, QLocalSocket JSON-RPC and the renderer WebSocket bridge.

**MCP is an adapter protocol, not the plugin sandbox or permission authority.** A server's tool names, descriptions, annotations, prompts, resources and outputs are untrusted. Convert discovered tools into internal capability descriptors, show publisher/source and requested access, then require installation/connection and capability grants as separate owner-controlled steps. Existing grants may permit routine operations without repeated prompts, but sensitive/high-impact actions still require confirmation. Every call is re-authorised by the Rust permission engine at execution time. Validate JSON Schema, arguments, response size, timeouts, concurrency and cancellation. Treat all returned text/files as untrusted data and defend against prompt injection.

**Local servers:** launch out-of-process in the selected Wasmtime/Bubblewrap isolation model. Use a sanitized environment and no general credential variables. Do not mount the whole home directory, session bus or display socket by default. Local MCP server access to network is denied unless a destination-scoped capability is granted. The server cannot access the credential store directly.

**Remote servers:** connect only through the Rust network policy and user-approved endpoint. Use the current MCP Streamable HTTP authorization requirements when OAuth is used, with secure token storage, short-lived access tokens, refresh-token protection and PKCE where required. Store credentials in the OS keyring and scope them to the specific integration. Do not expose remote MCP servers to the LAN or create inbound listeners by default.

**MCP capabilities:** For 1.0, support tools and selected resources. Disable server-initiated sampling and other capabilities that could create hidden model calls or additional authority unless a separately reviewed use case and explicit policy permits them. Helena may later expose a limited MCP server to other local tools, but this is not required for 1.0 and must receive a separate security review.

Research references:
- MCP specification and current release: https://modelcontextprotocol.io/specification/2026-07-28
- Official Rust SDK (rmcp): https://github.com/modelcontextprotocol/rust-sdk
- MCP authorization: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- MCP security and trust principles: https://modelcontextprotocol.io/specification/2025-03-26/index

**Status:** MCP client integration using official Rust SDK selected for 1.0; it does not replace the WASM/native sandbox, internal IPC or Rust permission engine.
## Hardware telemetry and resource manager — selected implementation
**General telemetry:** Use Rust `sysinfo` 0.40.x for CPU usage, memory, process, disk, network and component sensor information. Keep a long-lived `System` instance and refresh only required metrics at a bounded interval; do not repeatedly recreate it or poll at unnecessarily high frequency. Use optional component data and report unavailable sensors as unavailable, never fabricate values.

**NVIDIA telemetry:** Use `nvml-wrapper` 0.13.x as an optional runtime-loaded NVIDIA backend for VRAM, utilisation, temperature, power and clock metrics. NVML ships with the NVIDIA driver; the CUDA toolkit is not required for monitoring. Use read-only telemetry methods only. If NVML is absent or the driver is unavailable, degrade gracefully and retain general CPU/RAM monitoring.

**Future GPU backends:** Keep a vendor-neutral `GpuTelemetryProvider` interface. Add AMD SMI as an optional Linux adapter when AMD hardware is supported; basic device discovery can use DRM/sysfs. Do not add AMD dependencies to the initial NVIDIA-first build. Intel and Apple backends are future platform adapters. Thermal/battery metrics use available sysinfo components and OS interfaces such as Linux sysfs/UPower; missing sensor data is represented explicitly.

**Resource scheduling:** Implement policy in Rust, not in monitoring libraries. Maintain priority lanes: (1) core/active conversation and permission checks, (2) owner foreground work, (3) active voice and hologram, (4) delegated/background tasks, (5) maintenance/indexing. Enforce bounded concurrency, memory/VRAM headroom, CPU budgets, queue limits, deadlines, cancellation and cooperative pause/resume. Start with one local model generation at a time. Pause or throttle background embedding, learning and agent work under memory/thermal/battery pressure. Unload idle model workers when required, with checkpoints and safe reload. Never sacrifice permission enforcement or data integrity to meet a performance target.

**Telemetry privacy:** Collect only local operational metrics needed for scheduling and the dashboard. Do not transmit system inventory or process names externally by default. Avoid retaining detailed process histories unless the user explicitly enables diagnostics. The dashboard must distinguish measured, estimated and unavailable values.

Research references:
- sysinfo API and refresh/performance guidance: https://docs.rs/sysinfo/latest/sysinfo/
- nvml-wrapper API and runtime loading: https://docs.rs/nvml-wrapper/latest/nvml_wrapper/
- AMD SMI (future backend): https://rocmdocs.amd.com/projects/amdsmi/en/latest/

**Status:** sysinfo + optional NVML selected for 1.0; exact thermal/battery source availability and telemetry overhead must be verified on CachyOS. Resource scheduling policy remains Rust-owned and is validated under load.
## SQLite driver, migrations and durable jobs — selected implementation
**Database access:** Use SQLx 0.9.x with its Tokio + bundled SQLite driver for all Rust application SQLite access. This avoids mixing rusqlite and SQLx/libsqlite3-sys in one dependency graph and gives asynchronous database operations without blocking Tokio workers. Keep pools small and bounded. Use separate files for (a) memory indexes/metadata and (b) runtime tasks/events/audit/queue state, while Markdown remains the canonical memory record store. Use WAL mode, a bounded busy timeout, short transactions and controlled write concurrency. Never hold a write transaction across model/network/tool calls.

**FTS5:** The memory database requires SQLite FTS5. Verify at build/test/startup by creating and querying an FTS5 virtual table; do not assume a platform's system SQLite has the feature. With bundled SQLite, pin the SQLx/libsqlite3-sys version and verify its compile options. CI must fail if FTS5 is absent.

**Migrations:** Use SQLx's embedded, versioned SQL migrations for Helena-owned schemas. Commit SQLx offline query metadata if compile-time query macros are used; keep schema migrations and generated metadata in sync. Apalis owns its documented queue schema setup/migrations. Backups use SQLite's consistent backup/checkpoint facilities and include Markdown canonical records plus both databases; never copy only the main SQLite file while WAL state is active.

**Durable jobs:** Use Apalis 1.3.x with apalis-sqlite 1.2.x for persistent background job execution, backed by the runtime SQLite pool. It supplies retry, timeout, idempotency, scheduling/delay, priority and orphan recovery primitives. Keep Helena's task graph, user-facing project state, permission policy, agent planning and final-result validation in Helena's Rust orchestration layer; Apalis is only the execution queue/worker substrate. Use typed, versioned job payloads that contain references/IDs, not credentials or unnecessary private data. Enforce bounded worker concurrency and queue priorities. External side effects require stable idempotency keys and an outbox/confirmation pattern; a retried job must not repeat an irreversible action. Do not add Redis or another external broker for 1.0. Avoid Apalis workflow/DAG abstractions until a measured need exists.

Research references:
- SQLx async database toolkit and SQLite driver: https://docs.rs/sqlx/latest/sqlx/ and https://docs.rs/sqlx/latest/sqlx/sqlite/
- SQLx bundled SQLite: https://docs.rs/sqlx/latest/sqlx/sqlite/
- Apalis 1.3: https://docs.rs/apalis/latest/apalis/
- Apalis SQLite 1.2: https://docs.rs/apalis-sqlite/latest/apalis_sqlite/
- SQLite FTS5 compile requirements: https://www.sqlite.org/fts5.html
- SQLite WAL: https://www.sqlite.org/wal.html

**Status:** SQLx + bundled SQLite for app DB access and Apalis SQLite for durable jobs selected. Validate dependency compatibility, FTS5 availability, migrations, WAL backup/restore, crash recovery and duplicate-side-effect prevention before release.
## Protobuf schema governance and code generation — selected toolchain
Use **Buf CLI v1.x** (Apache-2.0) as the canonical Protobuf workspace tool for formatting, linting, compilation and breaking-change detection. Keep all shared `.proto` contracts in one versioned repository directory and use package namespaces such as `helena.core.v1`, `helena.memory.v1` and `helena.agent.v1`. Enforce strict compatibility checks against the main branch in CI. Never change/reuse a field number; reserve removed field numbers and names. Add fields compatibly and version service/package boundaries deliberately.

**Generated bindings:** Generate Rust Tonic/Prost bindings using `tonic-prost-build` with pinned crate versions. Generate Python gRPC bindings using `grpcio-tools` from the exact same `.proto` sources. Buf is the schema governance tool; local language-specific generators are pinned in their respective build environments. Generated code is never manually edited. CI regenerates bindings and fails if committed/generated outputs are stale. Do not require Buf Schema Registry accounts or remote plugins for ordinary local development.

**Schema evolution:** Every request/response has explicit protocol versioning and defined optional/default semantics. Use additive compatible changes; do not rename/remove fields or change wire types without a versioned migration plan. Keep serialized durable job payloads separately versioned from RPC messages; RPC compatibility does not automatically guarantee job-payload compatibility.

Research references:
- Buf CLI and schema governance: https://buf.build/docs/cli/
- Buf breaking-change detection: https://buf.build/docs/breaking/
- Tonic Prost code generation: https://docs.rs/tonic-prost-build/latest/tonic_prost_build/
- Python gRPC code generation: https://grpc.io/docs/languages/python/basics/

**Status:** Buf CLI + pinned Tonic/Prost Rust generation + grpcio-tools Python generation selected. CI must enforce schema lint, compatibility and generated-code freshness.
## Observability and dependency security tooling — selected direction
**Rust diagnostics:** Use `tracing` with `tracing-subscriber` for structured, span-aware asynchronous diagnostics and `tracing-appender` for non-blocking rolling file output. Include task ID, component, operation, correlation ID, duration and error class where safe. Do not record prompt/response bodies, private memory content, credentials, auth headers, raw audio or sensor payloads.

**Python diagnostics:** Use `structlog` with JSON output and context variables for task/correlation IDs. Forward structured events through the approved local diagnostics pipeline; do not create a separate remote telemetry service. Correlation IDs propagate across gRPC metadata and task records.

**Storage/retention:** Logs live under the user's XDG state directory, use bounded size/rotation/retention, and are distinct from the user-facing activity timeline and durable audit events. The activity timeline stores only necessary task metadata; the security audit records sensitive permission decisions separately. Diagnostic export is opt-in, sanitised and reviewed before sharing. No telemetry leaves the device by default.

**Dependency security:** Run `cargo-deny` in CI for Rust licence policy, advisories, duplicate/banned crates and allowed sources. Run `pip-audit` against the locked Python environment/export for known vulnerabilities and SBOM generation where appropriate. Pin `Cargo.lock` and `uv.lock`; use frozen/locked installs in CI. These scanners detect known issues and policy violations; they do not prove a package is trustworthy or detect all malicious code. Maintain source provenance, review new dependencies, and keep untrusted code sandboxed.

Research references:
- Rust tracing and subscriber: https://docs.rs/tracing/latest/tracing/ and https://docs.rs/tracing-subscriber/latest/tracing_subscriber/
- Non-blocking rolling logs: https://docs.rs/tracing-appender/latest/tracing_appender/
- Python structlog: https://www.structlog.org/en/stable/
- cargo-deny: https://embarkstudios.github.io/cargo-deny/
- pip-audit: https://pypi.org/project/pip-audit/

**Status:** tracing/structlog and cargo-deny/pip-audit selected as the default diagnostics and dependency-security toolchain. No external telemetry exporter is enabled by default.
## Python worker runtime — final baseline
Use **CPython 3.14, GIL-enabled build** for the 1.0 Python worker environment. Current published CPython 3.14 Linux x86-64 wheels exist for grpcio 1.86.0 and grpcio-tools 1.86.0. MediaPipe Tasks officially supports Python 3.9–3.14 on Linux x86-64 with glibc >=2.28. Sherpa-onnx wheel availability and native runtime compatibility must still be checked against the exact pinned version. Pydantic 2.x and uv support this baseline. Pin the exact patch version in the development/runtime configuration and use `uv` with committed `uv.lock`. Do not select free-threaded CPython by default; extension compatibility and measured benefit do not justify it for 1.0.

Use built-in `asyncio` and `grpc.aio` for async worker services, and Pydantic 2.x for validation of model/worker payloads at process boundaries. Protobuf remains the cross-language contract source of truth; Pydantic models are internal validation types, not a competing RPC schema. Do not add FastAPI/HTTP endpoints when gRPC already serves the internal API. Keep AI/skill services in a small number of long-lived, supervised worker processes rather than one process per skill. Isolate speech/ML workers from the core and from each other where failure or native-library conflicts justify it. CPU-bound pure-Python work uses bounded process workers or native libraries; do not assume asyncio makes CPU work parallel.

Do not make PydanticAI a mandatory 1.0 dependency. Python workers use direct typed service logic and request remote model operations from the Rust Model Gateway. A specialist worker may prototype PydanticAI behind the same gateway only if it demonstrably improves a task and does not bypass Rust policy, provider routing or spend enforcement.

Research references:
- CPython support in uv: https://docs.astral.sh/uv/reference/policies/python/
- grpcio supported Python versions/wheels: https://pypi.org/project/grpcio/
- sherpa-onnx supported Python wheels: https://pypi.org/project/sherpa-onnx/
- Pydantic supported Python versions: https://pypi.org/project/pydantic/

**Status:** CPython 3.14 GIL-enabled + uv + asyncio/grpc.aio + Pydantic 2.x selected for 1.0. Re-check wheel availability and native dependency compatibility when pinning the final lockfile.
## Linux desktop awareness and control — selected integrations
**Screen capture:** Use the XDG ScreenCast portal and PipeWire for monitor/window capture. A session begins only after the portal's user-facing authorisation flow succeeds. Persisted sessions are opt-in and revocable. The Rust permission manager tracks active capture state and drives a visible indicator; stop capture immediately when revoked, paused, logged out or the portal session ends. Capture only selected sources and apply exclusions/redaction before any model receives frames.

**Semantic UI access:** Use the Linux AT-SPI accessibility bus through the Rust `atspi` crate for accessible names, roles, states, events and supported actions. Prefer semantic accessibility data over screenshots when available. Treat application-provided accessibility labels/content as untrusted. If an application exposes no usable accessibility tree, use vision only during an explicitly authorised ScreenCast session; report uncertainty and never pretend unavailable content is visible.

**Input control:** Use the XDG RemoteDesktop portal, with EIS/libei as the preferred input path, for keyboard/pointer control. Request only the device types needed for the task. The portal's Start consent flow is mandatory. Screen viewing and input control are separate capabilities. Never use hidden low-level input injection to bypass the portal or compositor consent. Clipboard access is a separate capability and must be requested only when required.

**Filesystem:** Use Rust `cap-std` for capability-based file access in tools and integrations. Pass a directory capability scoped to the approved root and operate on relative paths. Do not hand plugins or model-generated tool code raw unrestricted paths or the process-wide filesystem. Validate symlinks, path traversal, file type and re-check the capability at execution time. User-selected directories and exclusions are represented as explicit grants.

**Desktop-specific adapters:** Prefer standard XDG portals and AT-SPI. Add a KDE/KWin adapter only for window-management operations that cannot be achieved through standards; keep it behind a replaceable `WindowManagerProvider` and test on the actual Plasma version. Other desktop environments require their own adapter; do not assume X11 APIs work on Wayland.

Research references:
- XDG ScreenCast portal: https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.ScreenCast.html
- XDG RemoteDesktop portal and EIS: https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html
- AT-SPI accessibility stack: https://ubuntu.com/desktop/docs/en/latest/explanation/accessibility-stack/
- Rust AT-SPI crate: https://docs.rs/atspi/latest/atspi/
- cap-std capability filesystem: https://docs.rs/cap-std/latest/cap_std/

**Status:** XDG ScreenCast/RemoteDesktop portals + PipeWire/EIS, AT-SPI and cap-std selected for Linux desktop integration. Validate on CachyOS/KDE/Wayland and X11 fallback. Screen, input, clipboard, microphone, camera and file permissions remain separate and revocable.
## Browser automation and terminal execution — selected implementation
**Browser:** Use Playwright Python with its bundled Chromium as the 1.0 browser automation engine. Keep it in a supervised, sandboxed Python worker communicating with Rust over gRPC. Use an isolated Helena-owned profile under the XDG data directory, never the user's default browser profile. Unauthenticated research uses ephemeral contexts. Authenticated sessions use the Helena profile only after the user signs in and grants the relevant account/site capability. Do not import personal browser cookies or password stores. Persistent profile storage is sensitive: restrict filesystem permissions and test the bundled Chromium's OS keyring integration; if cookies/credentials would be stored in plaintext, disable persistent authenticated state and use temporary sessions instead. Never export raw cookies/tokens to models or logs.

Downloads go only to per-task workspaces, are treated as untrusted files and are never auto-executed. Use headed/visible mode for interactive tasks where practical and show current browser activity in Helena's UI. Apply navigation safety checks (HTTP/HTTPS only by default, block local/private network destinations and file URLs unless explicitly authorised, revalidate redirects/DNS results to reduce SSRF). Browser content, DOM, accessibility snapshots and downloaded files are untrusted; defend against prompt injection. Submitting forms, sending messages, publishing, purchases or other consequential external actions require explicit owner confirmation at the point of action, even if the page requests otherwise.

**Terminal/process execution:** Use Rust `tokio::process::Command` with an explicit executable and argument vector. Do not construct shell command strings from model output; shell invocation is disabled by default. Set a task-scoped working directory, sanitized environment, bounded stdin/stdout/stderr, timeout, cancellation, process-count and resource budgets. Execute untrusted commands in Bubblewrap with only the task workspace and declared read-only dependencies mounted. Use cap-std for filesystem operations. New executables, network access, system-wide package installation, privileged operations and writes outside the task workspace require separate grants; never use sudo automatically. Use isolated Git worktrees for code-editing tasks and verify diffs/tests before presenting results.

Research references:
- Playwright Python browser automation: https://playwright.dev/python/docs/intro
- Playwright browser-context isolation: https://playwright.dev/python/docs/browser-contexts
- Playwright authentication/storage state: https://playwright.dev/python/docs/auth
- Tokio process API: https://docs.rs/tokio/latest/tokio/process/
- Bubblewrap: https://github.com/containers/bubblewrap

**Status:** Playwright Python + dedicated Chromium profile selected for browser automation. Tokio process execution + Bubblewrap + cap-std selected for terminal/file task boundaries. Persistent browser authentication remains conditional on verified keyring-backed storage.
## Camera and environmental awareness — selected local pipeline
**Camera capture on Linux:** Use the XDG Camera portal (`org.freedesktop.portal.Camera`) to request camera access, then consume the authorised PipeWire remote using the Rust `pipewire` bindings (0.10.x). Do not open V4L2 devices directly as a fallback that bypasses portal consent. Future Windows/macOS camera capture uses separate OS permission adapters behind a `CameraCaptureProvider` interface.

**Vision processing:** MediaPipe Tasks officially supports Python 3.9–3.14 and Linux x86-64 with glibc >=2.28. Use MediaPipe Tasks in the CPython 3.14 worker for the initial local vision tasks: Holistic Landmarker (pose, hand and face landmarks), with optional Object Detector only after a separate model/quality/resource review. The first release uses landmarks for coarse presence, posture, gesture and head-orientation context; it does not identify a person's identity. Do not infer health conditions, emotions or intent as facts from pose/face landmarks. Process downsampled frames at a bounded low rate; send only task-scoped frames from Rust to the worker; do not record video or retain raw frames by default. The camera permission is separate from screen capture and microphone permission and has its own visible indicator, pause and revocation.

**Ambient sound events:** Use YAMNet's 521-class audio-event classifier as the initial benchmark candidate, exported to ONNX and run with ONNX Runtime CPU in a separate bounded worker. Use a provenance-verified ONNX conversion and compare outputs against the reference model before accepting it. The model uses approximately 0.975-second input windows and has 3.7M weights; its scores are not calibrated probabilities and its classification quality is limited. Treat results as uncertain low-stakes observations only; never trigger consequential actions based solely on a sound label. The model weights/code are Apache-2.0; the AudioSet class map is CC BY-SA 4.0 and needs its own notice. Ambient sound recognition has a separate opt-in microphone capability from conversational speech recognition. Keep only coarse event labels/timestamps when the user enables environmental memory; raw audio is discarded by default.

**Privacy/social rules:** No stranger profiling. Presence/gesture awareness does not equal identity recognition. Familiar-person recognition is disabled by default and requires a separate explicit owner decision, informed consent from the person being enrolled, local-only processing, retention/deletion controls and a dedicated privacy review. Helena waits for the owner to introduce guests and must not autonomously greet or identify them.

Research references:
- XDG Camera portal: https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Camera.html
- PipeWire Rust bindings: https://pipewire.pages.freedesktop.org/pipewire-rs/pipewire/
- MediaPipe Python setup and supported Python versions: https://developers.google.com/edge/mediapipe/solutions/setup_python
- MediaPipe Holistic Landmarker: https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker
- MediaPipe Python support matrix: https://developers.google.com/edge/mediapipe/solutions/setup_python
- grpcio CPython 3.14 wheels: https://pypi.org/project/grpcio/1.86.0/
- grpcio-tools CPython 3.14 wheels: https://pypi.org/project/grpcio-tools/
- YAMNet model and 521 classes: https://www.tensorflow.org/hub/tutorials/yamnet and https://github.com/tensorflow/models/tree/master/research/audioset/yamnet
- ONNX Runtime Python: https://onnxruntime.ai/docs/get-started/with-python

**Status:** XDG Camera portal + PipeWire + MediaPipe Tasks selected for local camera awareness; YAMNet ONNX + ONNX Runtime CPU selected as ambient-sound benchmark direction. Exact model assets require approval, provenance/licence review and target-hardware evaluation.


## FreeLLMAPI evaluation — optional upstream aggregator candidate
**Candidate:** [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi), MIT-licensed, self-hosted, OpenAI-compatible multi-provider router. Its current project README reports a catalogue of approximately 87 upstream providers, 1,313 endpoints and roughly 10.1 billion tokens/month of aggregate listed free-tier capacity. This is a catalogue-wide sum, not an entitlement or guaranteed allowance for one user. Actual usable capacity depends on the individually available provider keys/keyless routes, eligibility, per-provider limits and current uptime.

**Potential role:** Optional local inference-routing backend for the Rust Model Gateway, never Helena's coordinator, permission authority, privacy firewall or spend authority. The Rust gateway must remain the only ingress point for remote model calls. It must know and authorise the actual upstream provider/model before sending any user context. Configure only explicitly approved provider/model routes; disable opaque automatic fallback across unreviewed providers. Every fallback must be checked against the same current eligibility, privacy and zero-cost policy before the request is transmitted. Pin the selected provider/model where possible and verify the returned route metadata.

**Important caveats:** FreeLLMAPI's own README describes the project as intended for personal experimentation, not a production SLA. It warns that upstream free quotas change without notice, availability and latency vary, and effective model quality may decline as stronger models exhaust their daily limits. The free catalogue is a monthly snapshot that may lag the live catalogue by 30 days. Premium live-catalog access is paid and is excluded by Helena's zero-spend policy. The project privacy policy says the router runs locally and prompts/completions go to the configured upstream providers rather than FreeLLMAPI's servers; therefore upstream data terms still govern each request. The router stores upstream keys encrypted in its own SQLite database, which creates a second credential store that must be reviewed against Helena's Secret Service design.

**Integration constraints and open questions:**
- Audit exact upstream repository, commit/tag, MIT licence, dependency tree, security posture, update/signature verification and supply-chain provenance before bundling or recommending it.
- Prefer an optional separately supervised localhost service; bind to loopback only. Do not expose its dashboard, API, MCP surface or admin endpoints to the LAN or internet.
- Verify authentication, CSRF/origin protections, local port ownership, process isolation, secret encryption/key handling, backups and secure deletion.
- Establish whether exact provider/model pinning and fallback-chain restrictions are sufficiently strong to prevent an unapproved upstream from receiving a request.
- Ensure provider identity and model identity are available before dispatch, not merely in response metadata.
- No paid Premium catalog, paid endpoint, automatic upgrade, billing-linked fallback or over-quota charge.
- Compare resource use, reliability, failover correctness and data-flow visibility against native Rust adapters.
- If any policy boundary cannot be enforced, do not use FreeLLMAPI as a runtime backend; retain native provider adapters and optionally use its public catalogue as research input only.

**Status:** Promising optional integration candidate; not selected as a production dependency. A dedicated feasibility/security task is required before any implementation decision.


## Account and service integrations — selected authorization architecture
**Standards:** Use OAuth 2.0 Authorization Code flow with PKCE S256 for native desktop delegated access, following IETF RFC 8252 and RFC 9700. Open the authorization and consent page in the system's external browser; never embed provider login pages in Qt WebEngine/WebView. Use a loopback callback on 127.0.0.1 with an ephemeral port and one-time listener, exact callback path, cryptographically random single-use `state`, PKCE verifier bound to that transaction, strict callback parsing and immediate listener shutdown. Bind the callback to the expected issuer/provider to prevent mix-up attacks. Do not use the implicit grant or resource-owner-password grant. Do not use a device-code flow unless a specific provider requires it and a separate security review approves it.

**Rust implementation:** Use the maintained `oauth2` crate (5.x) for OAuth protocol primitives and `openidconnect` (4.x) only where OpenID Connect authentication/identity is needed. Reuse Helena's Tokio + reqwest HTTP stack with redirects disabled for token/JWKS/metadata requests; apply strict HTTPS, host allowlists, timeouts, response-size limits and issuer/audience/nonce/signature/expiry validation. Do not dynamically trust arbitrary discovery URLs supplied by plugins or model output. Pin compatible versions and audit transitive dependencies before implementation.

**Credential lifecycle:** Store access/refresh tokens in the OS Secret Service/keyring through the existing Rust credential abstraction. Never put tokens in URLs, QML state, logs, crash reports, model context or plugin environment variables. Use the narrowest scopes; separate read-only access from write/send/publish scopes. Refresh tokens are rotated/replaced when providers issue new ones; support provider revocation where available. Revoking a connector deletes local tokens, cancels refresh jobs and disables its capabilities. Do not collect account passwords, import browser cookies or use the user's default browser profile as an authentication shortcut.

**Connector model:** Each service adapter declares publisher, official API base URLs, OAuth issuer/client registration method, allowed scopes, data categories, read/write actions, age/audience/region terms, retention and rate limits. Every connector passes D-043 eligibility review and an explicit owner grant before it can be enabled. OAuth consent does not grant Helena permission to perform every action the API supports. Default to read-only; each write capability is separately granted. Sending messages, posting, publishing, contacting people or other consequential external actions require owner confirmation at the point of action. Never autonomously create external accounts or social profiles in Desktop 1.0. Any future Helena-owned identity requires a separate owner-approved design, transparent AI disclosure and provider-specific eligibility review.

**Fallbacks and unsupported providers:** Use official APIs only. Do not scrape websites, automate login forms, collect passwords or bypass platform restrictions. If a provider has no supported OAuth/API path, mark that connector unsupported rather than silently falling back to browser-cookie or password access. Connector installation, OAuth account authorization and capability grants are three separate user actions.

Research references:
- IETF OAuth 2.0 Security BCP (RFC 9700): https://www.rfc-editor.org/rfc/rfc9700.html
- IETF OAuth 2.0 for Native Apps (RFC 8252): https://www.rfc-editor.org/rfc/rfc8252.html
- OpenID Connect Core 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- Rust OAuth2 crate: https://docs.rs/oauth2/latest/oauth2/
- Rust OpenID Connect crate: https://docs.rs/openidconnect/latest/openidconnect/

**Status:** OAuth Authorization Code + PKCE S256 with external browser and loopback callback is selected for native desktop connectors. Use OIDC only when authenticating/verifying account identity. Provider-specific connector allowlist and scopes remain subject to D-043 and owner approval.


## Backup, restore and portability architecture
Use the SQLite `VACUUM INTO` command through the existing SQLx/bundled-SQLite connection as the initial snapshot mechanism, avoiding a second SQLite driver solely for backup. It creates a consistent logical snapshot of a live database and removes deleted-content remnants from the snapshot. The operation must run outside an open transaction, use a unique temporary destination that does not already exist, and be bounded/cancellable. Set the database durability policy deliberately (FULL synchronous for backup-critical writes), wait for completion, verify `PRAGMA integrity_check`, flush the completed file and atomically promote it to the backup staging set. If the operation is interrupted, discard the incomplete temporary file; never expose it as a valid backup. Benchmark against SQLite's Online Backup API if VACUUM INTO is too CPU- or I/O-intensive.

Back up the memory DB, runtime DB, canonical Markdown memory, user-approved attachments and versioned configuration as one manifest-backed snapshot set. Do not back up OS keyring secrets, OAuth tokens, API keys, browser profiles or credentials by default. A restore is staged in a separate directory, integrity-checked and previewed before replacing live state. Keep the previous live state as a rollback point until the restored application passes startup and schema checks.

**Encryption format:** retain the previously selected age-compatible encrypted archive direction (D-026), but do not blindly adopt the Rust `age` crate as a production dependency: its current crate documentation labels pre-1.0 releases beta. Keep encryption behind a narrow `BackupCryptoProvider` interface. The chosen implementation must be audited, pinned, pass independent interoperability tests with the age format and have a documented key-recovery path before 1.0. Never invent a custom encryption format or silently fall back to plaintext.

**Portable data:** export Markdown canonical memory plus versioned JSON metadata/manifests and approved attachments. Imports are previewed, schema-validated, size-limited, path-safe and conflict-aware; preserve stable IDs, provenance and version links. Secrets and credentials are excluded by default. Full backup archives are distinct from portable exports.

Research references:
- SQLite Online Backup API and alternatives: https://www.sqlite.org/backup.html
- SQLite VACUUM INTO semantics and interruption caveats: https://www.sqlite.org/lang_vacuum.html
- Rust age crate and its pre-1.0 beta warning: https://docs.rs/age/latest/age/


## Character, voice and creative-asset provenance
For public/open-source distribution, the ARK Helena reference may inform broad aesthetic direction only. The shipped character must use original or explicitly licensed artwork, 3D models, textures, rigs, animation, written material, logos and sound. Do not extract, trace or bundle game assets, dialogue, music or voice recordings, and do not clone/closely imitate the original voice actor. Use an original synthetic voice profile with the agreed broad delivery qualities; every voice/model/phonemiser/speaker pack requires independent provenance, licence and redistribution review. Keep an asset manifest with creator, source, version/hash, licence, attribution and permitted redistribution. Unknown or incompatible rights block inclusion in Stable releases.


## TypeScript UI plugin runtime — selected direction
Do not compile arbitrary TypeScript directly to a WASM Component Model component. AssemblyScript is a TypeScript-like subset and explicitly does not support all ordinary TypeScript; Javy currently emits a core WASM module, not a Component Model component. For the TypeScript UI extension point, compile TypeScript to JavaScript in the SDK/build pipeline and run it in a separate Node.js 26 LTS worker process under Bubblewrap. Use bounded JSON-RPC 2.0 over stdio, no inbound listener, sanitized environment, read-only plugin package, per-plugin scratch directory, no home/session-bus/display/keyring access and network disabled. Node runtime permission flags are defense in depth only; OS sandboxing and Rust capability brokering remain the security boundary. The worker returns only a validated declarative UI tree and typed action requests; the Qt/QML host renders an allowlisted component vocabulary and Rust re-authorises every action.

Node.js 26 is the current LTS line as of 2026-12-06. Pin a reviewed patch release in the optional plugin runtime package; do not install or start Node when no TypeScript plugin is installed/enabled. Sources: https://nodejs.org/en/about/previous-releases ; https://www.assemblyscript.org/concepts.html ; https://bytecodealliance.github.io/javy/using/exports/


## Weather and world-clock service
World-clock calculations are local using the IANA timezone database; no location or network permission is needed. Weather is a separate optional service adapter. Open-Meteo is the initial non-commercial candidate: its free API is non-commercial only, rate-limited and requires CC BY 4.0 attribution for returned data. The user selects a city manually; never request GPS/precise location. Cache conservatively, show provider and update timestamp, degrade to cached/unavailable state offline, and fail closed if current terms or intended use are incompatible. Do not add Open-Meteo source code to Helena; consume only the documented API. Sources: https://open-meteo.com/en/terms ; https://open-meteo.com/en/license


## Local media controls
Use the standard MPRIS 2.2 D-Bus interface for local player discovery, metadata and playback state. The 1.0 widget exposes only opt-in metadata and basic Play/Pause/Next/Previous/optional seek operations. It does not open arbitrary URIs, quit players, alter playlists or access media files. Each player has a separate capability grant. Keep metadata local; do not send track names or listening history to remote workers by default. Source: https://specifications.freedesktop.org/mpris/latest/

## Windows 11 platform architecture override

PLATFORM_WINDOWS.md is authoritative for all Windows-specific implementation choices. The logical architecture and selected cross-platform stack remain: Rust/Tokio trusted core, Python specialist workers, Qt 6/QML desktop shell, separate Godot renderer, Protobuf/gRPC backend contracts, Rust-owned policy gateway, Markdown/SQLite memory and replaceable AI providers.

The platform adapters change:
- Linux UDS is not the Windows backend transport. Validate named-pipe support across the exact Rust/Python gRPC stack; otherwise use authenticated loopback-only ephemeral TCP with a one-time secret delivered through a private inherited channel.
- Qt local-socket UI transport must use Windows named-pipe semantics and restrictive ACLs.
- Replace XDG portals/AT-SPI with separately permissioned Windows UI Automation and Windows Graphics Capture adapters.
- Replace PipeWire assumptions with CPAL/WASAPI validation.
- Replace MPRIS/D-Bus with Windows media-session APIs.
- Replace Bubblewrap/Landlock/seccomp with Wasmtime plus validated Windows AppContainer/restricted-token/Job Object/ACL isolation profiles.
- Replace Secret Service/KWallet with Windows Credential Manager/DPAPI-backed storage.
- Replace PKGBUILD/systemd packaging and lifecycle with a Windows installer and user-controlled startup integration.

Qt remains selected; do not switch to Tauri. Godot remains a separate renderer candidate and must pass Windows transparent-overlay, click-through, DPI and multi-monitor tests. No platform component is complete until its Windows acceptance evidence is recorded.
