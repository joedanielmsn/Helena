# Helena

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


Helena is a feature-rich, single-user AI desktop companion. The first release target is **Helena Desktop 1.0 on Windows 11 x64**. Linux is a possible later port; the former CachyOS-based Helena OS direction is deferred.

## Start here

This repository is the source of truth for requirements, architecture, decisions and implementation. A coding agent must assume it has no prior project context and read these documents before acting:

1. [Windows-first platform baseline](PLATFORM_WINDOWS.md)
2. [Hermes execution instructions](HERMES_INSTRUCTIONS.md)
3. [Project specification](PROJECT_SPECIFICATION.md)
4. [Feature list](FEATURE_LIST.md)
5. [Character bible](CHARACTER_BIBLE.md)
6. [Technical architecture](TECHNICAL_ARCHITECTURE.md)
7. [Architecture decisions and ADRs](DECISIONS_AND_ADRS.md)
8. [Requirements traceability](REQUIREMENTS_TRACEABILITY.md)
9. [Security and privacy threat model](THREAT_MODEL.md)
10. [Implementation master plan](IMPLEMENTATION_MASTER_PLAN.md)
11. [Implementation checklist](IMPLEMENTATION_CHECKLIST.md)
12. [Coding standards](CODING_STANDARDS.md)
13. [Testing strategy](TESTING_STRATEGY.md)

## Implementation status

Planning and architecture are documented. **Product implementation must not begin until the owner explicitly approves Gate G0.** The first authorised work is Phase 0 preflight (P0-01 through P0-11), followed by an evidence report and a stop for owner review.

## Project boundaries

- Rust is the trusted local core and sole permission/spending authority.
- Local-first privacy, explicit permissions, zero-spend by default and fail-closed security are mandatory.
- Do not commit credentials, private owner data, model weights or runtime user data.
- Do not reduce approved requirements to placeholders.
- Do not change selected architecture without a documented proposal and owner approval.
- Public releases must use original or appropriately licensed creative assets and voices.

See [HERMES_INSTRUCTIONS.md](HERMES_INSTRUCTIONS.md) for the complete executor contract.

## Platform baseline

Windows 11 x64 is the initial target for Helena Desktop 1.0. Read PLATFORM_WINDOWS.md for the authoritative Windows toolchain, architecture mappings, security model and acceptance gates. Linux is a possible later port, not a prerequisite. The previous CachyOS-based Helena OS direction is deferred.
