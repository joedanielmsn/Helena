# Helena Testing Strategy

## Goals
Verify functional correctness, security, privacy, reliability, resource use and usability on the supported CachyOS environment. A green unit suite alone is not release readiness.

## Test levels
- Unit: deterministic logic, schemas, policy and state transitions.
- Component: runtime, memory, model, voice, renderer, tools and integrations with controlled fakes.
- Integration: real contracts, IPC, storage, provider adapters and lifecycle.
- End-to-end: owner workflows across UI, conversation, memory, tools and permissions.
- Platform/system: CachyOS, compositor, multi-monitor, tray, startup, installer and hardware.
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
