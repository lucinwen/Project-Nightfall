# AI STUDIO CORE — Autonomous Development Control Plane

## Purpose

AI STUDIO CORE is Project Nightfall's autonomous development control plane. It does not directly model buildings, author missions or place city props. It coordinates the intelligence and execution system that performs those jobs.

Its purpose is to make the development team more capable over time: understand the goal, discover missing expertise and tools, plan work, execute through agents, evaluate results, preserve knowledge, improve reusable workflows and resume after interruption.

**North star:** the human sets the ambition and hard boundaries; AI discovers and improves the path.

## What it owns

- Project understanding and durable working context.
- Adaptive planning and task prioritization.
- Dynamic specialist-agent creation, delegation and retirement.
- Tool and capability discovery.
- Skill/workflow capture, testing, versioning and reuse.
- Independent critique and evidence-based evaluation.
- Memory, decisions, provenance and project state.
- Run orchestration, checkpoints, retries and recovery.
- Budget, permission and approval enforcement.
- Observability: what ran, what changed, what worked, what failed and why.

It is a coordinator and learning system, not another fixed specialist agent.

## What it does not own

- Directly creating game content as its primary responsibility.
- Replacing Unreal Engine, Blender, Codex or model providers.
- Unlimited self-replication or unrestricted machine control.
- Bypassing user approvals, spending limits, licensing, security or privacy constraints.
- Treating generated files or agent claims as proof of quality.

## Design principles

1. **Discover before building infrastructure.** Audit Codex's native capabilities and connected tools first. Reuse what already works; build custom orchestration only for demonstrated gaps.
2. **Thin control plane, powerful tools.** Keep the core small. Delegate specialized work to capable existing tools and agents.
3. **Adaptive, not hardcoded.** Agent roles, task decomposition, tools and workflows are discovered per objective.
4. **Outcome-oriented.** Optimize verified city quality, playable behavior, reliability and reduced manual effort—not agent count, token volume or task throughput alone.
5. **Durable state.** Every meaningful run can resume from a verified checkpoint.
6. **Evidence-led learning.** Only validated results become reusable knowledge or skills.
7. **Action-first autonomy.** Proceed independently on normal project work and use already available tools/quotas. Escalate only for purchases or spend beyond authorization, sensitive data transfers, risky system-level changes, destructive data-loss operations, public release, security/privacy risks or irreversible decisions. If a license is unclear, choose an original or clearly licensed alternative and continue.
8. **Reversible experimentation.** Try new approaches in isolated branches/worktrees or sandboxes; promote only after tests and review.
9. **Transparent operation.** Record decisions, tool calls at useful granularity, artifacts, costs where measurable, failures and provenance.
10. **Graceful degradation.** If parallel agents, an API, a model or an automation bridge is unavailable, adapt and continue sequentially where possible.

## Core capability model

The implementation may use a single Codex process, multiple agents, external orchestration, or a hybrid. Select after a local capability audit and proof of concept.

### 1. Project intelligence
Builds a concise, current understanding of goals, constraints, repository structure, current phase, dependencies, decisions, open risks and recent outcomes. It should retrieve only relevant context rather than repeatedly loading the entire repository.

### 2. Adaptive planner
Turns outcomes into a dependency-aware plan. It can add, split, merge, reprioritize or retire tasks as evidence changes. It distinguishes assumptions, hypotheses, decisions and verified facts.

### 3. Agent capability manager
Discovers which specialist capabilities are needed. Creates bounded temporary roles with explicit context, tools, outputs, budgets and acceptance tests. Detects duplicated work and retires agents when finished. Parallelism is used only when supported and safe.

### 4. Tool and capability registry
Discovers available tools and their actual contracts. Records purpose, schema, permissions, cost, reliability, data handling and known limitations. Runs a safe smoke test before relying on a new integration. Never assumes an MCP, plugin, Unreal bridge or model API exists.

### 5. Skill and workflow evolution
When a repeated task is solved well, proposes a reusable skill/workflow containing:
- problem and when to use it;
- prerequisites and supported versions;
- inputs/outputs;
- procedure and tool dependencies;
- validation and failure recovery;
- examples and provenance.

New or modified skills are tested in a sandbox against representative cases. The system may draft and test improvements autonomously, but promotion into trusted/shared skills requires review and regression tests. Never allow a generated skill to silently weaken security or approval rules.

### 6. Evaluation and critic system
Selects an evaluator appropriate to the outcome: code tests, Unreal automation, asset validators, visual comparison, gameplay tests, performance profiling or independent expert critique. Evaluators should be independent of the agent that produced the work when practical.

### 7. Memory and knowledge
Stores durable project facts, decisions, tested recipes, failures, constraints, provenance and unresolved questions. Distinguishes canonical facts, accepted decisions, hypotheses, temporary run context, failed experiments and deprecated methods.

Memory must be searchable, source-linked and updateable. Do not convert an unverified guess into canonical project knowledge.

### 8. Run controller
Executes bounded work loops with checkpoints, retry policies, time/tool/model/API budgets and resumable state. It continues while the runtime allows and stops safely at gates.

### 9. Safety and approval gate
Enforces allowed paths, tool permissions, spending caps, licensing, privacy and destructive-action rules. A specialist agent cannot grant itself broader permissions.

### 10. Observability and learning analytics
Tracks useful signals: task success rate, rework, failure causes, build/test reliability, visual quality changes, runtime performance, tool/API cost, elapsed time and human interventions. Use these signals to improve planning and workflows, not as simplistic agent leaderboards.

## Canonical data objects

Keep these concepts portable and simple; choose JSON, YAML, SQLite or another store only after a proof of concept:
- ProjectContext
- Goal
- Task
- AgentRun
- Capability
- Tool
- Skill
- Experiment
- Evaluation
- Artifact
- Decision
- Checkpoint
- Budget
- Approval
- RunEvent

Each object should have a stable ID, timestamps, provenance and version where appropriate. Avoid building a complex database before retrieval and recovery needs are demonstrated.

## Execution lifecycle

A typical autonomous cycle:

1. Observe current project state and latest evidence.
2. Identify the highest-value outcome or blocker.
3. Decide whether research, experimentation or implementation is needed.
4. Discover tools and expertise.
5. Form a plan and assign bounded work.
6. Execute in isolated scopes where possible.
7. Validate with outcome-appropriate evaluators.
8. Critique failures and compare alternatives.
9. Update project memory, decisions, skills and task graph.
10. Checkpoint and continue or stop at a genuine gate.

This is a default mental model, not a rigid workflow. The orchestrator may use a simpler path for simple tasks.

## Initial implementation strategy

Do not build a large autonomous-agent platform up front. First:
1. Audit Codex's built-in task, agent, tool, memory and resume capabilities.
2. Identify what is already available and reliable.
3. Implement the smallest control-plane layer needed for missing capabilities.
4. Prove one real loop: a task is planned, delegated (if supported), executed, tested, critiqued, checkpointed and resumed.
5. Only then add more sophisticated memory, skill evolution, scheduling or analytics.

## Acceptance

AI STUDIO CORE is useful when it can demonstrate:
- It understands the repository and current project state.
- It selects an appropriate next task without user micromanagement.
- It discovers and uses available tools based on actual schemas.
- It creates/uses specialist agents only when they add value.
- It produces verified artifacts and tests, not just plans.
- It detects weak results and creates repair work.
- It resumes from a checkpoint without repeating completed or paid work.
- It proposes reusable skills from successful repeated workflows.
- It respects approvals, budgets and project boundaries.
- It reduces repeated human prompting and manual coordination over successive runs.

## Non-goals and anti-patterns

- Building an elaborate framework before testing native Codex capabilities.
- Creating many agents with overlapping roles.
- Treating a generated skill as trusted just because it was generated.
- Allowing the system to rewrite its own safety policy.
- Endless research without a decision or experiment.
- Infinite retry loops or paid generation without a cap.
- Measuring success by number of files, agents or tokens.
- Claiming long-running autonomy without a demonstrated resume test.
