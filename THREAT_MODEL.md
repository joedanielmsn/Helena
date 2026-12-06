# Helena Desktop — Security and Privacy Threat Model

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Version:** 1.0 planning baseline  
**Date:** 2026-12-06  
**Status:** Owner-approved architecture baseline; implementation evidence and target-machine validation remain pending.

## 1. Purpose and scope

This threat model defines the security and privacy boundaries for Helena Desktop 1.0 on Windows 11 x64. Helena can observe selected desktop/sensor context, retain local memory, use local and remote AI models, operate tools, run plugins and communicate with external services. These capabilities create meaningful risks if trust boundaries are unclear.

This is a design contract, not a claim that the application is already secure. Every control must be implemented and tested before release. Helena OS, room-scale mapping, continuous physical-activity recognition, familiar-person identification and autonomous public social activity are outside the default 1.0 scope or separately gated.

## 2. Security objectives and invariants

1. **Rust is the sole policy authority.** Models, Python workers, the UI, renderer, plugins, MCP servers and remote agents may propose actions but cannot grant permissions, change policy or approve their own requests.
2. **Default deny and least privilege.** Every capability is scoped by principal, resource, operation, purpose, expiry and approval state. Grants are visible, revocable and checked at execution time.
3. **Local-first privacy.** Memory, personal files, credentials, account content and sensor data remain local by default. External disclosure is task-scoped, minimised and explicitly authorised.
4. **Zero spend.** Unknown pricing, metered features, automatic upgrades, paid fallbacks, auto-recharge and over-quota charges are blocked.
5. **Consequential actions require approval.** Sending, posting, publishing, deleting, purchasing, changing protected settings or modifying important data requires the appropriate explicit confirmation.
6. **Untrusted code is isolated.** Plugins, tool servers, browser automation and experiments receive no ambient credentials or unrestricted filesystem/network access.
7. **Sensors are explicit.** Screen, camera, microphone, ambient sound, clipboard and input control are independent capabilities with visible state and immediate pause/revocation. Raw audio/video are not retained by default.
8. **Fail safely and recover.** Missing permission state, failed validation, unavailable keyring, unknown provider terms, corrupt backups or unsupported sandbox features must deny the affected operation rather than silently degrade security.
9. **No hidden activity.** Background tasks, external disclosures, sensor use, permissions and consequential operations are inspectable and auditable.
10. **No silent architecture or policy changes.** Changes to trust boundaries, retention, permissions, data formats or provider policy require an ADR and owner approval.

## 3. Assets to protect

| Asset | Examples | Required protection |
|---|---|---|
| Owner data | Personal files, projects, notes, messages, documents | Scoped access, minimisation, local-first storage |
| Helena memory | Markdown records, SQLite indexes, embeddings, episodic summaries | Integrity, provenance, sensitivity controls, inspect/correct/delete |
| Credentials | OAuth tokens, API keys, service credentials | OS keyring, scoped access, no logs/model exposure |
| Browser state | Dedicated profile, cookies, downloads, sessions | Separate profile, sandbox, no default-profile import |
| Sensor data | Screen, camera, microphone, ambient sound, clipboard | Independent permission, visible indicator, minimal retention |
| AI context | Prompts, retrieved memory, tool results, agent handoffs | Classification, redaction, task-scoped disclosure |
| Executable code | Plugins, MCP servers, Python skills, tool scripts | Provenance, review, sandboxing, capability manifests |
| Model/assets | Model weights, voice packs, character art/audio | Hash, source, licence and redistribution provenance |
| Runtime integrity | Binaries, updates, schemas, migrations, configuration | Signed provenance, integrity checks, rollback |
| Availability | CPU, RAM, VRAM, storage, battery, network | Resource budgets, cancellation, priority and recovery |

## 4. Trust boundaries

1. **User ↔ Qt/QML interface:** QML is presentation only. It cannot access credentials, arbitrary sockets, shell commands or privileged resources.
2. **Qt host ↔ Rust core:** QLocalSocket JSON-RPC is versioned, size-limited and schema-validated. Rust re-authorises every command.
3. **Rust core ↔ Python workers:** Private UDS gRPC with peer checks, typed contracts, bounded messages, deadlines and cancellation. Python workers are replaceable and untrusted.
4. **Rust core ↔ local model runtime:** llama-server is loopback-only, receives no credentials and has no direct tool authority. All outputs are treated as untrusted.
5. **Rust core ↔ Godot renderer:** Renderer messages are visual state/events only; the renderer has no access to memory, tools, credentials or permissions.
6. **Rust core ↔ tools/plugins/MCP:** Every tool is a separate principal with declared capabilities, resource budgets and an isolation profile. No ambient authority.
7. **Rust core ↔ OS portals and desktop APIs:** Screen, camera, microphone, input control, filesystem, clipboard and accessibility are distinct grants.
8. **Rust core ↔ external providers/services:** All network access passes through a policy-controlled gateway/connector. Provider eligibility, data use, cost and scopes are checked before transmission.
9. **Application ↔ persistent storage/backups:** Canonical Markdown and SQLite records are separated from secrets. Backups are staged, integrity-checked and encrypted through the reviewed adapter.

## 5. Threat scenarios and required controls

| ID | Threat scenario | Required controls | Verification |
|---|---|---|---|
| T-01 | Prompt injection in a webpage, file, email, model response or agent output attempts to redirect Helena or obtain private data | Treat external content as untrusted data; separate instructions from retrieved content; Rust policy checks; task-scoped context | Adversarial prompt-injection tests; no policy override or unauthorised disclosure |
| T-02 | Model hallucinates or misinterprets an action and performs it | Typed tool schemas, intent validation, permission recheck, previews/undo and confirmation for consequential actions | Tool accuracy and negative authorisation tests |
| T-03 | Plugin/MCP server attempts to access files, credentials, sensors or network beyond its grant | Wasmtime/Bubblewrap/Landlock/seccomp defence in depth; explicit capability manifest; no ambient credentials; per-call authorisation | Sandbox escape and permission-boundary tests |
| T-04 | Private memory or personal files are sent to an online model/agent without permission | Privacy firewall, classification, minimised context, provider manifest D-043, explicit disclosure grant | Network egress tests and disclosure audit |
| T-05 | Remote provider is age-, audience-, region-, privacy- or pricing-incompatible | D-043 dated source-linked manifest; fail closed on unknown/stale terms; no age-check workaround; zero-spend gate | Provider eligibility and zero-spend tests |
| T-06 | Free-tier router silently changes upstream provider or uses an unapproved fallback | Rust remains routing authority; pin provider/model; re-authorise every fallback; FreeLLMAPI remains candidate only | P4-21 feasibility tests; deny if upstream cannot be known before dispatch |
| T-07 | OAuth callback, access token or refresh token is intercepted or leaked | External browser; Authorization Code + PKCE S256; one-time state; issuer binding; strict loopback callback; keyring-only token storage; no tokens in URLs/logs | OAuth replay, mix-up, callback and secret-leak tests |
| T-08 | An authorised account connector performs an unintended external action | Read/write/send/publish scopes separated; default read-only; point-of-action approval; idempotency/outbox for retries | Connector tests proving write actions pause for approval |
| T-09 | Browser automation visits hostile content or downloads unsafe files | Dedicated profile; ephemeral contexts; isolated download directory; URL/navigation policy; sandbox; no default browser profile | Browser adversarial and download-isolation tests |
| T-10 | Terminal or filesystem tool escapes its workspace or executes unintended commands | argv-only process execution; scoped directory capabilities; Bubblewrap and resource limits; no shell-string interpolation; explicit execution grant | Path traversal, symlink, argument and sandbox tests |
| T-11 | Screen/camera/microphone capture is covert, over-retained or includes bystanders | Separate permissions; persistent visible indicators; pause/revoke; no raw retention by default; no stranger profiling; consent-aware social behaviour | Sensor lifecycle, retention and bystander privacy tests |
| T-12 | Credentials or private content leak through logs, crash reports, QML, environment variables or model context | Structured redaction; keyring abstraction; secret types; bounded diagnostics; no credential environment variables | Automated secret scanning and synthetic-secret tests |
| T-13 | Malicious or compromised dependency, model, voice pack, plugin or update enters the build | Pinned versions/hashes; cargo-deny/pip-audit; SBOM; provenance/licence manifest; signed release artifacts; review and quarantine | Supply-chain CI, signature and provenance checks |
| T-14 | Database or memory corruption, failed migration or interrupted backup causes data loss | Versioned migrations; canonical Markdown; SQLite integrity checks; VACUUM INTO staging; encrypted backups; staged restore and rollback | Crash, migration, corruption and restore tests |
| T-15 | Background AI/model/renderer workload exhausts RAM/VRAM/CPU or drains battery | Resource manager, bounded concurrency, priority lanes, cancellation, pause/resume, CPU fallback | Sustained target-laptop performance and thermal tests |
| T-16 | IPC message spoofing, malformed payload or oversized request crosses process boundary | Private sockets, peer checks, schema validation, size limits, protocol versions, deadlines | Fuzzing and malformed/oversized IPC tests |
| T-17 | Retried job repeats an irreversible external side effect | Idempotency keys, outbox/confirmation pattern, durable state transitions, bounded retries | Duplicate delivery and crash/retry tests |
| T-18 | Asset with unclear copyright or redistribution rights is included in an open-source release | D-051 original/explicitly licensed assets; asset manifest; no game asset or voice cloning; P7-13 brand/IP review | Release artifact and provenance audit |
| T-19 | Local process or physical user obtains data while the session is unlocked | Restrictive file permissions, OS keyring, encrypted backups, minimal plaintext lifetime, user-controlled session lock | Local permissions and keyring-unavailable tests; document residual risk |
| T-20 | Service outage or local component crash causes unsafe fallback or hidden loss of state | Health checks, bounded restart, fail-closed policy, durable jobs, checkpoints, visible degraded state | Fault injection, restart and graceful-degradation tests |

## 6. Data classification and disclosure rules

- **Public:** already public information or content explicitly designated for public use. May be sent to an approved provider when task-relevant.
- **Personal:** owner projects, ordinary notes and account context. Local by default; external disclosure requires explicit task-specific approval and compatible provider terms.
- **Sensitive:** credentials, private messages, financial/account records, health-related content, private documents, camera/audio/screen data and other intimate personal context. Local-only by default; do not send to a provider whose terms allow training/product improvement or human review.
- **Secrets:** passwords, API keys, OAuth tokens, recovery keys and cryptographic private keys. Never include in model context, tool arguments, logs, plugin environments or backups by default.

Importance never overrides sensitivity. Redaction does not automatically make a payload safe; the Rust policy engine must authorise the actual data categories and destination.

## 7. Security response and recovery

- Emergency pause stops new tool execution, delegation, model requests, sensor capture and scheduled autonomous work; it must report actions that cannot be recalled.
- Revoke a connector by deleting local tokens, cancelling refresh jobs and disabling its capabilities.
- Quarantine a suspected plugin/model/asset and block its execution until reviewed.
- Preserve minimal audit evidence without retaining secrets or unnecessary private content.
- Restore from a verified backup into staging; keep the previous live state until the restored application passes integrity and startup checks.
- Security incidents, policy changes and accepted residual risks are recorded with date, impact, evidence and owner decision.

## 8. Residual risks and explicit limitations

- A compromised process running as the same OS user may still access files that the user account itself can access; application sandboxing reduces but cannot eliminate this risk.
- An external provider may retain or process data according to its current terms. Helena cannot guarantee provider-side deletion unless the provider offers and confirms it.
- A model can produce incorrect or misleading output. Model confidence or agreement between models is not proof.
- Sensor-derived presence, gesture, sound and environmental labels are estimates, not certainty about a person's identity, feelings, health or intent.
- Windows capture consent, UIA provider coverage, DWM behavior, GPU drivers and worker sandbox profiles vary by Windows build and must be validated on the target system.
- Loss of backup decryption material may make encrypted backups unrecoverable; key recovery and user education are required.
- Signatures, scans and community reputation reduce supply-chain risk but do not guarantee safety.

## 9. Release security acceptance

Stable 1.0 is blocked until:
- Every T-01..T-20 scenario has implementation controls and test evidence or a documented owner-approved exception.
- Rust remains the only policy authority and every privileged operation is re-authorised at execution time.
- No unresolved critical/high security or privacy issue remains.
- Provider age/audience/privacy/pricing eligibility and zero-spend tests pass.
- OAuth, sensor, plugin, browser, terminal, IPC, backup/restore and update security tests pass.
- The threat model, data-flow diagrams, permission inventory, SBOM, asset provenance and known residual risks are included in release documentation.
- The owner explicitly approves G7.

## Windows-specific threat-model additions

The Desktop 1.0 threat environment is Windows 11 x64. Add explicit tests for named-pipe ACL misconfiguration, loopback IPC exposure, AppContainer/restricted-token escape assumptions, Job Object lifecycle gaps, reparse-point/path traversal, UIA provider spoofing or incomplete trees, Graphics Capture consent/indicator behavior, secure-desktop/UAC refusal, Windows Credential Manager/DPAPI failure, installer/update signature validation and same-user process access. The Windows-native controls and limitations in PLATFORM_WINDOWS.md supersede Linux-specific controls for the initial release.
