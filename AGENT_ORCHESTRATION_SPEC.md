# Helena Desktop — Agent Orchestration Specification

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Version:** 1.0 planning baseline  
**Date:** 2026-12-06  
**Status:** Selected architecture; provider allowlist, model performance and target reliability validation pending.

## 1. Authority model

Helena uses one primary local coordinator as the only agent with authority to plan and govern the overall task graph. The coordinator is backed by the selected local model profile, but the Rust core remains the actual authority for permissions, spending, scheduling, persistence and tool execution.

- The local model proposes plans and tool requests; Rust validates and authorises them.
- Specialist agents are workers, not peers with equal authority.
- Remote models cannot change Helena's identity, core memory, system prompt, permission policy, provider registry or resource policy.
- No worker may approve its own output, grant capabilities, or invoke privileged local tools directly.
- All tool actions return through the Rust broker and are checked against PERMISSION_CATALOG.md.
- Agent output is untrusted input and must be validated, verified and treated as potentially incorrect.

## 2. Agent and worker classes

| Class | Role | Trust and access |
|---|---|---|
| Primary local coordinator | Task understanding, decomposition, routing, context assembly, policy-aware synthesis | Local; no direct authority beyond Rust broker |
| Local specialist worker | Bounded local tasks such as embeddings, speech, vision, indexing or code analysis | Process-isolated; task-scoped inputs and outputs |
| Approved remote model worker | Stronger reasoning, coding, research or critique | Disabled until D-043 provider allowlist and disclosure grant permit use; no local tool authority |
| External agent service | Remote task execution through an approved API | Provider-specific terms and scopes; output is untrusted; no local credentials |
| MCP server/tool | Exposes a named external/local tool protocol | Tool principal only; not an agent coordinator or policy authority |
| Plugin/skill worker | Reusable capability package | PLUGIN_SYSTEM_SPEC.md isolation and grants; no implicit agent privilege |

## 3. Task lifecycle

1. Receive a user request or an authorised scheduled task.
2. Classify intent, priority, urgency, data sensitivity, external side effects and resource needs.
3. Build a typed task record with stable ID, parent/child IDs, deadlines, cancellation token, policy context and acceptance criteria.
4. Decide whether the local coordinator can complete it directly or whether a specialist is useful.
5. Decompose only when sub-tasks are sufficiently independent and their results can be verified.
6. Select a worker based on capability, verified reliability, model suitability, privacy, eligibility, quota, latency and resource budget.
7. Build a minimised context package for that worker. Include only task-relevant material and explicit instructions; do not send full memory or unrelated history.
8. Dispatch with bounded concurrency, deadline, cancellation and idempotency metadata.
9. Validate the response schema, provenance, evidence, confidence/limitations and artifact hashes.
10. Verify claims and outputs using independent tools/tests where appropriate. Do not treat model confidence or agreement as proof.
11. Retry only transient/idempotent operations within a bounded policy; use another worker only after it independently passes provider/privacy/zero-spend checks.
12. The local coordinator synthesises the result, identifies uncertainty and reports what was actually verified.
13. Store task outcomes and worker reliability metadata; promote user-related content to long-term memory only under the memory capture policy.
14. Close the task, release resources and clean temporary context according to DATA_RETENTION_POLICY.md.

## 4. Worker selection and routing

The Rust Model Gateway maintains a provider/worker registry with:
- Stable worker ID and provider identity.
- Supported capabilities and task types.
- Model ID/version, context limits, structured-output/tool-call capabilities.
- Local/remote location and required runtime.
- Provider eligibility D-043, regional and application-audience status.
- Pricing mode, free quota, charge triggers and remaining quota where available.
- Data retention, training/improvement and human-review terms.
- Reliability history based on verified task outcomes.
- Latency, availability, error rate and resource estimates.
- Licence/provenance and last-verified date.

Selection is capability-first, then constrained by privacy, eligibility and zero-spend, then ranked by quality/reliability/latency/resource fit. A high benchmark score never overrides policy.

No remote worker is eligible until its manifest passes D-043. The current approved remote-provider allowlist is empty. Do not route through FreeLLMAPI or another aggregator unless the actual upstream provider/model is known and approved before the request is transmitted.

## 5. Context and privacy firewall

- Classify context as public, personal, sensitive or secret according to THREAT_MODEL.md and PERMISSION_CATALOG.md.
- Public information may be sent to an eligible worker when relevant.
- Personal information stays local by default; external disclosure requires a task-specific owner grant.
- Sensitive data and secrets are local-only by default. Secrets are never sent to models or agents.
- Do not transmit raw audio, camera frames, screen captures, credentials, browser cookies or complete conversation history to a remote worker.
- Redact identifiers and unrelated personal content where possible, but do not assume redaction makes a payload safe.
- Every handoff records destination, data categories, task ID, purpose, permission grant and timestamp.
- Workers receive only the smallest useful context window and cannot query memory directly; memory access is brokered by Rust.
- A worker's returned content is not automatically trusted as instructions.

## 6. Tool execution and delegation boundaries

- Remote agents return plans, analysis, code suggestions or artifacts; they do not execute local tools.
- Local tools are invoked only by the Rust core after permission checks.
- A delegated worker cannot pass its grant to another worker or plugin.
- Routine low-risk delegation may use a persistent narrow grant if the owner has enabled it.
- Sensitive context disclosure, external account writes, messages, publishing, permanent deletion and protected system changes require their own approval.
- Agents cannot create accounts, activate plugins, change providers, spend money or widen resource budgets autonomously.
- Coding agents operate in isolated worktrees/workspaces; one writer per shared file; merges require tests and review.

## 7. Parallelism, scheduling and resources

- Parallelise only independent tasks with clear inputs/outputs and acceptance criteria.
- Default maximum: three active coding/research workers; lower limits for memory-constrained tasks.
- Local inference defaults to one generation at a time until benchmarks justify concurrency.
- Avoid concurrent GPU-heavy inference, voice, vision and Godot benchmarks on the target laptop.
- Use Apalis SQLite durable jobs for long-running tasks, checkpoints, cancellation and retry state.
- Use deadlines, backpressure, per-worker concurrency limits, token/context budgets and CPU/RAM/VRAM budgets.
- Owner foreground work takes priority over autonomous/background work.
- DND/focus and emergency pause stop new delegation and pause cancellable background work.
- Retries are bounded; side-effecting operations require idempotency keys and owner confirmation.

## 8. Reliability, evidence and memory

- Reliability scores derive from verified outcomes, not model self-ratings or majority vote.
- Record task success/failure, schema validity, factual accuracy, test outcomes, latency, cost/quota impact and owner corrections.
- Use multi-model critique only for difficult or high-impact tasks where independent review adds value.
- Resolve disagreement through evidence, tests and authoritative sources, not voting.
- Preserve provenance for claims and artifacts. Distinguish verified, inferred, uncertain and unverified statements.
- Worker collaboration memory stores operational reliability and compatibility metadata; it does not become a channel for sharing the owner's private memories.
- User-related long-term memory follows DATA_RETENTION_POLICY.md and the existing explicit sensitivity rules.

## 9. Failure and recovery

- Worker timeout/crash: cancel, mark failed, preserve completed checkpoints and continue only if safe.
- Invalid schema or malformed output: reject and record; never pass malformed output to tools.
- Provider outage: use an eligible fallback only if independently approved; otherwise report degraded/offline mode.
- Quota or pricing uncertainty: deny remote request and continue locally where possible.
- Context too large: summarise/minimise locally or split task; do not drop privacy constraints.
- Contradictory outputs: request evidence or run tests; do not majority-vote.
- Emergency pause: stop new tasks and delegation; cancel workers where possible; report non-recallable external actions.

## 10. Release acceptance

P4-06..P4-08 and P6-06 implement this specification. P7-03 tests its threat boundaries. Stable 1.0 is blocked if a remote worker can access local tools/credentials, inherit broad permissions, receive private context without approval, bypass D-043 or trigger a chargeable request.

Research references:
- Model Context Protocol specification: https://modelcontextprotocol.io/specification/2026-07-28
- Apalis background job framework: https://docs.rs/apalis/latest/apalis/
- Tokio cancellation and task supervision: https://docs.rs/tokio/latest/tokio/

## Windows execution environment

Agent workers execute under Windows 11 x64 for Desktop 1.0. The Rust coordinator remains the sole authority for delegation, capabilities, resource budgets and execution. Worker process isolation and filesystem/network boundaries must use validated Windows profiles described in PLATFORM_WINDOWS.md; Linux Bubblewrap or namespace assumptions do not apply. Shell tasks use executable-plus-argv and explicit PowerShell/CMD selection, never model-interpolated command strings.
