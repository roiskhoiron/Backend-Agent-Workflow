# Glossary (ubiquitous language)

The specs (`skills/`, `agents/`, `skills/_shared/`) are written in Indonesian. Code identifiers are English,
taken from this table. Every domain class, method, and event in `src/agent/` must appear here, and every
term here must name something in code or config. `tests/runtime/test_glossary.py` (Phase 4) checks the code side.

| Code name | Spec term (Indonesian) | Context | Meaning |
|---|---|---|---|
| `Epic` | epic (from the ticket-production workflow), batch (`--batch`) | workflow | A group of tickets delivered together; aggregate root that owns its `Ticket`s |
| `Ticket` | tiket | workflow | One unit of work identified by a `TicketId`; moves Todo → In Progress → Ready To Review; Done only by a human |
| `TicketId` | KODE (`PREFIX-nomor`, e.g. `API-123`) | workflow | Immutable ticket identifier, format from `ticket-platform.md` → KODE tiket |
| `TicketStatus` | Todo, In Progress, Ready To Review, Done | workflow | Kanban column; `DONE` is only reachable through a human `Approval` |
| `Role` | peran (`agents/<peran>.md`) | workflow | An agent role: SPV, Planner, Validator, Coder, Reviewer, QA, Release, ... loaded from `agents/*.md` |
| `Skill` | skill, skill internal (`skills/<nama>/SKILL.md`) | workflow | A procedure loaded from a `SKILL.md`; flow skills are user-invocable, internal skills are not |
| `SkillFlow` | skill flow (`/validate-tiket`, `/develop-tiket`, ...) | workflow | Ordered `FlowStep`s of one flow skill, each assigned to a `Role` |
| `FlowStep` | langkah | workflow | One numbered step of a `SkillFlow`: role, skills used, expected `Handoff`, optional `Gate` |
| `Handoff` | hasil / laporan / rencana (validasi.md, rencana.md, uji.md, matriks-env.md) | workflow | The artifact a step hands to the next role: inputs, outputs, status, next role |
| `HandoffStatus` | Lulus / Gagal / Tertahan; Layak / Layak dengan catatan / Tidak layak | workflow | Outcome recorded in a `Handoff` |
| `TicketReference` | Acuan tiket | workflow | The documents (with refs) a ticket is built against; part of the context a role receives |
| `Run` | sesi / batch run | execution | One execution of a `SkillFlow` step by a `Role`; aggregate root, persisted as an event log |
| `RunId` | — | execution | Immutable run identifier |
| `Step` | — (one loop turn) | execution | One model turn inside a `Run`: model output, tool calls, tool results |
| `ToolCall` | — | execution | A model's request to run a named tool with JSON input (value object) |
| `ToolResult` | bukti (evidence) | execution | Output of a tool, possibly truncated (value object); always untrusted data |
| `TokenBudget` | — | execution | Max input/output tokens for a `Run` (value object) |
| `StopReason` | — | execution | `completed`, `max_steps`, `token_budget`, `gate_pending`, `policy_denied`, `fatal_error` |
| `PermissionPolicy` | pagar keamanan, "Selalu diblokir", "Tidak boleh" | governance | Deny-by-default rules per role: allowed tools, `PathScope`, command allowlist, write-requires-approval |
| `PathScope` | worktree tiket, folder kerja | governance | The directories a role may read or write (value object) |
| `Gate` | "Selalu berhenti dan tanya", gerbang validasi | governance | A pause that needs a human decision before the run continues |
| `GateKind` | deploy production, migrasi merusak data, memutus kompatibilitas, ... | governance | Why a gate exists (list in `docs/agentic-migration-plan.md` → Gates) |
| `Approval` | izin eksplisit, "ya" dari user | governance | A human decision on a `Gate`: approved or rejected, by whom, when |
| `RunStarted`, `StepCompleted`, `GateRequested`, `GateApproved`, `GateRejected`, `HandoffProduced`, `RunCompleted`, `RunFailed` | — | execution / governance / workflow | Domain events; the run event log is a list of them |
| `ModelPort` | model (opus/sonnet/haiku in specs) | integration | Port to a language model behind an API |
| `ToolPort` | alat, skrip `bin/` | integration | Port that executes a named tool |
| `TicketPlatformPort` | platform tiket | integration | Read/comment/move tickets; local file adapter in 1.0 |
| `DocsPlatformPort` | platform dokumentasi | integration | Publish reports; local file adapter in 1.0 |
| `RunRepository`, `EpicRepository` | — | execution / workflow | Persistence ports (append-only event log for runs) |
| `Clock` | — | shared | Time source port, so the domain never reads the system clock |
