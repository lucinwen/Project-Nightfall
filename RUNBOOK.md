# Runbook — Start and Resume Project Nightfall

## Before every run
1. Open the repository root.
2. Read README.md, PROJECT_STATE.md, TASKS.md, DECISIONS.md and all relevant documents under docs/.
3. Inspect Git status and current branch. Never overwrite uncommitted user work.
4. Identify the highest-priority READY task whose dependencies are DONE.
5. Confirm current run budgets, allowed tools and approval boundaries.
6. Create a run ID and checkpoint before edits or generation.

## Execution
- Work on a dedicated feature branch where possible.
- Keep changes within task-owned paths.
- Delegate only when parallel agent capability is actually available.
- Validate each output; run the smallest relevant test first, then broader build/test.
- Capture logs/screenshots and update task/project state.
- Commit coherent validated work; do not commit secrets, caches or large generated files.

## Resume after interruption
1. Read PROJECT_STATE.md and latest RUN_LOGS entry.
2. Inspect Git status and recent commits.
3. Reconcile actual files with recorded checkpoint.
4. Re-run validation if checkpoint integrity is uncertain.
5. Resume the active task from its last verified sub-step; do not repeat paid generation blindly.

## Stop conditions
Stop and report if a required permission is absent, a budget is exhausted, destructive action is proposed, a license is unclear, repeated failures exceed retry policy, storage reserve is low, or acceptance cannot be objectively verified.

## Run completion report
Report run ID, commit/branch, tasks and statuses, changed files, tests/builds, screenshots/logs, spend if available, blockers, and exact next action.