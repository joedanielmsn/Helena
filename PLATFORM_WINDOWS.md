# Helena Windows-First Platform Baseline

**Status:** Owner-directed platform migration baseline for Helena Desktop 1.0  
**Date:** 2026-12-06  
**Primary target:** Windows 11 x64, native desktop session.  
**Authority:** Supersedes all earlier CachyOS/Linux-first deployment assumptions. Platform-neutral product requirements remain unchanged. Linux may be considered after Windows Desktop 1.0. WSL2 is optional tooling only and is never a core runtime dependency.

## 1. Migration decision

Helena Desktop 1.0 starts on Windows, not CachyOS/Linux. This changes the platform target, not the agreed product scope.

Preserve the single-user product, Rust-first trusted core, local central coordinator, online specialist models, multi-agent orchestration, memory, skills, holographic character, voice, computer awareness, permission model, zero-spend rule, open-source direction and Stable/Experimental release channels.

Do not redesign the stack merely because the operating system changed. Retain selected cross-platform components unless a Windows prototype demonstrates a concrete blocker. **Qt/QML remains the selected desktop-shell direction and Godot remains the separate holographic-renderer direction.** Tauri is not selected and must not silently replace Qt. Windows-native APIs replace Linux-only integrations behind platform interfaces.

The former CachyOS-based Helena OS idea is deferred. No Linux distribution, OS respin or WSL2 dependency is approved for Desktop 1.0.

## 2. Approved architecture baseline

| Area | Windows-first direction |
|---|---|
| OS | Windows 11 x64 |
| Core | Rust stable, MSVC target, Tokio |
| Desktop shell | Qt 6 / Qt Quick / QML with thin C++ host |
| Hologram | Godot 4 separate process; validate transparent overlay and input behavior on Windows |
| AI workers | CPython workers managed by Rust; pinned Python and uv lockfile |
| Backend contracts | Protobuf/gRPC with Buf schema governance |
| UI bridge | Qt local-socket abstraction; validate Windows named-pipe transport and ACLs |
| Renderer bridge | Authenticated loopback WebSocket with per-launch capability token |
| Rust/Python IPC | Prefer private named pipes where supported by both clients; otherwise use loopback-only ephemeral TCP with a one-time secret delivered through a private inherited channel, strict authentication and no non-loopback bind. Prototype first. |
| Local inference | llama.cpp / llama-server behind Rust-owned gateway |
| Memory | Markdown canonical records; SQLite FTS5 and metadata; embeddings optional and replaceable |
| Durable jobs | SQLx/SQLite and Apalis, subject to Windows validation |
| Voice | sherpa-onnx and CPAL; validate WASAPI backend |
| Desktop awareness | Windows UI Automation (UIA) for semantic UI access; Windows Graphics Capture for user-authorized visual capture; separate input-control permission |
| Camera | Windows-supported capture API behind permissioned adapter; exact API and consent UX are prototype gates |
| Media | Windows media-session APIs / SystemMediaTransportControls; no MPRIS or session D-Bus dependency |
| Process execution | Tokio process supervision; PowerShell 7 preferred, Windows PowerShell fallback, CMD compatibility |
| Worker isolation | Wasmtime/WASM for portable plugins; evaluate AppContainer/LPAC, restricted tokens, Job Objects and ACL-scoped workspaces for native workers |
| Credentials | Windows Credential Manager and DPAPI-backed protection through a Rust vault abstraction |
| Storage | Windows known folders; per-user LocalAppData/RoamingAppData as appropriate; restrictive ACLs |
| Startup | User-controlled startup integration or Task Scheduler only when opted in; no Windows service for interactive desktop, audio, camera or UI automation |
| Packaging | Windows installer; initially NSIS-based EXE unless validation selects a better route; MSI may be evaluated separately |
| Qt deployment | Official Qt deployment tooling (windeployqt); include only required modules/plugins and correctly licensed MSVC runtime |
| Diagnostics | Rust tracing; Python structlog |
| Dependency checks | cargo-deny, pip-audit, SBOM and provenance review |

## 3. Windows development environment

Hermes must inspect the actual machine before changing it. Expected toolchain:

- Windows 11 x64.
- Rust stable with x86_64-pc-windows-msvc target.
- Visual Studio 2022 Build Tools, MSVC C++ workload and Windows SDK.
- CMake and Ninja where required.
- Qt Windows kit matching the selected MSVC toolchain.
- Godot 4 editor/export templates for the selected renderer version.
- CPython version verified against all required Windows wheels, managed by uv.
- Node.js LTS only for the separately specified UI-plugin worker.
- PowerShell 7; Windows PowerShell 5.1 fallback.
- Git for Windows.

Do not install dependencies globally or alter system configuration without existing owner-approval rules. Prefer project-local tool versions, reproducible lockfiles and documented setup scripts. Use PowerShell-compatible commands and native Windows paths. WebView2 is not a Helena dependency unless a separately approved component requires it.

## 4. Windows-native system integration

Implement platform capabilities behind Rust-owned interfaces. The Rust core remains the sole policy authority.

### Desktop and accessibility

- Use Microsoft UI Automation (UIA) for semantic element discovery and supported actions.
- Treat UIA output as untrusted application content.
- Use Windows Graphics Capture or another supported capture path for screen/window pixels, with user-visible permission and active-session indicator.
- Keep screen pixels, semantic UI inspection, keyboard/pointer control and clipboard access as separate permissions.
- Input simulation is limited to the interactive user session; never attempt secure desktops, credential prompts or UAC consent screens.
- Expect incomplete UIA providers; visual fallback requires separate permission.

### Audio, camera and media

- Use CPAL with the Windows audio backend (WASAPI where supported).
- Microphone capture and playback are separate capabilities with visible active state, device selection, pause and revocation.
- Implement camera access through a Windows-supported capture API only after validating device permission behavior and user controls.
- Use Windows media-session controls for opt-in metadata and playback. Keep per-player grants; do not infer permission to open URLs, change playlists or access media files.

### Processes, files and startup

- Use Rust/Windows APIs for process supervision, Job Objects, cancellation, resource limits and child-process lifecycle.
- Invoke commands as executable plus argument vector. Never build commands by interpolating model-generated shell strings.
- PowerShell 7 is preferred; support Windows PowerShell and CMD when needed.
- Scope file operations to granted roots, canonicalize paths, defend against reparse-point traversal and re-check access immediately before execution.
- Use Windows ACLs and known-folder APIs. Do not assume POSIX permissions, XDG directories, /home, /tmp, shell profiles or case-sensitive paths.
- Interactive capabilities run in the user's session. Do not use a Windows service as a workaround for desktop-session permissions.
- Startup is off by default until the user opts in; provide visible controls and a reliable disable/uninstall path.

## 5. Isolation and security

Do not mechanically translate Bubblewrap, Landlock, seccomp, systemd sandboxing or Linux namespaces into Windows instructions.

- Prefer Wasmtime/WASM with a minimal explicit host API for portable third-party extensions.
- For native/Python workers, prototype AppContainer/LPAC where compatible, restricted access tokens, Job Objects, process mitigations, ACL-scoped workspaces, sanitized environments and network restrictions.
- AppContainer is a Windows security boundary with explicit resource capabilities; it is not a blanket claim that every desktop workload can run there. Validate each worker class and required API.
- Windows Sandbox or a VM may be an optional stronger isolation tier where available and approved; never make it a mandatory runtime dependency.
- If required isolation cannot be established and verified, refuse the untrusted task. Never silently run it unsandboxed.
- Do not run Helena or workers as administrator by default. Use least privilege and asInvoker.
- Sandboxing is defence in depth, not a replacement for per-operation authorization.

## 6. IPC and local trust

- Qt local-socket transport may map to Windows named pipes; configure restrictive access control and validate client identity.
- Never rely on a default named-pipe security descriptor without review.
- Prove the chosen Windows transport works with the exact pinned Rust and Python gRPC libraries. If named-pipe interoperability is not supported, use loopback-only ephemeral TCP with an unpredictable per-launch token delivered through a private inherited handle/channel, strict message limits, deadlines, replay protection and process-lifecycle binding.
- Never bind internal services to 0.0.0.0, a LAN interface or a public endpoint.
- Renderer WebSocket remains loopback-only, authenticated with a fresh per-launch secret and closed on renderer exit.
- All IPC is versioned, schema-validated, size-limited, cancellable, rate-limited and audited.

## 7. Credentials, memory and data

- Store API keys and OAuth credentials in Windows Credential Manager or an appropriately reviewed DPAPI-backed vault adapter. Never store secrets in plaintext config, command-line arguments, environment variables, logs or model context.
- Keep Markdown as canonical memory and SQLite as a rebuildable/searchable index unless a separate approved ADR changes this.
- Place app data in documented per-user Windows locations, using LocalAppData for machine-local state/cache and RoamingAppData only when roaming is intentionally useful.
- Apply restrictive ACLs. Explain that same-user malware may still access user-owned data.
- Backups must be encrypted, integrity-checked and staged before restore. Do not back up credentials by default.
- Keep runtime data, secrets, user files, logs, model weights and public source separate.

## 8. Packaging and updates

- Produce a signed Windows installer when signing credentials and release policy are available; do not fabricate signatures.
- Validate on a clean Windows 11 x64 environment.
- Deploy Qt DLLs, platform plugins and QML modules with official Qt deployment tooling. Include the official MSVC redistributable where required; never copy private compiler runtime DLLs from a developer machine.
- Install per-user by default unless a separately approved all-users mode is implemented.
- Updates must be verified, staged, recoverable and user-visible. Do not auto-elevate or silently change protected settings.
- Stable and Experimental remain the only release channels.

## 9. Windows acceptance gates

Test on the target Windows 11 machine and a clean Windows 11 x64 environment:

1. Toolchain discovery, reproducible build and locked dependency installation.
2. Qt/QML startup, deployment, DPI scaling, multi-monitor behavior, tray/menu, startup and accessibility.
3. Godot transparent overlay, alpha compositing, always-on-top, focus, click-through regions, multi-monitor, renderer crash recovery and GPU/CPU usage.
4. Rust/Python IPC authentication, ACLs, reconnect, malformed/oversized payloads, cancellation and shutdown.
5. WASAPI device enumeration, microphone permission, hot-plug, interruption and fallback behavior.
6. UIA semantic access, Windows Graphics Capture consent/indicators, input-control boundaries and secure-desktop refusal.
7. Camera consent, pause/revoke, device hot-plug and logout behavior.
8. Native worker sandbox profiles, effective restrictions, resource limits and refusal when isolation is unavailable.
9. Credential vault, secret redaction, token revocation and key-unavailable behavior.
10. NTFS ACLs, reparse-point/path traversal, long paths, file locks and atomic writes.
11. Installer, uninstall, update, rollback, startup opt-in and clean-machine dependency closure.
12. CPU/RAM/VRAM, thermal, idle resource use and recovery on the owner's reported 16 GB RAM / 4 GB VRAM class of machine.

A documentation claim is not test evidence. Record exact Windows build, hardware, driver, compiler, Qt/Godot/Python versions, logs, measurements and failures.

## 10. Superseded Linux-specific assumptions

For Helena Desktop 1.0, the following are not requirements and must not appear as mandatory setup or runtime dependencies:

- CachyOS, Arch package management, PKGBUILD or pacman.
- Linux kernel, systemd user services, XDG directories or freedesktop portals.
- Bubblewrap, Landlock, seccomp or Linux namespaces.
- PipeWire, EIS, AT-SPI, MPRIS or session D-Bus.
- Linux UDS paths or POSIX permission bits as the only local IPC/security model.
- GTK/WebKitGTK or Linux compositor-specific behavior.
- WSL2, Docker or a Linux VM as a prerequisite.

These technologies may be mentioned as historical decisions or future Linux-port options, but must be clearly labeled as such.

## 11. Research references

- Qt 6.12 Windows supported configurations: https://doc.qt.io/qt-6.12/windows.html
- Qt 6.12 Windows deployment and windeployqt: https://doc.qt.io/qt-6.12/windows-deployment.html
- Godot window/overlay feature support: https://docs.godotengine.org/en/latest/about/list_of_features.html
- Godot transparent overlay guide: https://docs.godotengine.org/en/stable/tutorials/ui/creating_applications.html
- Godot mouse passthrough platform notes: https://docs.godotengine.org/en/4.x/classes/class_window.html
- Microsoft AppContainer isolation: https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation
- Microsoft AppContainer creation and capabilities: https://learn.microsoft.com/en-us/windows/win32/secauthz/implementing-an-appcontainer
- Microsoft UI Automation overview: https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-uiautomationoverview
- Windows named-pipe security and access rights: https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights
- Windows restricted tokens: https://learn.microsoft.com/en-us/windows/win32/secauthz/restricted-tokens

**Important:** This document selects the Windows platform direction, not every implementation detail. Any transport, sandbox, capture, camera or installer detail marked as a prototype gate must be validated before it is treated as supported.
