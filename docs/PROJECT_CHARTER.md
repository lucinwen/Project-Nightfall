# Project Charter

## Vision
Build an original, large-scale, high-fidelity, playable open-world megacity using an AI-native production pipeline. The city is the primary product: coherent urban planning, recognizable districts, layered streets and infrastructure, strong near/mid/far composition, dense authored detail, and believable navigation. Gameplay belongs inside this world, not in a disconnected demo.

The benchmark is the perceived production quality and systemic ambition of premium open-world games such as Cyberpunk 2077 and Grand Theft Auto VI. These are quality references only. Nightfall must use original world design, characters, vehicles, story, code, and assets; it must not copy proprietary game content.

## Locked decisions
| Decision | Direction |
|---|---|
| Engine | Unreal Engine 5; exact version after local audit |
| First delivery | Playable vertical slice inside a larger city framework |
| Highest priority | Large-scale city modeling, spatial coherence, density, fidelity |
| Required gameplay | On-foot, cars, planned motorcycles, enter/exit, collision, traffic, exploration, interaction, mission |
| Project approach | Clean independent project |
| Production | GPT/Codex long-running, checkpointed orchestration |
| Planning home | This repository |

## Product principles
1. City first, but playable from the beginning. Every city milestone runs in-engine and supports traversal.
2. Coherence over raw asset count. A city requires road topology, block structure, building typologies, landmarks, sightlines, and district identity.
3. High fidelity is measured in-game, not by isolated DCC renders.
4. AI must operate tools, build, test, capture, compare, and repair through verified interfaces.
5. Automation must be resumable with durable state, logs, artifacts, and checkpoints.
6. Quality gates precede expansion. Prove a representative district and repeatable pipeline before scaling.
7. Clean start. Existing projects are references only unless a later decision approves integration.
8. No false completion claims. Completion requires evidence and reproducible acceptance checks.

## Scope
### In scope
- Original fictional megacity with distinct districts.
- Macro urban plan, road hierarchy, blocks, landmarks, vertical circulation, public spaces.
- Modular/procedural architecture plus hero assets.
- AI-assisted concept and 3D asset generation.
- Blender processing and validation.
- Unreal world streaming, PCG, lighting, materials, dressing, optimization.
- On-foot exploration, vehicles, enter/exit, collision, traffic, NPC presence, interaction, one mission loop.
- Windows playable build and evidence-based QA.
- Tool adapters, orchestration, state, agent policies, budget controls.

### Out of scope for first vertical slice
- Full commercial AAA content volume or feature parity.
- Exact recreation of copyrighted maps, characters, logos, vehicles, dialogue, UI, or proprietary assets.
- Multiplayer, online services, economy simulation, mod ecosystem unless separately approved.
- Unbounded autonomous operation without checkpoints, budget limits, or recovery.

## Definition of success
- Visually convincing coherent district embedded in a larger planned city.
- Connected blocks and readable road network with vertical variation.
- Distinctive hero buildings and dense supporting architecture/props.
- Stable on-foot and vehicle traversal.
- Vehicle enter/exit and basic traffic behavior.
- One complete mission.
- Reliable packaged Windows build.
- Measured performance profile on actual target PC.
- Reproducible AI pipeline from brief to asset/world integration and visual QA.
- Traceability: references, manifests, build logs, screenshots, tests, decisions.

## Risks and constraints
- AAA quality and scale require sustained iteration; no prompt guarantees parity.
- GPU, engine version, plugins, model/API availability, licensing, rate limits must be audited.
- AI geometry may require cleanup, retopology, UV/material correction and collision work.
- World scale stresses memory, rendering, streaming, navigation and throughput.
- Unreal automation varies by version and plugin; verify actual interfaces.
- External assets require usage-rights and provenance records.