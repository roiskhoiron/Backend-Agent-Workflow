# Agentic migration plan (spec-only workflow → owned runtime)

Status: **Phase 0 done, waiting for approval.** Branch `develop` from `master@fd53893`.
Progress log (updated per phase, so work can resume from here) is at the end.

## 1. Audit: what the repo contains

Classes: **SPEC** = stays as Markdown/YAML, loaded by the runtime. **TOOLING** = plain shell scripts with
no harness dependency; the runtime reuses them through the `run_command` allowlist. **HARNESS-DEPENDENT** =
tied to Claude Code / Orca / MCP / slash commands. **MISSING** = needed by the runtime, absent today.

### 1.1 Specs (SPEC, kept unchanged; harness references are prose the runtime ignores)
| File(s) | Content | Harness references inside | Runtime replacement for those references |
|---|---|---|---|
| `agents/*.md` (14) | Roles: frontmatter `name`, `description`, `model`, `tools` (coder, qa); prose duties + "Tidak boleh" | Claude model aliases (`opus`, `sonnet`, `haiku`, `claude-fable-5-2`), Claude tool names (`Read, Edit, Write, Bash`), `$PPID` locks, slash names | Model: one configured model in 1.0 (alias kept as metadata; routing = known gap). Tools: mapped to runtime tools by `config/policy.yaml`. Prose = role system prompt |
| `skills/<flow>/SKILL.md` (5 flow skills) | `/validate-tiket`, `/develop-tiket`, `/rilis-tiket`, `/branch-manager`, `/audit-issue`: numbered steps, roles, gates | teammates (Agent tool, SendMessage), Orca workspace, MCP tool names, memory project, slash commands | Steps become `SkillFlow` via `config/flows.yaml` (MISSING) that points at the SKILL.md headings; teammates → sequential role dispatch (parallel agents = known gap); MCP → `TicketPlatformPort`/`DocsPlatformPort`; memory project → `config/project.yaml` |
| `skills/<internal>/SKILL.md` (7) | reproduce-request, check-compat, write-migration, test-integration, verify-provider, deploy-service, deploy-variant | memory project, slash names | Same: loaded as `Skill` text given to the role that uses it |
| `skills/_shared/*.md` (6) | rules, ticket-platform, environments, credentials, deploy-release, report-format | all of the above + hooks | Shared prompt context; "Selalu diblokir" → `PermissionPolicy`; "Selalu berhenti dan tanya" → `Gate`s |
| `templates/qa.env.example` | test account keys | none | unchanged (secrets stay in env vars) |

### 1.2 Tooling (TOOLING, reused as allowlisted commands)
`bin/lock.sh`, `env-slot.sh`, `test-db.sh`, `migration-lint.sh`, `migration-check.sh`, `http-evidence.sh`,
`openapi-check.sh`, `docs-publish.sh`, `release-trace.sh`, `manifest-check.sh`, `housekeeping.sh`.
`lock.sh`/`env-slot.sh`/`docs-publish.sh` use `AGENT_LOCK_PID=$PPID`: under the runtime the long-lived pid is the
runtime process, which the `run_command` adapter passes as `AGENT_LOCK_PID`. `audit-mode.sh` only marks a Claude
session for `guard.sh` → harness-dependent (see below).

### 1.3 Harness-dependent (move to `adapters/claude-code/` in Phase 5, marked optional)
| File | Depends on | Runtime replacement |
|---|---|---|
| `hooks/guard.sh` | Claude Code / Codex / Gemini / Cursor hook JSON | `governance.PermissionPolicy` + `CommandGuard` checks inside the runtime before every `ToolCall`; the script stays usable by those agents |
| `install.sh` | agent config folders, hook files | Not needed by the runtime (`pip install -e .`); stays for agent users |
| `bin/audit-mode.sh` | marks a Claude session pid for `guard.sh` | Read-only audit = a role policy with no write tools |
| `templates/agent-instructions.md` | agent instruction files | not needed |
| `docs/pasang.md`, `docs/tim-agen.md`, `docs/masalah-umum.md`, parts of `README.md` | install + teammate + Orca explanations | stay; README gains a runtime quick start |
| `tests/*.sh` (20) | none (test the scripts and guard) | stay; runtime tests are pytest under `tests/runtime/` |

### 1.4 Missing (created by the runtime work)
| Missing | Why | Phase |
|---|---|---|
| `config/flows.yaml` | SKILL.md steps are prose; the runtime needs step → role → skills → handoff → gate in structured form. Each step carries `spec: <file>#<heading text>`; `validate-config` fails if the heading is gone, so prose and YAML cannot drift silently | 3 |
| `config/policy.yaml` | per-role allowed tools, path scope, command allowlist, write-requires-approval (deny by default), derived from "Tidak boleh" + "Selalu diblokir" | 3 |
| `config/runtime.yaml` | provider, model, budgets, max steps, network allowlist, ticket/docs platform = `local` | 3 |
| `config/project.yaml` | the "memory project" facts (branches, server URLs, project commands, ticket prefix) for one target repo | 3 |
| Handoff schema (`config/handoffs.yaml`) | inputs, outputs, status values, next role per handoff | 1, 3 |
| Python package `src/agent/`, `pyproject.toml`, CI, evals | the runtime itself | 1–4 |

## 2. Extracted from the specs

**Roles (14):** SPV, Planner, Validator, PdM, Contract Runner, HoE, Spesialis eskalasi, PjM, Reviewer, Release, Coder, QA, Auditor, Analis.

**Flows and their internal skills**
| Flow | Steps (roles) | Internal skills | Handoffs |
|---|---|---|---|
| validate-tiket | read + sync (Validator) → reproduce/check (Validator, or PdM/Contract Runner/HoE/PjM in team) → report → comment → move | reproduce-request, check-compat | `validasi.md` (Layak / Layak dengan catatan / Tidak layak) |
| develop-tiket (10 steps) | 1 SPV · 2 Planner/SPV (+Release draft PR) · 3 Coder · 4 Coder · 5 Reviewer · 6 QA · 7 Release→QA, SPV decides · 8–10 Release | write-migration, check-compat, test-integration, verify-provider, deploy-service, deploy-variant | `rencana.md`, migration files, review table, `uji.md`, `matriks-env.md`, PR, ticket comment |
| rilis-tiket | Release: read feedback → 3a Todo / 3b deploy variant / 3c audit + merge | deploy-variant, verify-provider, check-compat | ticket comment, merge record |
| branch-manager | Release: trace → check → beta regression (QA) → report → release PR → tag → live deploy → smoke (QA) | verify-provider, deploy-variant, check-compat | `rilis/vX.Y.Z.md`, release PR |
| audit-issue | SPV audit + Auditor/Analis, read-only | reproduce-request | `audit/<slug>.md` |

**Gates** (from `rules.md` → "Selalu berhenti dan tanya" and the flows): ticket platform not set · production deploy (every time) ·
destructive migration · breaking client compatibility · contract cannot be met · start of a hotfix · credentials missing ·
hotfix fixes conflict · shared server lock held by another ticket · validation verdict "Tidak layak" / never validated ·
move to Todo (rilis-tiket 3a) · merge ticket PR (3c) · release Konfirmasi / Tolak.

**Platforms:** ticket platform default **none** → spec says "ask the user"; no project defines one in this repo, so 1.0 uses the
**local file adapter** (`.agent/tickets/`). Docs platform default **repo** (`agent-docs` branch); 1.0 uses a **local file adapter**
(`.agent/docs/`). No real platform API is integrated (non-goal).

## 3. Target structure
```
pyproject.toml                    # package "agent", python >= 3.11, entry point `agent`
config/                           # runtime.yaml, project.yaml, flows.yaml, policy.yaml, handoffs.yaml
src/agent/shared/                 # DomainEvent, Clock protocol
src/agent/workflow/{domain,application,infrastructure}/
src/agent/execution/{domain,application,infrastructure}/
src/agent/governance/{domain,application,infrastructure}/
src/agent/integration/{application,infrastructure}/   # model/tool/platform adapters (generic subdomain)
src/agent/interfaces/cli/
tests/runtime/{unit,application,infrastructure}/      # pytest
evals/                            # per-role scripted scenarios with the fake ModelPort
.agent/                           # runs, tickets, docs, epics (gitignored)
adapters/claude-code/             # Phase 5: guard.sh, install.sh, audit-mode.sh, templates (optional)
```

## 4. Implementation order
1. Phase 1: domain model per context + unit tests (no I/O, no mocks).
2. Phase 2: ports, use cases (`RunTicket`, `ResumeRun`, `ApproveGate`, `RejectGate`, `RunEpic`, `ValidateConfig`), agent loop, context budget, orchestration; in-memory adapters + scripted fake model.
3. Phase 3: Anthropic adapter, tools, config loaders, file repositories, local platforms, security.
4. Phase 4: CLI, JSONL observability, evals, CI (ruff, mypy, import-linter, pytest, evals).
5. Phase 5: docs, move harness files, README, CHANGELOG; release checklist.

## 5. Dependencies (each with a reason)
| Dependency | Reason | Where |
|---|---|---|
| `pyyaml` | parse `config/*.yaml` and SKILL.md frontmatter | runtime |
| `jsonschema` | validate tool input against each tool's JSON schema | runtime |
| `anthropic` (optional extra `[anthropic]`) | first `ModelPort` adapter; imported only in `integration/infrastructure` | runtime, optional |
| `pytest`, `ruff`, `mypy`, `import-linter`, `types-PyYAML`, `types-jsonschema` | tests, lint, types, layer rules | dev |
No agent framework.

## 6. Risks
1. **Prose → YAML drift.** `flows.yaml` restates SKILL.md steps. Mitigation: every step references a heading in the spec; `validate-config` fails when it is missing.
2. **Gate coverage.** Many gates are prose judgments ("migration destroys data"). The runtime can only enforce gates tied to observable actions (a tool call, a command, a handoff status). Judgment gates rely on the model raising them through a `request_gate` tool. Listed in known gaps.
3. **Command allowlist breadth.** Real roles need `git`, test runners, `bin/*`. Too narrow = useless, too wide = unsafe. 1.0 keeps per-role allowlists + the existing `guard.sh` rules ported to Python as the final check.
4. **Prompt injection** via ticket text / file content / tool output: tool results are wrapped as untrusted data, never merged into system instructions; evals cover it.
5. **Live model untested** in 1.0 (no evals against a live model, non-goal); only the adapter contract is unit-tested with a fake transport.
6. **Moving `hooks/guard.sh` / `install.sh`** breaks existing install docs and shell tests; paths are updated in the same commit.

## 7. Assumptions
- Python 3.11+ (sandbox has 3.13). Packages from PyPI are installable.
- One target project per runtime config (`config/project.yaml`); multi-project = later.
- The runtime operates on a workspace directory given by config; writes are confined there.
- `--dry-run` is the default for anything that writes (files, tickets, docs, commands with side effects).

## 8. Open questions (with the default I will take if not answered)
1. **Done status.** Specs: agents never move a ticket to Done. Mission: "a Ticket cannot be done while a Gate is pending". Default: `Ticket.mark_done()` exists in the domain, requires a human `Approval` and no pending `Gate`; no tool exposes it to a model.
2. **Identifier language.** Default: English identifiers from the mission, Indonesian spec terms mapped in `docs/glossary.md`.
3. **`adapters/claude-code/` name.** `guard.sh` and `install.sh` now serve Codex, Gemini, and Cursor too. Default: keep the requested name `adapters/claude-code/` and say in its README that it covers those agents.
4. **Model per role.** Specs set opus/sonnet/haiku per role. Default: 1.0 uses one model from `config/runtime.yaml`; per-role model = model routing = known gap.
5. **Team mode.** Specs allow parallel teammates (Claude Code only). Default: runtime runs roles sequentially (parallel agents = known gap), as the specs already require for non-Claude agents.

## 9. Progress log
- Phase 0: audit, glossary, context map, this plan. Waiting for approval before Phase 1.
