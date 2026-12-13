# Decision Log

## D-001 — Independent clean project
- Status: Accepted
- Decision: Project Nightfall is a clean independent project. Existing personal projects may be studied as references but are not dependencies and must not be modified.
- Rationale: Keep project boundaries clear and avoid inheriting unverified architecture.

## D-002 — Unreal Engine 5
- Status: Accepted
- Decision: UE5 is the game engine. Exact minor version is selected after local audit.
- Rationale: Target large-scale real-time 3D world and playable game.

## D-003 — City-first priority
- Status: Accepted
- Decision: Large-scale city modeling, coherence, density and in-engine visual fidelity are the highest priority.
- Rationale: The city is the core differentiator and primary benchmark.

## D-004 — Playable vertical slice
- Status: Accepted
- Decision: First major delivery is a playable vertical slice embedded in a larger city framework, including on-foot traversal, car driving/enter-exit, traffic prototype and mission.
- Rationale: Prove both world quality and real gameplay.

## D-005 — Premium games as quality references only
- Status: Accepted
- Decision: Cyberpunk 2077 and GTA VI are quality benchmarks; Nightfall content must be original or properly licensed.
- Rationale: Avoid copying protected content while pursuing comparable craft and presentation.

## D-006 — Checkpointed long-task autonomy
- Status: Accepted
- Decision: GPT/Codex should execute a durable, resumable task queue with specialist workstreams, budgets, logs, tests and checkpoints. Unbounded infinite execution is not assumed.
- Rationale: Reliable long-running work needs state persistence, recovery and safe stop conditions.

## D-007 — Repository as planning source of truth
- Status: Accepted
- Decision: This repository stores canonical plans, decisions, task queue, agent contracts, execution protocol, reports and later project source.
- Rationale: Do not leave critical requirements only in chat history.

## D-008 — AI STUDIO CORE as adaptive control plane
- Status: Accepted
- Decision: Build AI STUDIO CORE as a thin, adaptive control plane that improves how GPT/Codex plans, discovers tools, delegates specialist work, evaluates outcomes, preserves knowledge and resumes tasks. Audit native Codex capabilities first and implement only demonstrated gaps.
- Rationale: Avoid duplicating existing platform capabilities or overengineering a rigid agent framework. Optimize for verified progress, not agent count or infrastructure volume.
