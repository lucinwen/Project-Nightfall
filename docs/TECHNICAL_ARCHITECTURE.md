# Technical Architecture — Adaptive Design

## Architecture philosophy

This document defines constraints and candidate capabilities, not a frozen implementation blueprint. GPT/Codex must research, prototype and select the most effective architecture for the actual local environment and project needs. It may replace tools, schemas, algorithms, providers or subsystems when evidence supports the change. Record consequential decisions and migration paths.

The only fixed technical direction is Unreal Engine 5 as the game engine and a clean independent project. Exact versions, plugins, automation interfaces and implementation patterns remain open until verified.

## Outcome-driven system boundaries

The system must support:
- large coherent city planning and generation;
- high-quality original assets and repeatable asset production;
- efficient Unreal import, world construction, streaming and rendering;
- on-foot and vehicle gameplay;
- traffic, NPCs, interactions and mission logic;
- automated build, test, capture, visual critique and repair;
- durable task state, recovery and provenance.

The orchestrator may discover a better decomposition than the one suggested here.

## Candidate capability areas

Evaluate only when useful:
- Unreal World Partition, Data Layers, One File Per Actor, PCG, HLOD.
- Nanite, Lumen and virtual texturing where scene and platform tests support them.
- Chaos Vehicles, Mass Entity/Mass Traffic or custom traffic simulation.
- Enhanced Input, Gameplay Tags, StateTree, navigation and gameplay framework.
- Unreal Python/editor scripting, Editor Utility, commandlets, C++ editor modules or verified MCP/automation bridges.
- Blender Python, Geometry Nodes, procedural modeling and other suitable DCC tools.
- Image, video, 3D and multimodal models through interchangeable provider adapters.
- External reference datasets and mapping/urban-analysis tools where licensing and terms allow.

This is not a required shopping list. Do not install every candidate. Verify compatibility, cost and actual benefit through small experiments.

## AI-discoverable production architecture

A possible flow is:

Observe goal/context → Research options → Generate hypotheses → Select cheap proof → Execute → Validate → Register result → Integrate → Capture evidence → Critique → Improve.

AI may reorder, combine or replace stages. Maintain reproducibility and provenance for generated assets and source data.

## Data and interface design

Use machine-readable source data where it materially improves iteration, generation or validation. AI may evolve schemas as understanding improves. Avoid premature over-modeling. Define stable identifiers, units, coordinate conventions and migration/version rules only when the data begins to be consumed by multiple tools or subsystems.

Candidate entities include districts, blocks, parcels, roads, intersections, buildings, asset records, spawn rules, vehicles and mission nodes. This list is illustrative, not exhaustive.

## Asset production

Choose per asset and per problem among procedural, AI-generated, manually authored, kit-based or hybrid approaches. AI-generated meshes are not automatically production-ready. Apply appropriate checks for scale, topology, UVs, materials, collision, naming, provenance, performance and visual quality. The validation depth should match asset importance and player exposure.

## Runtime and world architecture

The AI team should choose a suitable architecture for streamed city cells, player character, vehicle possession/enter-exit, road-based traffic, NPC activity, interaction and mission state. Keep gameplay functional in the same streamed world used for visual review.

## Performance and tool selection

Measure on the actual target machine. Do not lock numerical targets or select expensive systems based only on reputation. Compare quality, frame time, memory, streaming, development effort, reliability, cost and maintainability. Revisit choices when measurements contradict assumptions.

## Repository boundaries

This repository is the canonical planning and governance home. The UE project location and binary asset storage strategy are selected after local audit. Keep secrets, credentials, machine caches and unnecessary generated binaries out of Git. Prefer portable source data, scripts, manifests and reproducible recipes.