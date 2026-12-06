# Helena Desktop — Plugin System Specification

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Version:** 1.0 planning baseline  
**Date:** 2026-12-06  
**Status:** Selected security architecture; ABI, SDK and target sandbox validation pending.

## 1. Purpose and non-goals

The plugin system extends Helena through independently versioned, reviewable and revocable capabilities. It must not weaken the Rust core's authority or make third-party code trusted merely because it is installed.

Plugins are not allowed to:
- Change Helena's identity, core policy, memory rules, permission engine or zero-spend policy.
- Grant themselves or other plugins new capabilities.
- Access the OS keyring, raw OAuth tokens, arbitrary user directories, default browser profile, display session or sensor devices directly.
- Call external networks directly unless a narrowly scoped capability is granted.
- Install/activate other plugins or update themselves silently.
- Perform public communication, account writes or other consequential actions without owner confirmation.
- Load native libraries into the trusted Rust core process.

## 2. Plugin types and runtimes

| Plugin type | Runtime | 1.0 policy |
|---|---|---|
| Portable logic/tool plugin | WebAssembly Component Model hosted by Wasmtime | Preferred community plugin format |
| Rust native plugin | Separate executable/process, never in-process dynamic library | Supported only through verified Bubblewrap/Landlock/seccomp isolation |
| Python skill/plugin | Separate CPython worker process | Supported only through verified sandbox and declared capability broker |
| TypeScript UI plugin | TypeScript compiled to JavaScript and run in a separate Node.js 26 LTS worker under Bubblewrap; returns a validated declarative UI tree over bounded stdio JSON-RPC | UI-only; no arbitrary DOM, QML loading, filesystem or network |
| External service connector | Rust-owned connector/broker or approved MCP server | Official API only; OAuth/provider eligibility and permission review |
| MCP server | Out-of-process MCP client integration | External tool protocol, not the plugin sandbox or policy authority |

The main Helena UI remains Qt Quick/QML. TypeScript UI plugins do not inject QML modules or load arbitrary Qt code. Do not claim that arbitrary TypeScript compiles to WASM: AssemblyScript supports a TypeScript-like subset, not all TypeScript, and Javy currently emits a core WASM module rather than a Component Model component. Compile TypeScript to JavaScript using the SDK toolchain and run it in a separate Node.js 26 LTS process under Bubblewrap. Communicate only through bounded JSON-RPC over stdio; no network listener. The host renders an allowlisted declarative component vocabulary and validates tree depth, node count, properties, asset sizes and event bindings. Plugin logic receives only declared inputs/events.

## 3. Manifest contract

Every plugin package must contain a machine-readable manifest and a human-readable summary. Required manifest fields:

- Stable reverse-domain plugin ID and display name.
- Semantic version and compatible Helena Plugin API versions.
- Publisher identity, signing-key fingerprint and signature metadata.
- Source URI/repository, immutable release identifier, content hash and provenance.
- Runtime type, entrypoint, component ABI/WASI version and target architectures.
- SPDX licence expression, notices, attribution and redistribution rights for all bundled assets.
- Dependency list with pinned versions/hashes and SBOM reference.
- Declared capabilities with exact resource scopes, operations, purpose and data classes.
- Requested network destinations and protocol; default is none.
- Requested filesystem roots and access modes; default is none.
- Device/sensor requests; default is none and most sensors are not available to plugins directly.
- CPU, memory, wall-clock, process, file-descriptor, disk, output and concurrency budgets.
- Data storage schema/version, retention and uninstall behaviour.
- Update channel, rollback compatibility and migration requirements.
- Security scan, review status and known limitations.

Missing, malformed, unsigned where signatures are required, incompatible or contradictory manifest data means quarantine/deny. A signature proves publisher/integrity provenance, not that the plugin is safe.

## 4. Capability model

Plugins request named capabilities from PERMISSION_CATALOG.md. The Rust host maps each request to a brokered interface; it never exposes ambient OS authority.

Examples:
- Read selected files through a scoped directory capability, not raw absolute paths.
- Write only to a per-plugin or task workspace unless a separate owner grant exists.
- Make network requests only through a Rust broker with destination, method, size, rate and data-class limits.
- Access memory only through a narrow query/store API with sensitivity and provenance checks.
- Use account connectors through a broker; plugin never receives access/refresh tokens.
- Request UI events and render declarative components; plugin cannot inspect other UI state unless separately granted.
- Request task delegation through the coordinator; it cannot create another principal or widen grants.

Every operation is re-authorised at execution time. Capability grants do not transitively pass to child processes or dependencies.

## 5. Isolation profiles

### WebAssembly components
- Use Wasmtime and a deliberately small versioned host API.
- Expose only explicit WASI capabilities required by the plugin.
- Deny ambient filesystem, network, process, credentials, display, clipboard and sensor access.
- Enforce fuel/time, memory, output-size and concurrency limits.
- Validate component imports/exports and ABI compatibility before activation.

### Native Rust and Python
- Execute out-of-process only.
- Use Bubblewrap namespaces, minimal read-only runtime mounts, a per-task writable workspace, sanitized environment and no home-directory mount.
- Disable network by default; no session bus, display socket, keyring socket or device access by default.
- Add Landlock where supported and reviewed seccomp profiles where available.
- Probe and verify effective restrictions. If required isolation is unavailable, refuse untrusted execution; never silently run unsandboxed.
- Use systemd user services/transient units only for lifecycle/restart/resource management, not as the sole security boundary.

### TypeScript UI
- Compile TypeScript to JavaScript in the SDK/build pipeline and run it in a separate Node.js 26 LTS worker process; do not run plugin JavaScript inside the trusted core or QML engine.
- Launch with Bubblewrap, a sanitized environment, read-only plugin package, per-plugin scratch directory only, no home/session-bus/display/keyring access and network disabled.
- Use bounded JSON-RPC 2.0 over stdio with strict schema, message-size, event-rate and deadline limits. The worker cannot open inbound listeners.
- The worker returns only a schema-validated declarative UI tree and emits typed action requests. Rust re-authorises every action; QML renders only an allowlisted component vocabulary.
- Do not provide arbitrary HTML/DOM, script injection, QML imports, local file access, network access or credentials.
- Node's runtime permission options may be used as defence in depth but are not the security boundary; Bubblewrap and the Rust broker are.
- Bound node count, nesting depth, event rate, text size and image/asset size. Plugin UI is visually identified as third-party and can be disabled independently.

## 6. Discovery, trust and installation lifecycle

Lifecycle:
1. Discover from official/community registry, Git repository or local import.
2. Download into quarantine; do not execute or auto-enable.
3. Verify publisher signature, immutable source, hash, manifest, SPDX licence and dependency provenance.
4. Run static/dependency/security checks and inspect requested capabilities.
5. Display publisher, version, source, licence, requested data/access, resource budgets, review status and warnings.
6. Owner separately approves installation.
7. Owner separately authorises any account connection or sensitive capabilities.
8. Stage and run sandbox conformance tests before activation.
9. Activate with the least-privilege grant; monitor resource use, errors and policy violations.
10. Updates repeat signature, provenance, compatibility, permission-diff and review checks. New capabilities require fresh approval.
11. On failure, quarantine/disable and roll back to the previous verified version.
12. Uninstall revokes capabilities, stops processes, cancels jobs and removes plugin-owned state according to the displayed retention policy.

No silent install, auto-activation, auto-update with new permissions or automatic permission expansion.

## 7. Registry and marketplace policy

- Official registry is curated and signed; community sources are clearly labelled.
- Registry records include publisher, source, version history, supported Helena versions, runtime, licence, requested capabilities, security findings, review state and last update.
- Community ratings/reputation are contextual signals, not proof of safety.
- Flag abandoned, vulnerable, unverified, unsigned, incompatible or over-privileged plugins.
- Do not install plugins merely because an agent discovered them. Discovery may create a recommendation; owner approval is required to install/activate.
- The registry cannot override provider age/audience restrictions, D-043, PERMISSION_CATALOG.md or THREAT_MODEL.md.

## 8. Failure handling and observability

- A plugin crash, timeout, resource-limit violation or malformed response must not crash the core or other plugins.
- Apply bounded retries only for idempotent operations; use idempotency keys for external side effects.
- Quarantine on repeated crashes, integrity/signature mismatch, capability abuse or sandbox failure.
- Record plugin ID/version/hash, capability, operation class, policy decision, resource usage, error and timestamp. Do not log secrets or unnecessary private payloads.
- Provide per-plugin status, disable, revoke, quarantine, rollback and uninstall controls in the Security Centre/Plugin Manager.

## 9. SDK and compatibility

- Publish versioned Rust/WASM host interfaces and generated language bindings. Publish a separate Node.js 26 LTS TypeScript UI worker SDK with a strict manifest, JSON-RPC schema and declarative UI component types.
- Provide a manifest schema, capability reference, test harness, sample plugins and local sandbox conformance suite.
- Maintain semantic compatibility rules and deprecation windows.
- Plugins declare minimum/maximum Helena API versions and runtime ABI.
- CI validates manifest, signatures in release workflows, licence metadata, SBOM, schema compatibility, sandbox policy and deterministic build inputs where feasible.
- Third-party plugins are not included in the core installer by default.

## 10. Release acceptance

P6-02 through P6-05 implement this specification. P6-11 and P7-03 verify adversarial cases from THREAT_MODEL.md. Stable 1.0 is blocked if a plugin can access undeclared resources, obtain credentials, bypass the Rust permission engine, exceed budgets without termination or silently gain new capabilities.

Research references:
- Wasmtime security model: https://docs.wasmtime.dev/security.html
- Wasmtime Component Model: https://docs.wasmtime.dev/introduction.html
- AssemblyScript language limitations: https://www.assemblyscript.org/concepts.html
- Javy output format and exports: https://bytecodealliance.github.io/javy/using/exports/
- Node.js LTS releases: https://nodejs.org/en/about/previous-releases
- WASI filesystem capability design: https://docs.wasmtime.dev/api/wasmtime_wasi/p2/filesystem/index.html
- Bubblewrap project: https://github.com/containers/bubblewrap
- MCP specification: https://modelcontextprotocol.io/specification/2026-07-28

## Windows worker isolation

The plugin manifest, capability model, review, versioning and fail-closed requirements remain unchanged. Windows Desktop 1.0 must use Wasmtime/WASM where appropriate and validate native worker containment with AppContainer/LPAC, restricted tokens, Job Objects, ACL-scoped workspaces, process mitigations and network restrictions. Bubblewrap, Landlock, seccomp and Linux namespaces are not Windows controls. If the required profile is unavailable, refuse the plugin rather than running it unsandboxed. See PLATFORM_WINDOWS.md.
