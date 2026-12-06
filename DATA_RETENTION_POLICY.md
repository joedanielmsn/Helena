# Helena Desktop — Data Retention and Lifecycle Policy

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Version:** 1.0 planning baseline  
**Date:** 2026-12-06  
**Status:** Default policy selected; user-facing controls and implementation pending.

## 1. Principles

- Collect and retain the minimum data needed for the feature.
- Separate conversation history from long-term memory and from operational audit metadata.
- Raw audio, camera frames and screen captures are ephemeral by default; derived labels are not automatically persistent.
- Importance never overrides sensitivity. Sensitive data requires explicit owner approval before long-term capture or external disclosure.
- The owner can inspect, correct, export and delete retained data. Deletion must propagate to derived indexes and caches.
- Backups are distinct from live retention; the UI must explain that a deleted item may remain in an existing encrypted backup until that backup expires or is explicitly deleted.
- Provider-side retention is governed by each provider's current terms; Helena must not promise deletion it cannot verify.

## 2. Default retention schedule

| Data class | Default retention | Storage/handling | Owner controls |
|---|---|---|---|
| Working task context | Until task completion/cancellation; short cleanup grace period | In-memory or task-scoped state; no permanent memory unless promoted | Inspect, save as memory, discard |
| Short-term conversational context | Rolling 24 hours | Compact local context/summaries; not a full transcript archive | Clear immediately; inspect summary |
| Conversation history | Persistent locally until owner deletes it | User-visible searchable history, separate from semantic long-term memory | Search, export, delete conversations; disable history for ephemeral sessions |
| Long-term memory | Until owner deletes/supersedes it | Markdown canonical records with provenance, importance, sensitivity and version links | Inspect, correct, supersede, export, delete |
| Raw speech audio | Not retained; only bounded in-memory rolling buffers during active session | Local ASR/VAD; discard after processing | Start/pause/revoke microphone; no raw-audio archive |
| Speech transcript | Stored as conversation text only when conversation history is enabled | Local conversation store; not automatically promoted to long-term memory | Delete conversation; promote selected facts to memory |
| Raw camera frames/video | Not retained; bounded in-memory frame processing only | Local processing; discard immediately after task | Start/pause/revoke camera; no recording feature by default |
| Screen captures | Not retained after the authorised task unless owner explicitly saves a capture | Portal-authorised transient frames; no background recording | Per-session grant; inspect/save/delete explicit capture |
| Ambient sound labels | Not persisted by default | Local classification; discard scores/events after session | Separate environmental-memory opt-in; select retention per category |
| Camera-derived presence/gesture labels | Not persisted by default | Local uncertain observations only | Separate explicit opt-in if future feature stores summaries |
| Operational audit metadata | 90 days rolling | Local append-oriented metadata; redact content and secrets | Inspect/export; owner can clear with explicit confirmation |
| Diagnostic logs | 7 days rolling | Redacted local logs; no prompts, tokens or raw sensor payloads | Inspect/export/clear; diagnostics can be disabled |
| Plugin operational metadata | 30 days rolling | Plugin ID/version/hash, capability decisions, resource/error metadata only | Inspect/export/clear; no private payload logging |
| Browser download staging | 24 hours after task completion unless promoted | Isolated per-task download directory | Promote to owner workspace or delete |
| Tool workspaces | Until task completion; cleanup after 7 days idle | Isolated workspace with task ID and recovery metadata | Keep, export, delete; prompt before deleting uncommitted user work |
| Model prompt/response payload logs | Not retained by default | Transient in-memory processing; minimal metadata only | Explicit per-task debug capture with redaction and expiry |
| Credentials and OAuth tokens | Until revoked or provider invalidates them | OS keyring only; never copied into memory/backups/logs | Inspect connector metadata, revoke and delete tokens |
| Local model weights | Until owner removes them | User-controlled model store with hash/licence/provenance | Inspect, switch, remove; no automatic download |
| Encrypted backups | Manual by default; scheduled backup is opt-in | User-selected destination, encrypted age-format archive after crypto adapter review | Configure schedule/retention, inspect, export, delete |
| Temporary caches/embeddings | Rebuildable; delete when source is deleted; cache expiry 30 days idle | XDG cache directory; never canonical source | Clear/rebuild; deletion propagation required |
| Weather response cache | 1 hour by default; no precise location retained | Cache forecast data for the manually selected city; store city label/config separately | Clear cache; change/remove city; no GPS history |

## 3. Conversation history versus memory

Conversation history exists for user-visible continuity and search. It is not automatically the long-term memory database.

- History is stored locally and remains searchable until the owner deletes it or chooses an ephemeral session.
- The active conversational context is a rolling 24-hour window, compacted to summaries as needed.
- Long-term memory stores selected facts, preferences, project context and useful episodic/procedural knowledge with provenance.
- Automatically capture only useful low-sensitivity information. Ambiguous captures go to a review inbox.
- Sensitive information is not automatically promoted to long-term memory.
- Full transcripts are not used as a substitute for curated memory.
- Deleting a conversation does not automatically delete an independently approved memory derived from it; the UI must show linked memories and offer a clear review path.

## 4. Sensor and observation rules

- Speech audio is processed locally by default and discarded after recognition. Text transcripts may be stored only under the conversation-history setting.
- Camera frames are processed locally at bounded resolution/rate and discarded immediately. No raw recording or frame archive by default.
- Ambient sound classification is separately permissioned from conversational speech. Raw audio and raw scores are discarded after processing.
- Sensor-derived event labels are not stored unless the owner separately enables environmental memory and chooses the relevant categories.
- Sensor labels carry source, timestamp, confidence/uncertainty and expiry. They are observations, not facts about identity, health, emotion or intent.
- Revoking a sensor permission stops capture and cancels pending sensor jobs.

## 5. Deletion and derived-data propagation

Deleting or correcting a canonical memory record must propagate to:
- SQLite metadata and FTS5 indexes.
- Embeddings/vector rows and cached retrieval results.
- Summaries and derived memory links where the deleted source materially contributed.
- Plugin-owned copies or task caches that were created through a brokered memory capability.
- Scheduled jobs and notifications that contain the deleted content.

The system must report any copy that cannot be recalled (for example, an already delivered external message or an existing encrypted backup). Do not claim complete deletion when a backup/provider copy remains.

## 6. Backup and recovery interaction

- Backups are manual by default. Scheduled backups require explicit setup and show destination, cadence and retention.
- Credentials, OAuth tokens, API keys, browser profiles and raw sensor data are excluded by default.
- A backup manifest records included databases, Markdown records, approved attachments, schema versions, hashes and creation time.
- A deletion from live memory does not silently rewrite an older immutable backup. The owner can delete affected backup archives or wait for configured expiry; the UI must explain the difference.
- Restore always stages, validates and previews before replacing live data, with a rollback point.

## 7. Provider and plugin retention

- External model requests pass through D-043 eligibility and data-disclosure checks.
- The UI displays provider retention, human review and training/improvement use before a disclosure grant.
- If provider-side retention terms are unknown or incompatible, deny transmission.
- Plugins may keep only per-plugin state declared in their manifest. The owner can inspect and delete that state on uninstall.
- No plugin, worker or agent may retain credentials or raw sensor payloads outside its approved scope.

## 8. User-facing controls

The Privacy/Data Centre must show:
- Data categories, current retention period and storage location.
- Conversation history and memory as separate views.
- Active sensor permissions and whether any session is running.
- External disclosure history with provider, model, data categories and timestamp.
- Backup destinations and expiry/retention.
- Plugin-owned data and deletion status.
- Clear/export/delete controls with a preview of affected derived data and backups.

## 9. Release acceptance

P4-09..P4-13, P5-14..P5-17, P2-17 and P7-12 must implement and test this policy. Stable 1.0 is blocked if raw audio/video is retained by default, sensitive memory is silently promoted, deletion fails to propagate to derived indexes, or the UI misrepresents backup/provider deletion.


## Media metadata retention
Media-player identity, track title and playback state are transient widget data and are not persisted by default. Do not add listening history to memory or send track metadata to remote models without a separate explicit data-disclosure grant.


## Quick notes
Quick notes are stored locally in a separate note collection and remain until the owner deletes them or sets an expiry. They are not automatically promoted into semantic long-term memory or sent to external models. Promotion to long-term memory is an explicit user action that records provenance and sensitivity. Expired notes are deleted with confirmation/recovery rules appropriate to their content.

## Windows storage mapping

Retention periods, deletion propagation, canonical Markdown memory and SQLite index policy remain unchanged. For Windows Desktop 1.0, use documented per-user LocalAppData/RoamingAppData locations as appropriate, restrictive NTFS ACLs, Windows Credential Manager/DPAPI for secrets and a clearly documented export/delete workflow. Do not use XDG directories as a Windows runtime requirement. See PLATFORM_WINDOWS.md.
