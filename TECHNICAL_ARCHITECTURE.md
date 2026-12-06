# Helena Technical Architecture

**Status:** Provisional architecture framework. Qt 6 with Qt Quick/QML is the owner-approved leading desktop-shell candidate; final lock-in remains subject to the CachyOS prototype and licence audit.

## Principles
Modular, replaceable components; explicit versioned contracts; one local central coordinator; online models/agents as untrusted specialists; independent permission enforcement; local-first privacy; fault isolation without premature microservices; resource-aware operation on the reported 16 GB RAM / 4 GB VRAM laptop; CachyOS first; open-source and licence compliance.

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
- **Memory:** canonical records, classification, retention, consolidation, retrieval, supersession, review, export/delete. Markdown + SQLite indexes and Obsidian integration are candidates pending conflict/backup tests.
- **Agent:** task graph, worker selection, concurrency, cancellation, retries, evidence and synthesis.
- **Tools/extensions:** manifests, scopes, execution, sandbox, timeouts, audit and validation. Installing is not blanket activation/permission.
- **Desktop shell:** navigation, panels, settings, notifications and OS integration.
- **Holographic renderer:** separate replaceable component for astral character, rig, face, gaze, gestures, lip sync and effects; renderer failure must not crash conversation.
- **Voice:** replaceable STT/TTS/VAD/turn-taking/wake interfaces; microphone permission and visible state are independent.
- **Integrations:** explicit scopes, credential handling, data-flow declarations, rate limits and revocation.
- **Security/privacy:** trusted policy decision/enforcement, credential vault, privacy filtering, audit and emergency pause.
- **Resource manager:** measured hardware limits; owner work takes priority; avoid unbounded model/agent concurrency.

## Communication
Start with typed in-process interfaces. Add local IPC (e.g. Unix sockets behind an abstraction) only when process/language isolation justifies it. HTTP/WebSocket for external APIs/streaming. Durable queues only for work that must survive restarts. Protocol Buffers, gRPC and MCP are candidates, not requirements. MCP must not replace Helena's permission engine. Define timeouts, cancellation, idempotency, backpressure and error semantics.

## Data boundaries
Keep separate: public source/docs; app config; private memories/conversation records; credentials/keys; user files/account data; model weights/datasets/voices/assets; logs/diagnostics; Helena-owned workspace. Never commit secrets or private categories. Define data directories, retention, encryption, backups and migrations.

## Technology candidates (not decisions)
Prior research candidates: Rust core; Python AI/provider adapters and skills; TypeScript if web UI; Qt/QML, Tauri, GTK or Slint desktop shell; Godot renderer; llama.cpp local inference with vLLM/ONNX as optional backends; Markdown/SQLite memory; native CachyOS/Arch-compatible packaging. Compare official docs, licence, maintenance, security, accessibility, performance, hardware fit and contributor experience. Do not treat this list as an approved stack.

## Required artefacts before lock-in
System/component diagrams; trust/data-flow diagrams; threat model; interface contracts; permission taxonomy; retention map; resource benchmarks; SBOM/licence inventory; ADRs; failure/recovery design.

## Acceptance
Every 1.0 requirement maps to a component/contract; trust boundaries and permissions are explicit; critical prototypes pass on CachyOS; resource feasibility and licence compatibility are evidenced; material ADRs have owner approval.


## Language strategy — owner-approved direction
A multi-language implementation is acceptable. The fact that AI coding agents will perform much of the implementation means we need not force a single language solely to simplify human coding, but language count must still be justified by clear component responsibilities. Each language boundary must have documented interfaces, schemas, build/test ownership and error semantics. Avoid gratuitous language proliferation and cross-language calls on hot paths. Rust, Python and TypeScript remain candidates for evaluation, not final selections; C/C++ should be limited to justified native/library/performance needs. Final stack requires research, prototypes and owner-approved ADRs.


## Desktop framework research — 2026-12-06 (recommendation, not final decision)
### Current recommendation
Qt 6 with Qt Quick/QML is the leading candidate for the primary desktop shell. Keep the holographic renderer as a separate replaceable component (Godot remains a candidate). Do not lock the framework until a small CachyOS prototype passes the acceptance tests below.

### Comparison
- **Qt 6 / Qt Quick / QML:** Strong fit for custom, animated desktop interfaces; QML and C++ integration are first-class. Qt Quick provides visual components, animation, input, models/views and delayed instantiation. Licensing is module-specific: Qt Quick is available under LGPLv3 or GPLv2 terms, while modules including Qt Quick 3D, Qt Quick 3D Physics and Qt Quick Timeline are GPLv3-only in the current licensing documentation. Helena's intended copyleft licensing may be compatible, but the exact selected module/dependency inventory must be audited.
- **Tauri 2:** Attractive Rust + web UI architecture and exposes transparent-window and always-on-top APIs. On Linux it uses WebKitGTK; Tauri documents NVIDIA/WebKitGTK graphics issues including blank windows, flicker and resize crashes on some configurations. Window effects such as blur are documented as unsupported on Linux. This is a material risk for the reported NVIDIA laptop and persistent hologram use; it is not proof Tauri cannot work.
- **GTK 4:** Native Linux toolkit with Wayland backend support. GTK documents widget opacity and notes toplevel transparency depends on window-system capabilities; opacity is documented to work on Wayland. Strong Linux integration, but custom high-motion UI polish may require more bespoke work.
- **Slint:** Declarative UI with Rust/C++/JavaScript/Python integration. GPLv3 and royalty-free desktop/mobile/web licensing options exist, with attribution requirements for the royalty-free option. Its documented window API includes always-on-top, but available evidence is insufficient to assume it meets Helena's complete transparent-window, input, multi-monitor and compositor requirements. Prototype before considering selection.

### Why Qt currently leads
Helena's main shell is a highly custom, animated, multi-section desktop application. Qt Quick/QML is a mature fit for that workload and avoids making the primary UI dependent on a browser engine. A Rust core can remain a separate authority and communicate through a documented local interface. This adds a language boundary, so the IPC/in-process design must be deliberately chosen and tested.

### Required CachyOS prototype before ADR acceptance
Build minimal equivalent prototypes for Qt Quick/QML and at least one alternative (Tauri or GTK; Slint can be a lightweight challenger). Test on the actual target desktop session/compositor and NVIDIA driver:
1. Transparent floating window with correct alpha compositing and no opaque/white flash.
2. Always-on-top and normal-window modes; focus, taskbar and workspace behaviour.
3. Click-through/interactive-region switching, dragging and resizing.
4. Multi-monitor placement, scaling/DPI, hot-plug and display changes.
5. Smooth animation and GPU usage at idle and during activity.
6. Keyboard navigation, screen-reader semantics and reduced-motion support.
7. Startup, shutdown, crash recovery and memory footprint.
8. Packaging and runtime dependencies on CachyOS.
9. Licence/SBOM audit of exact modules and bundled assets.

Record measured results, exact OS/desktop/compositor/driver versions, test code and screenshots/logs. Do not infer success from documentation alone.

### Research sources
- Qt Quick and QML: https://doc.qt.io/qt-6/qtquick-index.html and https://doc.qt.io/qt-6/qtqml-index.html
- Qt licensing and third-party inventory: https://doc.qt.io/qt-6/licensing.html and https://doc.qt.io/qt-6/licenses-used-in-qt.html
- Tauri Linux runtime and graphics issues: https://v3.tauri.app/develop/webview-runtime/ and https://tauri.app/develop/debug/linux-graphics/
- Tauri window API: https://v2.tauri.app/reference/javascript/api/namespacewindow/
- GTK Wayland and opacity: https://docs.gtk.org/gtk4/wayland.html and https://docs.gtk.org/gtk4/method.Widget.set_opacity.html
- Slint window API and licensing: https://docs.slint.dev/latest/docs/slint/reference/window/window/ and https://github.com/slint-ui/slint/blob/master/LICENSE.md

**Status:** Qt 6/QML approved as the leading implementation candidate, subject to prototype acceptance tests and exact-module licence audit. Alternative comparison remains required before final lock-in.


## Core runtime language — owner-approved
**Rust is selected for Helena's core runtime.** Responsibilities include application lifecycle, central orchestration authority, permission/policy enforcement, resource management, trusted tool execution boundaries, typed contracts and platform integration. Rust is not a requirement to rewrite every subsystem in Rust: Python remains the candidate for AI/model adapters and intelligence workflows; Qt/QML remains the desktop UI; the holographic renderer remains independently replaceable. Choose async runtime, IPC, bindings and crate ecosystem in separate evidence-backed decisions. Avoid unsafe Rust except where strictly necessary, isolated, documented and reviewed. Enforce formatting, linting, dependency audits and tests in CI.


## Rust asynchronous runtime — owner-approved direction
**Tokio is selected as the asynchronous runtime for the Rust core.** Use it for asynchronous task scheduling, timers, I/O and network services where async execution is appropriate. Keep CPU-heavy work off Tokio's async worker threads using bounded blocking pools or dedicated worker processes. Apply explicit concurrency limits, cancellation, deadlines, backpressure and graceful shutdown. Do not make every operation asynchronous by default; use straightforward synchronous code for simple bounded work.
