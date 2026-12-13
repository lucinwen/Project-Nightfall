# Production Roadmap

This roadmap is milestone- and evidence-driven. Calendar estimates are withheld until environment audit, tool validation and a first throughput experiment are complete.

## Phase 0 — Planning and environment audit
Outputs: approved governance docs; local hardware/software audit (OS, CPU, GPU/driver, RAM, storage, Unreal versions, Blender, Python, IDE/Codex, Git/LFS, plugins, API access/budgets); automation feasibility report; licensing policy; risk register.
Gate: no implementation is considered executable until local audit and automation proof are recorded.

## Phase 1 — Technical proof of production loop
Build a small representative test cell: one intersection, two connected street segments, several blocks, one hero building, one modular building family, storefront/road kit, street props, one car with enter/exit, fixed-camera benchmarks, and automated source-data → Blender/Unreal import → in-game capture.
Gate: reproducible build/capture; bounded unattended task can recover/resume.

## Phase 2 — City framework and macro layout
Define original city identity, district map, terrain/coastline if required, skyline silhouette, landmarks and road hierarchy. Generate block/parcel data. Validate walkability, driveability, block scale, turning radii, vertical circulation and sightlines. Build background massing and streaming boundaries.
Gate: coherent city from aerial, skyline, street and driving views.

## Phase 3 — High-density city production
Develop modular building families and parametric recipes. Produce hero landmarks. Populate facades, rooftops, storefronts, signs, utilities, street furniture and dressing. Create district-specific materials/lighting. Implement HLOD/streaming and profile density.
Gate: representative route has no unintended empty blocks, obvious repeated procedural patterns, broken facades or major traversal blockers; measured performance meets post-audit targets.

## Phase 4 — Traversal and vehicle systems
Third-person character/camera; car handling, enter/exit, camera, collision and recovery; road graph and basic AI traffic; pedestrian paths; motorcycle and vehicle variation; traffic signals and junction behavior.
Gate: continuous walk/drive route works end-to-end without critical collision/navigation defects.

## Phase 5 — Vertical-slice mission and world life
Mission start/objective/interactions/completion/restart; NPC presence; selected interior and exterior transition; audio, UI, lighting, weather/time-of-day; save/checkpoint as needed.
Gate: a new player completes the mission without developer intervention.

## Phase 6 — Optimization, polish and packaging
Performance/memory optimization, visual benchmark repair, streaming polish, Windows packaging, clean-location smoke test, known-issues list.
Gate: packaged demo launches, plays, drives and completes mission with documented performance.

## Phase 7 — Expansion
Expand districts/roads, building and prop diversity, vehicle types/traffic, interiors/NPC schedules/missions/world events. Scope separately after vertical-slice acceptance.

## Priority policy
1. City macro structure and high-density visual quality.
2. Repeatable building/asset production pipeline.
3. Traversable world and streaming/performance.
4. Vehicle system and connected road network.
5. NPCs, traffic, mission, interiors and world life.
6. Expansion content.

Playable traversal is included early. The city remains the top production priority.