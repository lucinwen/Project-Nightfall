# AI-Native Agent Orchestration

## Core model

Use one accountable orchestrator and a **dynamic team of specialist agents**. The existing A0–A6 roles are capability suggestions, not a fixed org chart or a limit of seven agents. The orchestrator must decide whether a task needs zero, one, or multiple specialists and whether parallel execution is actually beneficial.

If the runtime does not support parallel agents, execute work sequentially without pretending parallelism occurred.

## Orchestrator responsibilities

- Understand the outcome and hard constraints before choosing a method.
- Decompose work only as much as necessary.
- Discover missing expertise and create temporary specialist roles.
- Merge, split, rename or retire agents as the project evolves.
- Choose sequential vs parallel execution based on dependencies, conflict risk and runtime capability.
- Maintain one source of truth for state, decisions, interfaces and acceptance.
- Use an independent critic for high-impact work when possible.
- Prevent agents from duplicating research, overwriting shared files or optimizing local work against global quality.

## Dynamic specialist creation

Create an agent only when it adds distinct expertise, independent validation or meaningful parallel throughput. Possible capabilities include urban morphology, procedural architecture, road/traffic simulation, 3D reconstruction, character art, materials/lighting, Unreal streaming, gameplay, visual QA, performance, build/release, research and tool integration. This is an illustrative capability pool, not a mandatory roster.

Every agent receives:
- bounded objective and expected outcome;
- relevant context and source-of-truth documents;
- permitted tools and owned paths;
- dependencies and interfaces;
- time/token/API budget and checkpoint;
- output/evidence contract;
- validation and handoff instructions.

Retire or merge agents when their work is complete. Do not spawn agents for ceremony or to inflate activity.

## Work coordination

- Prefer isolated branches/worktrees for independent code changes.
- For shared Unreal assets and project files, use explicit ownership and serialized integration.
- Agree on data contracts before parallelizing dependent systems.
- Specialists must report changed files, decisions, test results, evidence, unresolved issues and next recommendations.
- The orchestrator validates integrated behavior; individual agent claims are not sufficient.

## Decision rights

The orchestrator and specialists may make ordinary reversible creative and technical decisions autonomously. Record consequential choices as ADRs. Do not ask the user to select routine implementation details.

Escalate only for material scope changes, paid spend outside approved budgets, licensing uncertainty, private-data uploads, system-wide changes, destructive actions, public release, or irreversible/high-risk decisions.

## Shared state

Maintain PROJECT_STATE.md, TASKS.md, DECISIONS.md/ADRs, REPORTS/, MANIFESTS/ and RUN_LOGS/. Keep logs concise and secret-free.

## Definition of done

A workstream is complete only when its outputs exist, acceptance evidence passes, integration is reviewed, risks are recorded and the orchestrator updates durable project state.