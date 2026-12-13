# Long-Task Execution Protocol

## Objective
Run Nightfall as a long multi-stage GPT/Codex engineering task with minimal repeated user prompting. It must make measurable progress, persist state, resume after interruption and stop safely at defined gates.

A chat prompt cannot guarantee infinite unattended execution. Autonomy depends on the connected Codex runtime, local permissions, tools, model/runtime limits, network/API availability and user-configured budgets. Design for durable continuation, not an assumed immortal process.

## Execution loop
1. Read all governance documents.
2. Read PROJECT_STATE.md and TASKS.md.
3. Select highest-priority unblocked task.
4. Confirm task budget, time limit, retry limit and allowed tools.
5. Create run record and checkpoint.
6. Execute bounded task or delegate to specialists.
7. Run validation and collect evidence.
8. Update task status and project state.
9. Commit coherent validated work.
10. Continue while within run budget.
11. At gate, blocker, unsafe operation or budget limit, save state and stop with concise report.

## Required durable files
- PROJECT_STATE.md: phase, checkpoint, active task, blockers, next action.
- TASKS.md: prioritized task graph, dependencies, status, owner, acceptance.
- RUNBOOK.md: startup/resume instructions.
- DECISIONS.md: links to locked decisions and ADRs.
- RUN_LOGS/: concise append-only session records.
- REPORTS/: audit, build, QA and performance reports.

Never rely on chat history as the only memory of progress.

## Task lifecycle
PLANNED → READY → RUNNING → VALIDATING → DONE.
Exception states: BLOCKED, NEEDS_APPROVAL, FAILED_RETRYABLE, FAILED_FINAL.

Each task has stable ID, goal/context, dependencies, allowed paths/tools, time/model/API budget, retry policy, artifacts, validation commands, acceptance checklist and recovery procedure.

## Autonomy policy
Can proceed when permissions allow: read project files, inspect repo, edit project files, run non-destructive formatting/lint/tests/builds, generate assets with approved providers within budget, capture screenshots, write reports, retry transient failures within limits, and commit validated changes on a project branch.

Must stop for approval: purchases or spend beyond explicit budget; subscriptions/quota upgrades; installing software/drivers/plugins/system dependencies; destructive operations outside project or broad deletion; uploading private data to external providers; unclear licenses; public release/deployment; repository visibility/secrets/permissions/branch protection changes; material security/privacy/data-loss risk.

## Budgets and checkpoints
Set after environment audit: max wall-clock per run, model/tool calls, daily and milestone spend, concurrent agents, retries, generation batch size, disk reserve and stop conditions. Checkpoint after meaningful tasks, before expensive generation, after builds, after integration and before risky operations.

## Recovery
Preserve logs/intermediate artifacts. Do not repeat expensive generation blindly. Validate existing outputs before regenerating. Retry only transient errors with bounded backoff. After repeated failure mark blocked/failed and document cause/alternatives. Resume from last verified checkpoint. Never mark unverified work complete.

## Quality-driven continuation
Do not advance merely because files were generated. Acceptance criteria must pass. If visual quality fails, create focused repair tasks and preserve comparisons. Prefer fixing recipes/systems over manually patching many repeated outputs.

## End-of-run report
Include run ID, branch/commit, tasks/status, changed files/artifacts, tests/builds/results, visual/performance evidence, model/API usage/cost if known, blockers/approvals, risks, exact next task and resume instruction.