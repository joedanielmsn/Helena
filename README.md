# Helena

Helena is a feature-rich, single-user AI desktop companion. The first release target is **Helena Desktop 1.0 on CachyOS/Linux**. Helena OS is a separate future project and is not part of Desktop 1.0.

## Start here

This repository is the source of truth for requirements, architecture, decisions and implementation. A coding agent must assume it has no prior project context and read these documents before acting:

1. [Hermes execution instructions](HERMES_INSTRUCTIONS.md)
2. [Project specification](PROJECT_SPECIFICATION.md)
3. [Feature list](FEATURE_LIST.md)
4. [Character bible](CHARACTER_BIBLE.md)
5. [Technical architecture](TECHNICAL_ARCHITECTURE.md)
6. [Architecture decisions and ADRs](DECISIONS_AND_ADRS.md)
7. [Requirements traceability](REQUIREMENTS_TRACEABILITY.md)
8. [Security and privacy threat model](THREAT_MODEL.md)
9. [Implementation master plan](IMPLEMENTATION_MASTER_PLAN.md)
10. [Implementation checklist](IMPLEMENTATION_CHECKLIST.md)
11. [Coding standards](CODING_STANDARDS.md)
12. [Testing strategy](TESTING_STRATEGY.md)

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
