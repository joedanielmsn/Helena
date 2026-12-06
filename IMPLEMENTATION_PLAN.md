# Helena — Detailed Implementation Plan

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Document type:** Engineering execution plan  
**Status:** Initial implementation roadmap  
**Product:** Helena Desktop, followed by Helena OS  
**Repository:** `joedanielmsn/Helena`  
**Companion documents:** [FEATURE_LIST.md](FEATURE_LIST.md) · [PROJECT_SPECIFICATION.md](PROJECT_SPECIFICATION.md)  
**Planning principle:** Build a dependable desktop companion first. Treat the operating system as a later integration and distribution project.

---

## 0. How to use this plan

This document translates the product direction into an implementation sequence. It is intended to guide the project owner, human contributors, and coding agents from an empty repository to a working product.

It is deliberately more specific about **what must be achieved and how it must be verified** than about exact libraries. The language, desktop framework, renderer, speech engines, model runtime, and packaging technology have not been selected yet. They must be compared against Helena's actual requirements and recorded in Architecture Decision Records (ADRs) before becoming foundational dependencies.

### Execution rules

1. Read this plan, `FEATURE_LIST.md`, and `PROJECT_SPECIFICATION.md` before making architectural changes.
2. Work in small vertical slices that can be run and tested, not large disconnected batches of code.
3. Keep the desktop shell usable when the model, microphone, avatar renderer, or memory backend fails.
4. Do not begin OS customization while the desktop foundation is still unstable.
5. Do not add always-on microphone behaviour until the user can see and control its state.
6. Do not send private content to a remote service without a clear disclosure and explicit authorization.
7. Do not let an agent silently decide unresolved product questions. Research and recommend; ask the owner when the decision materially changes the experience, privacy, cost, or supported platforms.
8. Every milestone ends with evidence: tests, a runnable build, a demonstration, or a documented reason why a capability is not yet testable.
9. Keep secrets, model weights, user data, Obsidian vault contents, recordings, and private logs out of Git.
10. Update this plan when scope or sequencing changes. Record significant technical decisions as ADRs.

### Status vocabulary

Use these labels in project tracking:

- **Planned:** not started.
- **In progress:** actively being implemented.
- **Blocked:** progress depends on a named issue or decision.
- **Implemented:** code exists, but acceptance evidence may be incomplete.
- **Verified:** acceptance checks have passed on a documented environment.
- **Deferred:** intentionally postponed, with a reason.
- **Rejected:** investigated and not selected, with rationale.

Do not mark a feature verified merely because it compiles.

---

## 1. Product outcome and implementation strategy

### 1.1 First product: Helena Desktop

The first complete product is a desktop application that:

- Runs as a normal desktop application and can remain available in the background.
- Has a persistent system-tray presence and clear controls for showing, hiding, pausing, and exiting.
- Presents Helena as a real-time 3D character with idle motion and expressive states.
- Supports text interaction and, as later milestones, voice interaction.
- Supports both a wake key and wake-word activation.
- Uses one primary local model in normal operation, selected with awareness of the machine's capabilities.
- Stores useful long-term memory locally and investigates an Obsidian-backed workflow.
- Can offer help proactively without becoming intrusive.
- Keeps sensitive processing local by default and makes network boundaries visible.
- Remains operable when individual subsystems fail.

### 1.2 Later product: Helena OS

After Helena Desktop is stable and independently useful, investigate a CachyOS-based Helena OS. Reuse CachyOS installation and system infrastructure where it makes engineering sense. Do not rebuild an installer or distribution infrastructure without evidence that reuse is unsuitable.

### 1.3 Recommended development strategy

Use a **vertical-slice approach**:

1. Establish a minimal runnable application.
2. Add lifecycle and tray behaviour.
3. Render the avatar in the actual desktop environment.
4. Connect avatar state to a simple companion state machine.
5. Add text conversation and a local model.
6. Add voice activation and speech.
7. Add durable memory and Obsidian integration.
8. Add conservative proactivity and hardware-aware model management.
9. Stabilize, package, and document.
10. Explore OS integration.

At each step, keep the application runnable. Avoid spending months building infrastructure before there is a visible, testable companion.

---

## 2. Initial repository preparation

### Goal

Turn the documentation-only repository into a safe, understandable software project without prematurely committing to a technology stack.

### Tasks

#### 2.1 Inspect and establish repository conventions

- Read all project documentation.
- Confirm the default branch and current repository contents.
- Establish a clear root-level README that explains the project, current status, prerequisites once known, and how to find the planning documents.
- Add a concise contribution guide describing branches, commits, tests, documentation, and secrets handling.
- Add an issue/decision template only if it helps the actual workflow.
- Add a license only after the project owner chooses one; do not assume a license.
- Add a code of conduct only if the project becomes a collaborative public project and the owner wants one.

#### 2.2 Create a documentation structure

Recommended initial layout:

```text
/
├── README.md
├── FEATURE_LIST.md
├── PROJECT_SPECIFICATION.md
├── IMPLEMENTATION_PLAN.md
├── CONTRIBUTING.md
├── docs/
│   ├── architecture/
│   │   ├── overview.md
│   │   └── decisions/
│   │       └── ADR-0001-template.md
│   ├── development/
│   │   ├── build-and-run.md
│   │   ├── testing.md
│   │   └── release-process.md
│   ├── privacy/
│   │   └── data-flow-inventory.md
│   └── platform/
│       ├── windows.md
│       └── linux.md
├── src/                  # created after stack decision
├── tests/                # created with the application
├── assets/               # only licensed project assets
└── .github/
    ├── ISSUE_TEMPLATE/
    └── workflows/        # CI after the stack is selected
```

This is a proposed structure, not a requirement to create empty directories immediately. Adapt it to the selected framework and avoid duplicating documentation.

#### 2.3 Repository hygiene

- Add an appropriate `.gitignore` before generating builds or downloading models.
- Exclude build output, caches, local configuration, secrets, credentials, audio recordings, user databases, local memory, Obsidian vaults, model weights, and benchmark dumps containing personal information.
- Provide a safe example configuration containing placeholders, never real secrets.
- Decide how dependency versions are pinned and updated.
- Use descriptive commits and keep changes reviewable.
- Never commit generated character assets unless their source and redistribution rights are clear.

### Completion gate

- The repository has a clear entry point and documentation index.
- Contributors can tell which decisions are fixed and which remain open.
- No private data or heavyweight model files are tracked.
- A new contributor can understand the intended development sequence.

---

## 3. Technical research and Architecture Decision Records

### Goal

Select a coherent, maintainable technology stack based on real prototypes and measurable criteria.

### 3.1 Research the desktop framework

Compare a small set of credible candidates. Evaluate:

- Windows support and the intended Linux/CachyOS path.
- Tray icon and background lifecycle support.
- Transparent, borderless, always-on-top window support.
- Multi-monitor and high-DPI behaviour.
- Global hotkey support.
- Input transparency/click-through capabilities.
- Audio-device access and permission handling.
- 3D rendering integration.
- Installer and update ecosystem.
- Accessibility and keyboard support.
- Resource use while idle.
- Debugging, packaging, documentation, and community health.
- Ability to isolate crashes and long-running workloads.

Do not select a framework based only on popularity or personal familiarity.

### 3.2 Research the 3D rendering approach

Evaluate whether the avatar should render inside the main UI framework or in a dedicated transparent window/process. Compare:

- Real-time 3D quality and animation support.
- Character rig and asset format support.
- Facial expression/blend-shape support.
- GPU and CPU overhead.
- Transparent window compatibility.
- Integration complexity with the chosen desktop shell.
- Cross-platform support.
- Tooling and asset pipeline.
- Licensing and redistribution terms.

Prototype a small scene before committing to a large character asset pipeline.

### 3.3 Research AI and audio components

Investigate candidates separately rather than selecting a large all-in-one stack blindly:

- Local inference runtime and supported model formats.
- Speech-to-text engine.
- Wake-word engine.
- Text-to-speech engine.
- Audio capture/playback abstraction.
- Local memory storage and indexing.
- Obsidian integration approach.

For each candidate, record hardware requirements, licensing, offline capability, data flow, platform support, latency, maintenance activity, and failure modes.

### 3.4 ADR process

Create an ADR for each foundational decision. Suggested initial ADRs:

- ADR-0001: Desktop application framework.
- ADR-0002: Application process and module architecture.
- ADR-0003: Avatar rendering engine and window strategy.
- ADR-0004: Supported platforms and development target.
- ADR-0005: Local inference runtime.
- ADR-0006: Audio pipeline and wake-word approach.
- ADR-0007: Memory storage and Obsidian integration.
- ADR-0008: Packaging, updates, and installer strategy.

Each ADR should include:

1. Context and problem.
2. Requirements and constraints.
3. Options investigated.
4. Prototype or evidence.
5. Trade-offs and risks.
6. Recommendation and decision owner.
7. Consequences and migration/rollback considerations.
8. Date and status.

### Completion gate

- A small number of candidates have been compared for each foundational area.
- The selected stack has a documented reason and known limitations.
- A minimal prototype validates the highest-risk integration assumptions.
- The project owner has approved decisions that materially affect the product direction.

---

## 4. Architecture blueprint

### Goal

Keep Helena modular without creating premature microservices or excessive abstraction.

### 4.1 Recommended logical components

| Component | Responsibility | Must not own |
|---|---|---|
| Desktop shell | Main window, tray, startup, settings, notifications, window lifecycle | Model internals or memory policy |
| Companion core | Conversation lifecycle, intent coordination, personality configuration, state transitions | OS-specific window APIs |
| Avatar renderer | 3D scene, animation, expressions, placement, sizing, visual state | Conversation history or model execution |
| Audio service | Microphone, playback, wake mechanisms, speech pipeline, mute state | Unapproved network transmission |
| Model manager | Hardware discovery, model/runtime configuration, loading, inference, benchmarking | UI rendering |
| Memory service | Store, retrieve, update, export, delete, provenance | Directly controlling the avatar |
| Action/permission layer | Permission checks, confirmation gates, approved tool execution | Unrestricted arbitrary system access |
| Platform adapter | Tray, hotkeys, startup, window integration, OS capabilities | Product personality or memory |
| Diagnostics | Health, safe logs, metrics, error reporting controls | Private content collection by default |

These are responsibility boundaries. Initially they may live in one application with a small number of background workers. Split processes only when isolation, platform APIs, or performance justify it.

### 4.2 Dependency direction

- UI calls the companion core through defined interfaces.
- Companion core requests model responses through a model interface.
- Companion core requests memory operations through a memory interface.
- Audio publishes events and accepts commands through an audio interface.
- Companion core publishes semantic avatar states; the renderer maps them to animation.
- Platform-specific code stays behind platform adapters.
- Actions pass through a permission and confirmation boundary before execution.
- Diagnostics receives structured, privacy-filtered events.

Avoid circular imports, hidden global state, and components reaching directly into each other's internal data.

### 4.3 Core application state

Define explicit state machines for at least:

**Application lifecycle**
- Starting
- Initializing
- Ready
- Background
- Shutting down
- Stopped
- Degraded / error

**Listening**
- Disabled
- Muted
- Wake-word standby
- Wake-key ready
- Active capture
- Processing
- Error / unavailable

**Conversation**
- Idle
- Awaiting input
- Interpreting
- Awaiting confirmation
- Generating
- Speaking
- Completed
- Cancelled
- Failed

**Avatar**
- Hidden
- Idle
- Listening
- Thinking
- Speaking
- Acknowledging
- Proactive offer
- Paused
- Loading
- Error

State transitions must be explicit, validated, and testable. A microphone being muted must not be represented merely as a visual icon change; the underlying capture/detection behaviour must actually stop as specified.

### 4.4 Event and interface design

Use typed commands/events or equivalent contracts. Examples:

- `ApplicationReady`
- `ListeningStateChanged`
- `WakeWordDetected`
- `WakeKeyPressed`
- `SpeechRecognized`
- `UserMessageReceived`
- `ModelLoadStarted`
- `ModelReady`
- `ModelUnavailable`
- `AssistantResponseStarted`
- `AssistantResponseCompleted`
- `AvatarStateRequested`
- `ConfirmationRequired`
- `ActionApproved`
- `ActionRejected`
- `MemoryUpdated`

Events should carry only the information required by subscribers. Do not put raw audio, secrets, or full private conversation content into general-purpose diagnostic events.

---

## 5. Milestone 1 — Minimal desktop shell

**Priority:** Highest  
**Goal:** A real application that starts, remains available, and shuts down predictably.

### Implementation tasks

1. Create the application entry point using the selected framework.
2. Implement a basic main/control window.
3. Implement a persistent system-tray icon.
4. Add tray actions to show the window, hide the window, open settings, pause/resume Helena, and quit.
5. Make normal window close hide the main window to the tray.
6. Make explicit quit display a confirmation with clear cancel and exit choices.
7. Add a single application lifecycle coordinator.
8. Add startup configuration, but make automatic startup transparent and user-controllable.
9. Add a basic status model visible to the user.
10. Add structured diagnostic logging with privacy-safe defaults.
11. Handle repeated launch attempts sensibly (for example, focus the existing instance rather than create duplicates).
12. Ensure shutdown releases owned resources and does not leave orphaned background processes.

### UI scope

Do not spend this milestone polishing the final visual design. A simple, usable control surface is enough. Include:

- Helena running/paused status.
- Show/hide control.
- Listening disabled/muted status placeholder.
- Settings placeholder.
- Explicit quit control.

### Tests

- Launch and close repeatedly.
- Close-to-tray behaviour.
- Reopen from tray.
- Explicit quit confirmation and cancellation.
- Explicit quit completion.
- Duplicate launch behaviour.
- Startup setting on/off.
- Shutdown after an initialization failure.
- Tray integration on the target desktop environment.

### Completion gate

A user can launch Helena, hide her to the tray, restore her, and explicitly quit without the app becoming stuck or leaving background processes behind.

---

## 6. Milestone 2 — Avatar proof of concept and desktop integration

**Goal:** Prove that Helena can exist as a real-time 3D desktop character on the target platform.

### 6.1 Build a rendering prototype

- Create a minimal 3D scene.
- Load a legally usable test character or primitive rig.
- Render with visible depth and a transparent/unobtrusive background if supported.
- Implement a subtle idle animation.
- Expose a simple interface for requesting an avatar state.
- Measure idle CPU/GPU/memory use.
- Test behaviour at common display scales and resolutions.

Do not spend time creating the final character model before the renderer, window behaviour, and asset pipeline are validated.

### 6.2 Desktop window behaviour

Prototype and test:

- Borderless transparent window.
- Always-on-top behaviour with a user setting.
- Hide/show independently from the main settings window.
- Move and resize.
- Position persistence across launches.
- Multi-monitor placement.
- Recovery when a monitor is removed or resolution changes.
- Click-through mode and an accessible way to exit that mode.

### 6.3 Click-through investigation

The desired combination—passing clicks to applications underneath while also detecting those same clicks for Helena's expression—may not be supported consistently.

Test platform APIs and document actual behaviour. If the OS cannot deliver both simultaneously, offer an honest alternative such as a toggle between interactive and click-through mode. Never claim a reaction is triggered by a click that the app cannot observe.

### 6.4 Animation state mapping

Connect semantic states to temporary placeholder animations:

- Idle → idle loop.
- Listening → attentive/listening pose.
- Thinking → thinking animation.
- Speaking → speech animation or mouth movement.
- Acknowledging → brief acknowledgement.
- Paused/muted → quiet/paused presentation.
- Error → clear but non-alarming error state.

Keep the mapping data-driven where practical so animations can be replaced without changing conversation logic.

### Tests

- Render at target resolution and display scaling.
- Move and resize.
- Hide and restore.
- Verify state transitions.
- Verify no excessive idle resource use.
- Verify multi-monitor recovery.
- Verify click-through behaviour and documented limitations.
- Verify reduced-motion or pause-animation setting.

### Completion gate

A real-time 3D character runs as a desktop companion window and responds to application state without blocking the desktop shell.

---

## 7. Milestone 3 — Companion core and text interaction

**Goal:** Make Helena useful before introducing always-available audio.

### Tasks

1. Define a conversation/message data model.
2. Implement text input and response display.
3. Define a companion-core interface independent of the chosen model runtime.
4. Add a basic personality/configuration layer without hardcoding unresolved character lore.
5. Add cancellation and error states.
6. Connect conversation states to avatar states.
7. Ensure the UI remains responsive during generation.
8. Provide clear model loading, ready, unavailable, and error status.
9. Keep a local conversation history policy explicit and configurable.
10. Add a basic settings page for model status and conversation controls.

### Model adapter contract

The companion should not depend directly on a particular runtime's internal API. Define a narrow adapter with operations equivalent to:

- Discover runtime availability.
- Read model metadata.
- Load the selected model.
- Unload or stop the model.
- Submit a prompt/context and receive streamed or complete output.
- Cancel generation.
- Report health and resource information where supported.

The adapter must return clear errors for unsupported models, insufficient resources, corrupted files, and runtime crashes.

### Tests

- Text-only conversation works without microphone access.
- Model unavailable state is understandable.
- Generation can be cancelled.
- Model crash does not crash the shell.
- UI remains responsive.
- Avatar reflects listening/thinking/speaking states appropriately.
- Private conversation content is not emitted to normal diagnostic logs.

### Completion gate

A user can have a basic text conversation with one local model while the avatar reflects the conversation lifecycle.

---

## 8. Milestone 4 — Hardware discovery and local model management

**Goal:** Select and run one suitable primary local model without overwhelming the machine.

### 8.1 Hardware inventory

Collect only what is needed to make a model/runtime recommendation:

- CPU architecture and relevant capabilities.
- Total and available system memory.
- GPU model and supported compute backend where detectable.
- VRAM capacity and current availability where exposed.
- Storage space for model files.
- Operating system and driver/runtime compatibility.

Explain what is detected and what could not be detected. Do not collect hardware information for remote analytics by default.

### 8.2 Candidate compatibility

For each candidate, evaluate:

- Supported model format.
- Runtime compatibility.
- Memory and VRAM requirements.
- Quantization options.
- Expected context limits.
- Performance estimate and measured result.
- License and permitted use.
- Source authenticity and integrity.
- Offline operation after download.

### 8.3 Selection and benchmarking

- Start with a small curated candidate set.
- Use bounded benchmarks that do not monopolize the machine.
- Avoid simultaneous loading of multiple large models.
- Preserve the last known working configuration.
- Present a recommendation and explain the trade-offs.
- Keep the user in control of installing or switching models unless a future explicit policy says otherwise.
- Do not download or execute arbitrary model-related scripts.
- Verify checksums/signatures where available and use reputable sources.

### 8.4 Resource-pressure handling

The desired behaviour is to reduce GPU memory use when demanding applications need VRAM. Implement only what the selected runtime actually supports.

Investigate:
- CPU offload or layer placement.
- Runtime unload/reload.
- Reduced GPU allocation.
- Pause/resume behaviour.
- Runtime-specific memory management.

Do not promise transparent VRAM-to-system-RAM migration. If the only reliable option is to unload and reload, explain that clearly.

### Tests

- Hardware inventory on documented machines.
- Candidate rejection for incompatible requirements.
- Bounded benchmark behaviour.
- One-primary-model policy.
- Switch recommendation and rollback.
- Low-memory and GPU-pressure behaviour.
- Model load failure and corrupted model handling.
- Offline inference after model installation.

### Completion gate

Helena can identify a suitable local model/runtime configuration, explain its choice, run it reliably, and recover from failure without losing the desktop experience.

---

## 9. Milestone 5 — Voice, wake key, and wake word

**Goal:** Add reliable voice interaction while keeping microphone behaviour understandable and controllable.

### 9.1 Build the audio foundation first

- Enumerate input/output devices.
- Let the user choose devices.
- Handle devices being disconnected or changed.
- Implement capture and playback with clear lifecycle ownership.
- Add microphone permission/error states.
- Add a persistent mute/pause control.
- Ensure audio resources are released on shutdown.

### 9.2 Wake-key path

Implement the wake key as an independent activation path:

- Configurable shortcut.
- Conflict detection with common OS/application shortcuts.
- Clear enabled/disabled status.
- Keyboard accessibility.
- Behaviour when Helena is paused or hidden.
- A safe fallback if global hotkeys are unavailable.

The wake key must remain useful even if wake-word detection is disabled or unavailable.

### 9.3 Wake-word path

Only after the audio foundation and privacy controls work:

- Select a wake-word engine based on offline capability, platform support, accuracy, resource use, licensing, and maintenance.
- Configure the wake phrase only after a separate product decision.
- Keep detection local where feasible.
- Clearly distinguish wake-word standby from active speech capture.
- Define buffering and retention precisely.
- Do not retain raw microphone audio by default.
- Provide a reliable way to disable detection.

### 9.4 Speech recognition and synthesis

Integrate speech-to-text and text-to-speech behind adapters. Compare offline engines first. Provide graceful text-only operation when speech components are unavailable.

The voice pipeline should support:
1. Activation.
2. Capture.
3. Recognition.
4. User confirmation if recognition/intent is uncertain.
5. Companion response generation.
6. Speech synthesis.
7. Playback and interruption/cancellation.
8. Return to standby or idle.

### 9.5 Privacy UX

Before enabling microphone-based features, explain:

- What listens for the wake phrase.
- Whether processing is local.
- Whether audio is buffered.
- Whether audio or transcripts are stored.
- What happens after activation.
- How to mute, pause, and disable the feature.

Use a clear visual state and a persistent, accessible control. A hidden setting is not sufficient.

### Tests

- Text conversation without microphone.
- Wake-key activation.
- Wake-word activation when enabled.
- Mute and pause truly stop the relevant capture/detection behaviour.
- Device loss and permission denial.
- Speech recognition uncertainty.
- Playback interruption.
- No unintended audio retention.
- No network transfer of audio without explicit approval.

### Completion gate

Both wake mechanisms work independently, voice input/output is usable, and the user can always tell and control whether Helena is listening.

---

## 10. Milestone 6 — Persistent memory and Obsidian integration

**Goal:** Give Helena useful continuity without turning memory into an opaque transcript dump.

### 10.1 Define memory categories

Begin with explicit categories such as:

- User-approved preferences.
- Ongoing projects and their decisions.
- Stable context useful across sessions.
- Task-specific notes.
- Conversation history, if retained, separately from curated memory.

Do not automatically store every statement as a permanent fact. Distinguish user-confirmed facts from inferred or temporary context.

### 10.2 Memory service

Define a backend-neutral interface for:

- Create.
- Read.
- Search.
- Update.
- Delete.
- Export.
- List/inspect.
- Record provenance and timestamps.

The memory service should support local operation and safe recovery after interrupted writes.

### 10.3 Obsidian prototype

Investigate whether Helena should:

- Write directly into a user-selected vault.
- Treat the vault as the canonical source of human-readable memory.
- Maintain a local index alongside Markdown notes.
- Synchronize changes made outside Helena.
- Handle deleted, renamed, or conflicting notes.

Prototype with a test vault before touching a user's real notes. Do not require Obsidian to be running unless the selected integration genuinely needs it.

### 10.4 Retrieval

- Retrieve only context relevant to the current task.
- Preserve source/provenance and last-updated information.
- Handle contradictions and stale notes.
- Keep sensitive information out of retrieval unless needed and permitted.
- Provide a way to inspect why a memory was used.
- Do not silently rewrite established notes based on uncertain inference.

### 10.5 User controls

Provide ways to inspect, correct, export, and delete memory. Explain what is stored and where. Keep memory data out of Git and normal debug logs.

### Tests

- Persistence across restart.
- Search and relevance.
- Provenance.
- User edits outside Helena.
- Conflict handling.
- Export and deletion.
- Missing/unavailable Obsidian vault.
- Offline retrieval.
- Recovery after interrupted writes.

### Completion gate

Helena can store and retrieve useful local memory, the user can inspect and control it, and Obsidian integration does not become a fragile hard dependency.

---

## 11. Milestone 7 — Proactive companion behaviour

**Goal:** Make Helena feel present and helpful without becoming intrusive or violating privacy.

This milestone must follow working lifecycle, conversation, audio, and privacy controls. Proactivity should be introduced conservatively.

### Tasks

1. Define exactly which signals Helena is allowed to use.
2. Separate passive availability from active conversation.
3. Create a policy layer that decides whether an interruption is appropriate.
4. Add quiet/focus/presentation modes.
5. Add a user control to disable proactive behaviour.
6. Add cooldowns and suppression after ignored offers.
7. Prefer a brief offer to help over automatically taking action.
8. Require confirmation for consequential actions.
9. Keep a clear explanation of what caused a proactive offer where feasible.
10. Test false positives and interruption frequency.

Do not assume unrestricted screen, application, or ambient-conversation monitoring. Any new source of context requires a privacy review, a clear permission model, and an explanation of what data is processed.

### Initial safe scope

Start with low-risk opportunities derived from information the user explicitly gives Helena or tasks already active within Helena. Do not begin with broad surveillance of the desktop or other people's conversations.

### Tests

- Proactivity disabled.
- Quiet/focus mode suppresses offers.
- Cooldown prevents repeated prompts.
- Ignored offers do not escalate.
- No consequential action occurs without approval.
- No unauthorized data source is accessed.

### Completion gate

Proactive behaviour is useful in controlled tests, can be disabled, respects quiet modes, and never treats ambient context as authorization.

---

## 12. Milestone 8 — Desktop polish, reliability, installer, and release

**Goal:** Turn the working prototype into an installable and maintainable desktop product.

### 12.1 UX and accessibility

- Refine the visual design after core flows are stable.
- Finalize avatar positioning, sizing, and visibility controls.
- Add reduced-motion support.
- Ensure keyboard access to important controls.
- Add understandable empty, loading, offline, and error states.
- Make privacy and listening status visible.
- Ensure the companion can be hidden without terminating services.

### 12.2 Reliability

Test:
- Startup and shutdown.
- Repeated sleep/resume if supported.
- Device changes.
- Display changes.
- Model crash/reload.
- Audio crash/recovery.
- Memory backend unavailable.
- Low disk space.
- Malformed settings.
- Interrupted update.
- Application restart after unexpected termination.

### 12.3 Installer and updates

For Windows, build the agreed conventional `.exe` installer path after the framework and packaging approach are selected.

Installer requirements:
- Check prerequisites.
- Install required application components.
- Offer clear startup options.
- Create/remove shortcuts cleanly.
- Preserve user data on upgrade.
- Provide a clean uninstall path and explain data retention.
- Handle failed installation and rollback.
- Verify signed/reputable update sources where applicable.

For Linux/CachyOS, choose a native packaging approach after the Linux target and application framework are proven. Do not force Windows installer assumptions onto Linux.

### 12.4 Release documentation

Prepare:
- Installation guide.
- First-run/privacy guide.
- Hardware/model setup guide.
- Audio and wake-word guide.
- Memory/Obsidian guide.
- Troubleshooting guide.
- Known limitations.
- Upgrade/uninstall guide.
- Supported platform and hardware matrix.

### Completion gate

A new user can install, launch, configure, use, update, and uninstall Helena without manual developer intervention, and the release has passed the documented test suite.

---

## 13. Deferred milestone — future Helena OS exploration

**Prerequisite:** Helena Desktop is independently useful, stable, and has a documented release/build process.

### 13.1 Research before changing the base system

- Do not begin OS or distribution research during Desktop 1.0 implementation. If the owner later approves a separate OS project, create a fresh platform evaluation covering candidate foundations, installer, update, security and recovery.
- No CachyOS-specific changes or base-distribution assumptions are part of the Windows Desktop 1.0 deliverable.
- Determine which components are essential, optional, or replaceable.
- Understand dependencies before removing packages or services.
- Prefer configuration and reproducible package sets over maintaining a large private fork.

### 13.2 Prototype safely

- Use a virtual machine first.
- Keep a known-good baseline image.
- Record every package/service change.
- Test boot, networking, graphics, audio, updates, and recovery after each change.
- Keep a documented rollback path.
- Do not test destructive system changes on the only working machine.

### 13.3 Integration design

Keep Helena Desktop as a distinct application/service with explicit permissions and lifecycle. The OS should enhance:

- Startup and session integration.
- Companion permissions and status.
- Desktop/3D character integration.
- Audio and hotkey integration.
- Installer and first-run experience.
- Updates and recovery.

A Helena crash must not make the OS unusable. Users must retain ordinary desktop controls and a way to disable or remove the companion.

### 13.4 OS release gates

Do not call the OS ready until:
- Installation and recovery are repeatable.
- Updates work safely.
- Essential hardware support is tested.
- Helena Desktop integrates cleanly.
- Core desktop functionality remains usable without Helena.
- System changes are documented and reproducible.

---

## 14. Cross-cutting engineering requirements

These apply to every milestone.

### 14.1 Privacy and data handling

Maintain a data-flow inventory for each subsystem. For every data type, record:

- What is collected or generated.
- Where it is processed.
- Where it is stored.
- How long it is retained.
- Whether it can leave the machine.
- Which user permission is required.
- How the user can inspect or delete it.

Default to local processing and storage. Remote access must be explicit, scoped, and visible. Do not silently fall back to cloud inference.

### 14.2 Security

- Use least privilege.
- Validate inputs at process and service boundaries.
- Protect credentials with platform secure storage.
- Verify downloads where possible.
- Do not run arbitrary downloaded scripts.
- Gate destructive or externally visible actions.
- Keep audit events minimal and privacy-aware.
- Avoid exposing local services on the network unless required and secured.

### 14.3 Performance

Measure rather than guess:
- Startup time.
- Idle CPU and memory.
- Avatar rendering overhead.
- Audio pipeline overhead.
- Model load time and inference latency.
- GPU/VRAM use.
- Memory retrieval latency.
- Behaviour under resource pressure.

Establish baseline measurements on the actual target hardware before setting hard budgets.

### 14.4 Resilience

Use timeouts, cancellation, bounded retries, and explicit error states. Avoid infinite restart loops. One subsystem failing should not destroy the shell or user data.

### 14.5 Testing strategy

Use multiple levels:

- **Unit tests:** state machines, policies, configuration, data transformations.
- **Integration tests:** model adapter, audio adapter, memory adapter, platform adapter.
- **UI tests:** lifecycle, settings, confirmation, visible status.
- **Platform tests:** tray, hotkey, transparency, multi-monitor, installer.
- **Manual acceptance tests:** microphone privacy, avatar feel, proactivity quality, recovery.
- **Performance tests:** idle overhead, inference, GPU pressure, startup.

Keep test fixtures synthetic. Never use real private conversations or a personal Obsidian vault in automated tests.

### 14.6 Observability

Provide a diagnostic view that reports subsystem health without exposing private content. Logs should prefer event names, timestamps, error codes, and non-sensitive metadata. Make verbose diagnostic collection an explicit user action and explain what it includes.

---

## 15. Suggested project tracking and issue breakdown

Create issues only when the repository workflow is ready. Use milestone labels and small, verifiable tasks.

### Suggested milestones

1. **M0 — Foundation and decisions**
2. **M1 — Desktop shell**
3. **M2 — 3D avatar proof of concept**
4. **M3 — Text conversation and companion core**
5. **M4 — Local model and hardware management**
6. **M5 — Voice and activation**
7. **M6 — Memory and Obsidian**
8. **M7 — Proactive behaviour**
9. **M8 — Desktop release**
10. **M9 — Helena OS research and prototype**

### Suggested issue labels

- `area:desktop`
- `area:avatar`
- `area:audio`
- `area:model-runtime`
- `area:memory`
- `area:privacy-security`
- `area:platform`
- `area:installer`
- `area:helena-os`
- `type:research`
- `type:implementation`
- `type:testing`
- `type:documentation`
- `priority:critical`
- `priority:high`
- `priority:normal`

### Definition of done for an issue

An implementation issue is done only when:
- Acceptance criteria are met.
- Relevant tests pass.
- Errors and unsupported conditions are handled.
- Privacy and security implications are considered.
- Documentation/configuration examples are updated.
- No secrets or user data are committed.
- The change is runnable and reviewable.
- Known limitations are recorded.

---

## 16. First practical work session: exact starting sequence

The first coding agent session should not attempt to implement the entire product. It should complete a bounded foundation phase.

1. Read the three core documents in full.
2. Inspect the repository and report its actual state.
3. Identify unresolved technical decisions and rank them by implementation risk.
4. Research desktop framework candidates against tray, lifecycle, transparent-window, global-hotkey, audio, 3D, Windows, and Linux requirements.
5. Build or propose a tiny proof of concept for the highest-risk framework features.
6. Recommend a desktop framework and explain trade-offs.
7. Draft ADR-0001 and wait for owner approval if the choice materially affects platform direction.
8. Add repository hygiene, contribution guidance, and documentation structure.
9. Implement only the minimal desktop shell once the framework decision is approved.
10. Demonstrate launch, tray, hide/show, quit confirmation, and clean shutdown.
11. Report tests run, platform details, limitations, and next recommended milestone.

The first session should **not**:
- Build Helena OS.
- Download a large model.
- Implement always-on microphone capture.
- Create the final 3D character before rendering feasibility is proven.
- Add cloud services as a shortcut.
- Make irreversible architectural choices without an ADR.

---

## 17. Risks and mitigation plan

| Risk | Why it matters | Mitigation |
|---|---|---|
| Desktop framework cannot support the intended transparent/avatar window | Core visual experience may be compromised | Prototype window behaviour before full implementation |
| Cross-platform differences | Windows and Linux may expose different capabilities | Choose an initial target, isolate platform APIs, test each platform |
| Avatar consumes too many resources | Companion should not interfere with normal work | Profile early; provide reduced-motion/hidden modes |
| Wake-word false activations or privacy confusion | Undermines trust | Local processing, clear states, mute/pause, conservative tuning |
| Model exceeds available memory | Poor performance or system instability | Hardware checks, bounded benchmarks, curated candidates, fallback |
| VRAM cannot migrate seamlessly to RAM | User expectation may exceed runtime capability | Verify runtime behaviour; describe unload/offload honestly |
| Obsidian integration conflicts with external edits | Memory could be lost or corrupted | Test vault, provenance, conflict handling, backups |
| Proactivity becomes intrusive | Companion experience becomes frustrating | Quiet modes, cooldowns, disable control, conservative scope |
| OS customization breaks hardware or recovery | System may become unusable | VM prototypes, dependency inventory, rollback and recovery tests |
| Scope grows too quickly | Project never reaches a usable release | Vertical slices, milestone gates, defer nonessential features |

---

## 18. Decisions that still require research or owner input

Do not treat these as already decided:

- Desktop language and framework.
- Initial supported operating system and release order.
- 3D engine, renderer/window architecture, character asset format, and final avatar.
- Final personality, voice, and visual design.
- Local model and inference runtime.
- Hardware thresholds and benchmark policy.
- Speech-to-text, text-to-speech, and wake-word engines.
- Wake phrase.
- Memory schema, indexing, and whether Obsidian is canonical storage or a view.
- Exact scope of proactive context sources.
- Click-through implementation and platform limitations.
- Windows installer and Linux packaging technology.
- Any future OS foundation decisions, if separately approved.

For technical choices, the agent should research and recommend. Ask the project owner when the choice changes the intended user experience, privacy, cost, platform support, or irreversible project direction.

---

## 19. Definition of project success

### Desktop success

Helena Desktop is successful when a user can install and launch it, keep it available in the background, interact with an expressive real-time 3D companion, use text and voice with both wake-key and wake-word activation, run an appropriately selected local model, maintain useful inspectable local memory, and receive proactive assistance that respects privacy and attention.

The application must remain responsive and recoverable when individual subsystems fail. Listening, network use, memory, and consequential actions must be understandable and controllable.

### OS success

Helena OS is successful when it provides a coherent Helena-oriented experience on a carefully customized CachyOS foundation, reuses reliable upstream infrastructure where practical, installs and updates reproducibly, supports recovery, and remains a usable operating system even if Helena is disabled or unavailable.

### Final engineering principle

**Build the smallest real version of Helena, prove it works, and then expand it.** Do not confuse a large codebase with progress. Every milestone should make the product more usable, more reliable, or better understood.

## Windows-first platform migration

Windows 11 x64 is the first deployment and development target. PLATFORM_WINDOWS.md supersedes the former Linux/CachyOS-specific build, desktop integration, sandbox, IPC, packaging and service assumptions. Retain the existing feature and milestone scope, but execute platform tasks with Windows-native APIs and validation. Linux support and any future Helena OS are deferred until separately planned and approved.
