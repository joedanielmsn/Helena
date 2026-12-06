# Helena Decisions and Architecture Decision Records

## Governance
Confirmed product decisions are recorded in PROJECT_SPECIFICATION.md, FEATURE_LIST.md and CHARACTER_BIBLE.md. Technical candidates are not decisions until an ADR is approved. Each ADR records context, options, criteria, evidence, trade-offs, licence/security/privacy impact, migration/reversal and owner approval. Hermes may research and prototype, not unilaterally lock material architecture. Keep superseded decisions and link replacements.

## Confirmed decisions index
| ID | Decision | Status |
|---|---|---|
| D-001 | Helena Desktop first; Helena OS later, CachyOS-based direction | Confirmed |
| D-002 | CachyOS/Linux first target | Confirmed |
| D-003 | Modular architecture and explicit interfaces | Confirmed |
| D-004 | One local central coordinator; online specialist models/agents | Confirmed |
| D-005 | Hybrid local-first memory; Obsidian preferred interface direction | Confirmed; implementation open |
| D-006 | Open-source copyleft preference; GPL-3.0-or-later candidate, not formally selected | Direction confirmed; licence open |
| D-007 | Stable and Experimental release channels only | Confirmed |
| D-008 | Dedicated replaceable holographic renderer | Confirmed |
| D-009 | Central permission enforcement outside model authority | Confirmed |
| D-010 | Zero spending without explicit owner approval | Confirmed |
| D-011 | Feature-rich Helena Desktop 1.0 baseline | Confirmed |
| D-012 | GitHub primary project tracker; owner may request ChatGPT review | Confirmed |
| D-013 | Hermes handles routine work; owner approves major architecture, consequential system changes and spending | Confirmed |
| D-014 | Owner-reported ASUS TUF A15, Ryzen 7 170 (verify exact identifier), 16 GB RAM, RTX 3050 Laptop 4 GB VRAM | Reported; audit pending |

## Provisional technical candidates — not decisions
Rust core/runtime; Python AI/provider adapters and skills; TypeScript UI if applicable; Qt/QML, Tauri, GTK or Slint shell; Godot renderer; llama.cpp inference with optional vLLM/ONNX; Markdown plus SQLite memory; typed in-process interfaces then IPC if justified; Protocol Buffers/gRPC/MCP as optional; CachyOS/Arch-compatible packaging. Validate compatibility, licence, security, performance, accessibility and maintainability.

## ADR template
### ADR-NNN: [Title]
- Status: Proposed / Accepted / Rejected / Superseded
- Date:
- Owner approval:
- Related requirements/tasks:

**Context:**  
**Constraints/evaluation criteria:**  
**Options and evidence:**  
**Decision:**  
**Rationale/trade-offs:**  
**Security/privacy/licence review:**  
**Migration and reversal plan:**

## Initial ADR backlog
- [ ] ADR-001 Formal project licence and contribution policy.
- [ ] ADR-002 Core language/runtime and repository structure.
- [ ] ADR-003 Desktop shell framework.
- [ ] ADR-004 Holographic renderer and asset pipeline.
- [ ] ADR-005 Local inference backend and initial model profile.
- [ ] ADR-006 Speech recognition, synthesis and wake controls.
- [ ] ADR-007 Memory canonical format, indexing and Obsidian integration.
- [ ] ADR-008 In-process/IPC and schema strategy.
- [ ] ADR-009 Tool/plugin execution and sandbox model.
- [ ] ADR-010 Packaging, installation, updates and rollback.
- [ ] ADR-011 CI, branch protection and contribution workflow.
- [ ] ADR-012 Data directories, backup encryption and key management.

Do not mark an ADR Accepted until evidence is recorded and the owner approves.
