# Helena Technical Architecture

**Status:** Provisional architecture framework. Technology choices require evidence and ADR approval.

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
