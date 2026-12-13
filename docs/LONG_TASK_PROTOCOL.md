# Long-Task Execution Protocol — AI-Native

## Objective

Run Nightfall as a persistent, resumable, GPT/Codex-led engineering effort. The AI should discover the path, not merely follow a fully prewritten sequence. It must continue making verified progress while runtime and approved budgets permit.

A chat prompt cannot guarantee infinite unattended execution. Actual autonomy depends on runtime limits, local permissions, tools, model availability, network access and budgets. Design for reliable continuation after interruption.

## Adaptive execution loop

1. Read project principles, current state, decisions and task queue.
2. Understand the intended outcome and non-negotiable constraints.
3. Inspect the actual project and environment; do not assume.
4. Identify the most valuable next problem, including missing research or tooling.
5. Decide whether to create specialist agents and whether parallel work is supported.
6. Research and compare approaches when the decision is consequential.
7. Run the smallest useful proof of concept before committing to costly or broad implementation.
8. Execute, validate and independently critique the result.
9. Improve or change approach if evidence is weak.
10. Persist artifacts, decisions, tests, logs and next actions.
11. Continue with the next valuable task while within runtime and budget limits.

The AI may add, remove, reorder or replace tasks. Keep the task queue useful, not sacred. Preserve traceability when changing direction.

## Durable state

Maintain PROJECT_STATE.md, TASKS.md, DECISIONS.md/ADRs, RUNBOOK.md, REPORTS/, RUN_LOGS/ and MANIFESTS/ as needed. Add new state artifacts only when they materially help recovery or coordination. Do not rely on chat history as the only memory.

## Task lifecycle

Use PLANNED, READY, RUNNING, VALIDATING, DONE and exception states such as BLOCKED, NEEDS_APPROVAL, FAILED_RETRYABLE and FAILED_FINAL. A task must have an objective, dependencies, permitted scope, budget, validation and recovery information. Task granularity is adaptive.

## Autonomy and approval

Proceed autonomously on reversible project-local research, design, code, tests, builds and approved generation within budgets.

Ask for approval before spending beyond explicit limits, purchases/subscriptions, system-wide installs or changes, private-data uploads, unclear licenses, destructive actions, public release, repository permission/security changes or irreversible/high-risk operations.

## Budgeting and checkpoints

After environment audit, set run duration, tool/model call limits, paid usage caps, concurrency, retries, batch size and disk reserve. If paid budget is not defined, do not initiate paid generation. Checkpoint before expensive operations, after meaningful milestones and before risky actions.

## Recovery and adaptation

Validate existing outputs before repeating expensive work. Retry transient errors within limits. If a method repeatedly fails, diagnose root cause and compare alternatives rather than retrying indefinitely. Resume from the last verified checkpoint.

## Quality-driven continuation

Do not equate activity with progress. Evaluate actual city quality, coherence, traversal, gameplay, performance, reproducibility and reduction in manual effort. Use independent critique for major outcomes. Create repair tasks when evidence fails.

## End-of-run report

Report run ID, branch/commit, verified progress, changed artifacts, tests/builds, visual/performance evidence, usage/cost if available, blockers/approvals, decisions changed and exact resume point.