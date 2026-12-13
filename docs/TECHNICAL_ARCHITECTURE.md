# Technical Architecture

## Architecture goals
Build a clean Unreal Engine 5 project with a data-driven city pipeline. Keep orchestration separate from runtime game code. The city must be reproducible from versioned source data and deterministic generation settings where possible.

## High-level system
1. Planning/orchestration: GPT/Codex reads charter, requirements, roadmap, task queue, agent contracts and state; selects bounded work, delegates, validates, updates state.
2. Reference/design: original concept references, district briefs, visual target sheets, city maps, style guide and camera benchmark set.
3. AI generation services: image/video/3D providers behind adapters; no provider hardwired into runtime.
4. DCC pipeline: Blender Python for procedural assembly, mesh cleanup, naming, UV/material checks, collision proxies, LOD preparation and export.
5. Asset registry: stable IDs, provenance, generation recipe, dimensions, scale, materials, collision, quality tier, target platform and validation state.
6. Unreal editor pipeline: import, metadata validation, PCG placement, Data Layers, World Partition, lighting, gameplay integration, capture and build.
7. QA: automated tests, editor/game captures, fixed-camera visual comparison, issue generation and profiling.

## Unreal capabilities to evaluate
Select exact UE version only after local audit. Candidate systems:
- World Partition and runtime grid streaming.
- One File Per Actor and Data Layers.
- PCG Framework for rule-based urban placement and dressing.
- Nanite for suitable static mesh density; validate material, deformation and platform limitations.
- Lumen for dynamic GI/reflections where target hardware and scene complexity allow.
- HLOD and streaming optimization.
- Chaos Vehicles as a starting point for player vehicles.
- Mass Entity/Mass Traffic or a custom lightweight road-graph traffic simulation after compatibility review.
- Enhanced Input, Gameplay Tags, StateTree/AI, Navigation and interaction framework as justified.
- Unreal Python/Editor scripting, Editor Utility Widgets, commandlets, C++ editor modules or verified MCP bridges.

Do not assume a third-party Unreal MCP exists or is compatible. Audit and test the actual automation route.

## City data model
Use source data independent of Unreal binary assets:
- District: ID, role, identity, palette, density, height profile and landmarks.
- Block: ID, district, polygon/footprint, access, zoning and target density.
- RoadSegment: ID, endpoints, width, direction, lane count, speed class, slope and tags.
- Intersection: ID, connected segments, turn rules, crossing and signal data.
- Parcel: ID, block, footprint, frontage, building role and constraints.
- BuildingRecipe: archetype, dimensions, floors, facade family, variation seed, material palette and entrance rules.
- AssetRecord: stable ID, source, provenance, license, generation recipe, file paths, scale, pivot, materials, collision, LOD, tier and validation state.
- SpawnRule: target zone, allowed categories, spacing, orientation, exclusions and seed.
- MissionNode: objective, prerequisites, trigger, interaction and completion condition.
- VehicleDefinition: class, dimensions, mass/tuning, wheel setup, camera and interaction rules.

Coordinate conventions, units, pivots, naming, folder policy and ID schema must be documented before production.

## City generation strategy
Use hybrid generation, not pure text-to-3D and not pure random PCG:
- Hand-authored macro plan and road topology.
- Procedural parcels/blocks under road and zoning constraints.
- Parametric building families for scalable architectural variation.
- Unique AI-assisted hero assets for landmarks and distinctive street elements.
- Modular kits for facades, floors, storefronts, roofs, balconies, bridges, barriers and street furniture.
- PCG for controlled placement of secondary assets and vegetation.
- Authored dressing passes for hero routes and key camera compositions.
- Background skyline with lower-cost geometry and HLOD.

AI-generated meshes are candidates, not automatically production-ready. They pass scale, topology, UV, material, collision, naming, provenance and visual QA before import.

## Asset pipeline
Brief → Reference Board → Concept/Views → Generate/Model → Blender Normalize → Validate → Register → Unreal Import → Place/Assemble → Capture → Review → Accept/Repair.

Every asset requires a manifest. Failed validation returns to the relevant stage.

## Runtime gameplay architecture
- Character: third-person movement, camera, interaction interface and animation state.
- Vehicle: vehicle pawn, possession handoff, enter/exit, camera switching, collision feedback and recovery.
- Traffic: road graph, lane/path followers, junction reservation or signal rules, simple avoidance and streaming lifecycle.
- Mission: data-driven objectives/triggers and restartable state machine.
- World: streamed cells, district data layers and stable spawn identifiers.

Gameplay must be tested in the streamed world used for visual QA.

## Performance architecture
Establish measured baseline after hardware audit. Profile GPU frame time, CPU game/render thread, memory/VRAM, draw calls, triangles, shader complexity, overdraw, streaming hitches, asset load time, NPC/vehicle costs and HLOD transitions. Do not promise fixed FPS before representative profiling.

## Repository boundaries
This repository stores plans, source scripts, manifests, prompts, agent contracts, tests, documentation and lightweight config. Unreal binary assets may use Git LFS or approved artifact storage after strategy decision. Never commit API keys, credentials, local private absolute paths, generated caches, DerivedDataCache, Saved, Intermediate or large untracked binaries. Proposed Unreal project directory: Game/.