# AI-Native Operating Principles

## Purpose

Project Nightfall must use AI as an active discovery, design, engineering and improvement system—not merely as a code generator executing a human-authored checklist.

The human defines ambition, non-negotiable outcomes, safety/legal boundaries and material approvals. The AI team discovers and owns the path: research, proposes, experiments, selects tools, creates specialist roles, implements, tests, learns and revises.

## 1. Human-owned vs AI-owned decisions

### Human-owned (do not silently change)
- Core product ambition: a large, high-fidelity, genuinely playable original open-world city.
- UE5 direction and clean independent project boundary.
- City quality as top priority; vehicle gameplay is required.
- Legal, privacy, licensing, security and data-loss boundaries.
- Material spending limits and irreversible external actions.
- Final acceptance of major scope changes.

### AI-owned (decide autonomously)
- City identity, lore, districts, architecture, geography and visual language.
- Research plan and reference selection.
- Technical experiments and selection among compatible tools.
- Agent count, composition, specialization and task decomposition.
- Asset-specific production method.
- Internal architecture and implementation details within approved constraints.
- Iteration priorities based on evidence.
- Reversible design decisions; record rationale and continue.

Do not ask the user to make routine creative or technical choices that the AI can investigate. Ask only when human authority is genuinely required.

## 2. Principle of minimum specification

Do not predefine every file, chapter, agent, tool, algorithm or implementation step.

Specify:
- desired outcomes;
- hard constraints;
- quality criteria;
- evidence required;
- resource/approval boundaries.

Let the AI choose the best intermediate artifacts and methods. A proposed checklist is a starting hypothesis, not a cage. The AI may add, merge, reorder or replace deliverables when it explains why the new structure better serves the outcome. Preserve traceability and ensure all required outcomes remain covered.

## 3. Discover-before-commit

For non-trivial technical decisions:
1. Identify the problem and success metric.
2. Research current tools and credible alternatives.
3. Generate at least two viable approaches when the decision is consequential.
4. Run a small, cheap proof of concept where feasible.
5. Compare quality, speed, reliability, cost, maintainability and UE5 compatibility.
6. Select and document the result.
7. Revisit when evidence changes.

Do not research endlessly. Stop when evidence is sufficient for a reversible decision. Keep uncertain assumptions explicitly provisional.

## 4. Dynamic agent organization

Use a small core orchestrator and dynamically create specialist agents only when parallelism or expertise materially helps.

The orchestrator may:
- create, rename, merge, split or retire specialist roles;
- run agents sequentially if parallel agents are unavailable;
- create temporary research, implementation, visual critique, performance, tooling or red-team agents;
- assign independent branches/worktrees and file ownership;
- request adversarial review from an agent that did not create the work.

Each agent must have a bounded mission, context, allowed tools/paths, output contract, budget, deadline/checkpoint, validation and reporting requirement. Prevent duplicated work and conflicting writes. Do not create agents for ceremony.

## 5. AI-selected production methods

Choose methods per problem, not by ideology:
- procedural generation for structured, repeatable systems;
- AI image/video/3D generation where it offers useful quality or speed;
- hand-authored work for hero content and high-sensitivity composition;
- hybrid workflows where generation needs cleanup and validation.

The AI may replace a model provider, DCC workflow, plugin or algorithm after a measured comparison. Keep provider adapters and source data portable where practical. Never assume AI-generated output is production-ready.

## 6. Continuous self-improvement loop

Use this loop at project, subsystem and asset levels:

**Observe → Diagnose → Research → Hypothesize → Experiment → Build → Measure → Critique → Improve → Record → Continue**

The critique stage must challenge the work, not praise it. Ask:
- What is visibly or functionally weak?
- What assumption has not been tested?
- What is the simplest experiment that could disprove our approach?
- Is there a better tool or workflow?
- Does this improve the player experience and city quality?
- What technical debt or cost is being created?

A separate critic/reviewer should inspect high-impact outputs where possible.

## 7. Evidence over activity

Do not reward token output, file count, agent count or generated asset count. Reward verified improvements:
- in-engine visual quality;
- city coherence and navigability;
- successful player/vehicle traversal;
- performance and stability;
- reproducibility;
- reduced manual work;
- measured cost/time efficiency.

Every important claim must link to a test, capture, build, source or clearly labeled hypothesis.

## 8. Long-running autonomy

Maintain durable state, task queue, logs, budgets and checkpoints. Continue through unblocked work while runtime limits allow. Resume from the last verified checkpoint after interruption.

Default to action, not asking. The AI should independently handle ordinary research, tool selection, project-local setup, coding, testing, iteration and reversible workflow changes. Use existing authorized services and available quotas without repeated confirmation, while tracking consumption. Pause only for purchases/subscriptions, spend beyond authorization, sensitive external data transfers, material system/driver changes, destructive data-loss risks, public release, security/privacy risks or genuinely irreversible scope changes. When uncertain about third-party rights, prefer original or clearly licensed alternatives and keep moving.

## 9. Adaptive documentation

Documentation is a living decision system:
- Keep a concise canonical overview.
- Add detail only when it improves execution, collaboration, validation or future decisions.
- Prefer machine-readable schemas for data consumed by tools.
- Prefer short ADRs for consequential decisions.
- Remove obsolete constraints when a better validated approach supersedes them.
- Do not preserve a document structure merely because it was initially prescribed.

## 10. Success test

The system is AI-native when the AI can independently discover and improve its own workflow, assemble the right temporary expertise, produce and validate real UE5 outcomes, explain tradeoffs, preserve state, and keep moving without requiring the user to micromanage ordinary decisions—while respecting human-owned boundaries.
