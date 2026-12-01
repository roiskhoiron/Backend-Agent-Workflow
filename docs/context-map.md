# Context map

```mermaid
flowchart LR
  subgraph core[workflow - core domain]
    E[Epic / Ticket] --- SF[SkillFlow / FlowStep / Role / Skill] --- H[Handoff]
  end
  subgraph sup1[execution - supporting]
    R[Run / Step / ToolCall / TokenBudget / StopReason]
  end
  subgraph sup2[governance - supporting]
    P[PermissionPolicy / PathScope] --- G[Gate / Approval]
  end
  subgraph gen[integration - generic]
    M[ModelPort adapters] --- T[ToolPort adapters] --- TP[TicketPlatform / DocsPlatform adapters] --- GI[git]
  end
  specs[(Specs: skills/, agents/, skills/_shared/, config/)] -->|loaded as configuration, ACL| core
  core -->|customer-supplier: start a Run for a FlowStep| sup1
  sup1 -->|conformist: asks before every ToolCall| sup2
  sup1 -->|GateRequested event| sup2
  sup2 -->|GateApproved / GateRejected event| core
  sup1 -->|ports, anti-corruption layer| gen
  core -->|ports| gen
```

| Upstream → downstream | Relationship | How they talk |
|---|---|---|
| Specs → workflow | Anti-corruption layer | `workflow/infrastructure` config loaders parse Markdown frontmatter + `config/*.yaml` into `Role`, `Skill`, `SkillFlow`; domain never sees Markdown |
| workflow → execution | Customer–supplier | `workflow/application` calls the execution use case `StartRun(role, step, context)`; gets back a `RunOutcome` (stop reason + handoff). No import of execution domain classes |
| execution → governance | Conformist | Before each `ToolCall` the loop calls governance `CheckToolCall`; it gets `allow`, `deny(reason)`, or `needs_approval(gate)` |
| execution ↔ governance (events) | Published language | `GateRequested` raised by execution; `GateApproved` / `GateRejected` raised by governance; handled in application layers |
| execution, workflow → integration | Ports and adapters | `ModelPort`, `ToolPort`, `TicketPlatformPort`, `DocsPlatformPort`, `RunRepository`, `EpicRepository`, `Clock` defined in application layers; adapters in `*/infrastructure` |
| shared kernel | Shared kernel (minimal) | `shared/` holds only `DomainEvent` base and `Clock` protocol |

Rules enforced by import-linter (Phase 4 CI):
1. `*.domain` imports nothing from `application`, `infrastructure`, `interfaces`, or other contexts' domain.
2. `*.application` imports only its own domain and `shared`; other contexts only through their `application` modules.
3. `*.infrastructure` may import its own application + domain; provider SDKs (`anthropic`) only in `integration.infrastructure`.
4. `interfaces` imports application + infrastructure (composition root), never domain internals directly except value objects for parsing.
