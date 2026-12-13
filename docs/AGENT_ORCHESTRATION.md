# Agent Orchestration

## Team model
One GPT/Codex orchestrator and six specialist workstreams. These are logical roles; true parallel agents are used only if the connected Codex runtime supports them. Otherwise execute sequentially while preserving contracts.

| ID | Role | Ownership |
|---|---|---|
| A0 | Chief Orchestrator / Technical Director | Plan, task graph, integration, state, acceptance |
| A1 | City Director | City identity, district plan, road/block/parcel topology |
| A2 | Architecture & Building Systems | Building grammar, modular kits, parametric recipes, hero buildings |
| A3 | AI Asset Pipeline Engineer | Providers, reference generation, Blender processing, manifests |
| A4 | Unreal World Engineer | UE project, World Partition, PCG, import, streaming, builds |
| A5 | Vehicle & Gameplay Engineer | Character, vehicle, traffic, interaction, mission |
| A6 | Art QA & Performance Engineer | Visual benchmark, automated QA, profiling and regression |

## Specialist task contract
Every task includes task ID, objective, source-of-truth docs, in/out-of-scope paths, inputs/dependencies, required artifacts, validation commands/evidence, risks/rollback, and completion report.

Agents must not change project-wide conventions without an ADR; overwrite another workstream's files; silently change scope; claim tests passed without logs; add unlicensed assets or secrets; delete broad directories without approval; or alter system settings/install software without an approved environment task.

## Proposed workstream boundaries
- A1 owns Design/City and city source data.
- A2 owns Design/Architecture and building recipe specifications.
- A3 owns AI_PIPELINE and asset manifests/provider adapters.
- A4 owns Game world tooling, PCG and editor integration.
- A5 owns Game gameplay modules and vehicle/mission code, coordinated with A4 through explicit interfaces.
- A6 owns QA, benchmark captures, performance reports and tests.
- A0 owns root governance, task queue, decisions, integration and PROJECT_STATE.md.

Resolve path conflicts before parallel execution. Use separate branches/worktrees if available.

## Coordination protocol
1. Orchestrator creates dependency-aware bounded task.
2. Specialist reads assigned source-of-truth and owned paths.
3. Interface/schema changes are proposed before implementation.
4. Work is isolated in branch/worktree where supported.
5. Specialist submits report and evidence.
6. Orchestrator integrates, builds/tests and performs visual review.
7. Failed work returns as a bounded repair task.
8. Accepted work is merged and checkpointed.

## Shared state
Maintain PROJECT_STATE.md, TASKS.md, DECISIONS.md/ADRs, REPORTS/, MANIFESTS/ and RUN_LOGS/. Logs must not contain secrets or unnecessarily large raw outputs.

## Definition of done
Required outputs exist; scope respected; validation ran; evidence is linked; risks/failures documented; orchestrator updates task and project state.