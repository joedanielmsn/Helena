# Helena Implementation Checklist

**Initial state:** All implementation tasks Not Started. First authorised batch is discovery/audit only.

## Status definitions
- Not Started — no work/evidence.
- In Progress — work started; criteria unmet.
- Blocked — dependency, decision, permission or failure prevents progress.
- In Review — submitted with evidence.
- Verified — acceptance criteria and evidence checked. A commit or agent assertion alone is not verification.

## Phase 0 — Audit
- [ ] P0-01 Inventory repository, branches, commits, source, docs and working-tree changes.
- [ ] P0-02 Verify Hermes capabilities, permissions and limits.
- [ ] P0-03 Capture CachyOS, kernel, desktop environment and compositor.
- [ ] P0-04 Capture exact CPU/GPU, drivers, CUDA/Vulkan, RAM and VRAM.
- [ ] P0-05 Capture storage devices, filesystem, free space and backup capacity.
- [ ] P0-06 Measure baseline resource use, power and thermal constraints.
- [ ] P0-07 Identify existing code to preserve and propose build/refactor approach.
- [ ] P0-08 Produce audit reports, risk register and open-decision list.

## Phase 1 — Requirements/architecture
- [ ] P1-01 Trace all requirements in PROJECT_SPECIFICATION.md, FEATURE_LIST.md and CHARACTER_BIBLE.md.
- [ ] P1-02 Map 1.0/later/unresolved status; no unilateral scope cuts.
- [ ] P1-03 Define components, interfaces, trust boundaries and data flows.
- [ ] P1-04 Define permissions, approvals and threat model.
- [ ] P1-05 Research technology options and licences.
- [ ] P1-06 Prototype shell/transparency/multi-monitor/accessibility.
- [ ] P1-07 Prototype renderer on CachyOS.
- [ ] P1-08 Benchmark local inference on target hardware.
- [ ] P1-09 Prototype voice, memory retrieval and IPC risks.
- [ ] P1-10 Record ADRs and obtain owner approval.

## Phase 2 — Foundation
- [ ] P2-01 Repository structure, contribution and branch conventions.
- [ ] P2-02 Reproducible developer setup and pinned dependencies.
- [ ] P2-03 Build/format/lint/static-analysis pipeline.
- [ ] P2-04 Runtime lifecycle and configuration.
- [ ] P2-05 Logs, diagnostics and health.
- [ ] P2-06 Versioned interfaces and communication bus.
- [ ] P2-07 Permission engine and audit events.
- [ ] P2-08 Resource-aware task scheduler.
- [ ] P2-09 CI unit/integration/security/licence checks.
- [ ] P2-10 Isolated test environment and recovery procedure.

## Phase 3 — First companion
- [ ] P3-01 Launch, tray, presence controls and shutdown.
- [ ] P3-02 Renderer interface and identity integration.
- [ ] P3-03 Local coordinator and local conversation.
- [ ] P3-04 Replaceable inference/provider interface.
- [ ] P3-05 Offline/degraded mode and error states.
- [ ] P3-06 Initial permission/activity surfaces.
- [ ] P3-07 End-to-end launch/chat/restart tests.

## Phase 4 — Intelligence/memory/voice
- [ ] P4-01 Model registry, metadata and task routing.
- [ ] P4-02 Context limits, fallback and zero-spend enforcement.
- [ ] P4-03 Agent delegation contract and privacy filtering.
- [ ] P4-04 Memory schemas, retention and consolidation.
- [ ] P4-05 Retrieval, provenance and confidence.
- [ ] P4-06 Supersession/version links and review inbox.
- [ ] P4-07 Obsidian integration and file-conflict tests.
- [ ] P4-08 STT/TTS adapters.
- [ ] P4-09 Turn-taking, interruption and wake controls.
- [ ] P4-10 Model/memory/voice evaluations.

## Phase 5 — Desktop
- [ ] P5-01 Navigation, home, conversation and layouts.
- [ ] P5-02 Character rig, face, gaze, gestures and states.
- [ ] P5-03 Lip sync, idle animation and reduced motion.
- [ ] P5-04 Notifications, reminders and DND.
- [ ] P5-05 Browser with scoped sessions.
- [ ] P5-06 Controlled terminal execution.
- [ ] P5-07 File operations with granular permissions.
- [ ] P5-08 Projects Dashboard and independent workspace.
- [ ] P5-09 Astral Studio and creative versioning.
- [ ] P5-10 Settings, accessibility and customisation.
- [ ] P5-11 Resource/storage views.
- [ ] P5-12 Backup, restore, updates and rollback.
- [ ] P5-13 Import/export and documentation.

## Phase 6 — Awareness/autonomy/extensions
- [ ] P6-01 Desktop/screen context permissions.
- [ ] P6-02 Separately permissioned camera/microphone.
- [ ] P6-03 Sensor indicators, pause/revoke and retention.
- [ ] P6-04 Agent collaboration/task graph/evidence.
- [ ] P6-05 Proactive scheduling and notification priority.
- [ ] P6-06 Independent learning/projects within limits.
- [ ] P6-07 Plugin manifests, scopes and compatibility.
- [ ] P6-08 Extension isolation, integrity and lifecycle.
- [ ] P6-09 SDK, templates and developer docs.
- [ ] P6-10 Adversarial permission/sensor/agent/plugin tests.

## Phase 7 — Release
- [ ] P7-01 Full regression and end-to-end suite.
- [ ] P7-02 Long-run, crash and recovery tests.
- [ ] P7-03 Hardware performance/thermal validation.
- [ ] P7-04 Clean install/uninstall and update/rollback.
- [ ] P7-05 Security review and threat-model closure.
- [ ] P7-06 SBOM, licence and asset/model/voice audit.
- [ ] P7-07 Offline/degraded-mode verification.
- [ ] P7-08 User/developer docs and release notes.
- [ ] P7-09 1.0 acceptance matrix and owner sign-off.

## Per-task evidence
- [ ] Task and requirement IDs; dependencies and allowed files.
- [ ] Reviewable change and commit/PR reference.
- [ ] Build/lint/type/static checks and exact test results.
- [ ] Acceptance evidence per criterion.
- [ ] Security/privacy/permission and resource impact reviewed.
- [ ] Docs updated; rollback point recorded.
- [ ] Deviations, risks and blockers reported.
