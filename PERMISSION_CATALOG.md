# Helena Desktop — Permission and Capability Catalogue

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Version:** 1.0 planning baseline  
**Date:** 2026-12-06  
**Status:** Owner-approved policy design; implementation and UI validation pending.

## 1. Purpose

This catalogue defines what Helena may do, under which authority, and when owner confirmation is required. It is the implementation contract for the Rust permission engine. A model, agent, plugin, renderer, UI component or external provider cannot create or widen a grant.

Every grant identifies:
- Principal: Helena core, named worker, plugin, MCP server, account connector or tool.
- Capability: exact operation family.
- Resource scope: selected files/directories, account, device, app, workspace or endpoint.
- Purpose: task or feature for which access is granted.
- Data classes: categories that may be read or transmitted.
- Duration: one action, session, time-limited or persistent until revoked.
- Confirmation mode: automatic within a narrow pre-approved scope, confirm every time, or denied.
- Constraints: rate, size, concurrency, destination, command and resource limits.
- Audit: grant ID, issuer, timestamp, last use, decision and revocation state.

## 2. Authority and decision rules

1. Rust core is the only permission decision point. Every tool call, sensor start, data disclosure and external action is checked immediately before execution.
2. Model/agent suggestions and prior successful actions do not grant permission.
3. Grants are non-transitive. Delegated agents and plugins receive only explicitly passed task-scoped capabilities; they do not inherit the caller's full authority.
4. Unknown capability, unknown principal, ambiguous resource, expired grant or unavailable policy state means deny.
5. Owner approval is explicit, informed, scoped and recorded. A prompt that bundles unrelated permissions is invalid.
6. Routine low-risk operations may use a persistent narrow grant without repeated prompts. High-impact actions always pause for point-of-action confirmation.
7. Installation, account authorization and capability grant are three separate steps.
8. Revocation stops new operations immediately and cancels active sessions/jobs where technically possible.
9. Emergency pause blocks new model requests, delegation, tool execution, scheduled autonomous work and sensor sessions; it reports any operation that cannot be recalled.
10. No grant can override zero-spend policy, provider eligibility D-043, the threat model or platform age/audience restrictions.

## 3. Risk levels

| Level | Meaning | Typical handling |
|---|---|---|
| R0 — Public/read-only | No personal data or external side effect | May be available by default when narrowly scoped |
| R1 — Routine local | Reversible, low-impact local action | May be pre-approved for a named workspace/tool |
| R2 — Sensitive | Personal data, sensors, private account data or broader access | Separate explicit grant; visible status; minimise and audit |
| R3 — Consequential | External communication, permanent deletion, system changes, disclosure, publishing or irreversible action | Confirm each action at point of execution; preview and undo where possible |
| Denied | Outside scope, incompatible terms, unknown policy or unsafe capability | Always deny; no model/agent override |

## 4. Capability catalogue

| Capability ID | Operations and scope | Default state | Confirmation rule |
|---|---|---|---|
| system.status.read | CPU/RAM/GPU/VRAM/storage/battery/thermal/network telemetry | R0, read-only | May be enabled for local dashboard; no unrelated file or process inspection |
| app.lifecycle.control | Show, hide, focus, minimise, restore Helena windows | R1, local app only | Persistent grant; explicit exit is always user-initiated |
| desktop.window.read | Enumerate permitted windows, titles and metadata | Off until granted | Separate from screen pixels and input control |
| desktop.accessibility.read | Read AT-SPI semantic UI tree and events for selected apps | Off until granted | App-scoped; do not capture hidden fields unless required and granted |
| desktop.screen.capture | Capture selected display/window via XDG portal | Off until granted | Per-session visible indicator; pause/revoke immediately; raw frames discarded by default |
| desktop.input.control | Send keyboard/pointer actions through approved portal/EIS session | Off until granted | Confirm sensitive/high-impact sequences; show target and action; session timeout and emergency stop |
| clipboard.read | Read clipboard contents | Off until granted | Ask for each read unless a short task-scoped grant is active; never silently poll |
| clipboard.write | Write clipboard contents | Off until granted | Confirm if content is private or intended for external app |
| files.list.read | List/read files in owner-selected directories | Off until granted | Persistent only for explicit workspaces; deny traversal outside scope |
| files.create.edit | Create/edit files in selected workspaces | Off until granted | Persistent for approved workspaces; preview diffs and retain undo/version history |
| files.move.rename | Move/rename within approved workspaces | Off until granted | Confirm cross-scope moves and overwrites |
| files.delete | Delete files in approved workspaces | Off until granted | Preview and reversible trash by default; permanent deletion confirms each time |
| files.share.transmit | Upload, attach, email or otherwise transmit file content | Denied by default | Confirm exact files, destination and data classification every time |
| terminal.execute | Run argv-only processes in named task workspace under Bubblewrap/resource limits | Off until granted | Per-task grant; no shell-string interpolation; privileged/system-wide commands require separate owner approval |
| browser.navigate.read | Navigate/read web pages in dedicated Helena profile | Off until granted | May be pre-approved for bounded research; external page content remains untrusted |
| browser.download | Download to isolated task directory | Off until granted | Show source and destination; executable files remain quarantined until reviewed |
| browser.upload.submit | Upload files, submit forms or send content through a website | Denied by default | Confirm exact content, destination and action every time |
| microphone.speech | Capture microphone for live conversational speech recognition | Off until granted | Explicit session start, visible indicator, pause/revoke; raw audio not retained by default |
| microphone.ambient | Ambient sound-event classification | Off until separately granted | Separate from speech; visible indicator; raw audio discarded by default |
| camera.presence.gesture | Local coarse presence, pose/hand/face landmarks and gesture context | Off until granted | Separate camera grant; visible indicator; bounded frame rate; no identity inference or raw-frame retention |
| camera.identity.recognition | Familiar-person identity recognition | Denied in 1.0 | Requires a new ADR, informed consent from enrolled people, local-only design and privacy review |
| memory.read | Retrieve owner-approved memory records by category | R1, local core only | Sensitivity filters always apply; workers receive only task-scoped excerpts |
| memory.capture | Store low-sensitivity useful memory with provenance | R1, local only | Uncertain capture goes to review inbox; sensitive memory requires explicit permission |
| memory.correct.delete | Correct, supersede or delete memory and derived indexes | R2 | Show affected records/derivatives; confirm permanent deletion; verify propagation |
| memory.export | Export selected memory and metadata | Off until granted | Preview scope and destination; secrets excluded by default |
| model.local.infer | Send authorised task context to selected local model | R1, local only | Rust filters data and validates output; model has no direct tools or policy authority |
| model.remote.disclose | Send task context to an eligible remote model/provider | Denied until provider allowlist and disclosure grant exist | Confirm destination, model, data categories and terms; recheck D-043 before each dispatch |
| agent.delegate | Delegate a bounded task to a named approved worker | R1 for public/non-sensitive task context | Persistent narrow delegation may be allowed; private data disclosure requires separate approval; no privilege inheritance |
| plugin.install | Download/import and stage a plugin | Off until granted | Show publisher, source, hash, licence, requested capabilities and scan results |
| plugin.activate | Enable a plugin and grant listed capabilities | Off until granted | Separate explicit approval after review; install alone grants nothing |
| mcp.connect | Connect to a named local/remote MCP server | Off until granted | Validate endpoint/publisher and requested tools/resources; remote endpoint must be approved |
| account.connect.read | Authorise read-only access through an official OAuth API | Off until granted | System browser OAuth PKCE; provider must pass D-043; scopes shown before grant |
| account.write.send.publish | Modify account data, send messages, post or publish | Denied by default | Confirm each action and exact target/content; no autonomous public communication |
| scheduler.create | Create local reminders and scheduled tasks | R1, owner-visible | Persistent within user-defined rules; external side effects still require their own grants |
| weather.forecast.read | Fetch forecast for a manually selected city/coarse coordinates from an eligible non-commercial provider | Off until widget is enabled and city selected | No GPS/precise location; destination/terms/rate limits checked; cache and attribution visible |
| media.metadata.read | Read playback metadata/state from a selected MPRIS player | Off until widget/player is enabled | Local session D-Bus only; do not send metadata externally by default |
| media.playback.control | Play/Pause/Next/Previous and optional seek for a selected MPRIS player | Off until separately granted | Per-player grant; no OpenUri/Quit/playlist changes or media-file access |
| notes.quick.read.write | Read/create/edit/delete local quick notes in the Helena note store | Off until widget is enabled | Local only; no automatic memory promotion or external disclosure; export/delete visible |
| system.settings.change | Change Helena settings and preferences | R1 for reversible Helena-only settings | Confirm security/privacy/retention changes |
| system.package.manage | Install/remove OS packages, use sudo or modify protected system state | Denied by default | Owner approval for each operation; show exact package/command and rollback |
| network.egress | Connect to a named approved service/provider endpoint | Denied by default | Destination allowlist; provider terms, data class and cost checked before every request |
| backup.create.restore | Create encrypted backups or restore from a backup | R1 for scheduled local backups; restore is R2 | Backups exclude secrets; restore preview and owner confirmation before replacing live data |
| spending.purchase | Paid APIs, subscriptions, purchases, donations or chargeable use | Denied | Helena cannot spend independently; owner must explicitly approve a specific transaction outside ordinary autonomy |

## 5. Data classification

- **Public:** public web material or content explicitly designated for public use.
- **Personal:** ordinary owner projects, notes and account context. Local by default; external disclosure needs task-specific permission.
- **Sensitive:** private messages, account records, private files, sensor-derived context and intimate personal information. Local-only by default.
- **Secrets:** passwords, API keys, OAuth tokens, recovery keys and private cryptographic material. Never included in model context, tool arguments, logs, plugin environments or backups by default.

Importance never overrides sensitivity. A high-priority task does not create a right to disclose private data.

## 6. Default capability posture

- Enabled narrowly: Helena's own UI lifecycle, local resource telemetry, local core state and local model inference over approved task context.
- Off until explicit grant: screen capture, accessibility inspection, input control, clipboard, filesystem workspaces, terminal, browser, microphone, camera, ambient sound, plugins, MCP, account connectors and external model disclosure.
- Denied in the 1.0 default profile: autonomous public messaging/posting, familiar-person identity recognition, autonomous account creation, paid use, purchases and unrestricted system modification.
- Persistent grants are narrow, visible, expiring/revocable and inspectable in the Security Centre.

## 7. Permission decision record

Every allow/deny decision records: timestamp, principal, capability ID, resource scope, requested operation, purpose/task ID, data classification, destination (if any), grant ID, confirmation event, policy version and outcome. Redact content and secrets; log metadata sufficient for accountability without duplicating private payloads.

## 8. User-facing controls

The Security Centre must support:
- View active and historical grants by principal, capability, resource and data class.
- Inspect why a request was allowed or denied.
- Grant, narrow, time-limit, pause or revoke capabilities.
- See active sensor sessions and stop them immediately.
- Review pending high-impact actions with target, content and expected effect.
- Inspect external data disclosures and provider identity.
- Trigger emergency pause and view tasks that were stopped or could not be recalled.

## 9. Release acceptance

P2-03 must implement this catalogue in the Rust core and make it authoritative for all processes. P7-03 must verify every capability family with positive and negative tests. No UI, model, plugin, worker or agent may bypass the permission engine. Any capability not explicitly covered here is denied until the owner approves a documented update.

## Windows platform permission mappings

Permission IDs and default-deny behavior remain unchanged. Their Windows implementations are: semantic desktop access through UI Automation; screen/window pixels through user-authorized Windows Graphics Capture; keyboard/pointer automation through a separate interactive-session capability; files through scoped NTFS paths and ACLs; process/terminal execution through restricted worker profiles and Job Objects; audio through separately granted WASAPI devices; camera through an explicitly permissioned Windows capture adapter; media through per-session Windows media controls; credentials through Credential Manager/DPAPI. No permission may silently map to broader OS access. See PLATFORM_WINDOWS.md.
