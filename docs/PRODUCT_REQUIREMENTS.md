# Product Requirements

## Player promise
The player enters a dense original futuristic city, moves through streets and interiors, enters a vehicle, drives a believable road network, encounters urban life, and completes a short mission without leaving the world.

The first vertical slice is not the entire megacity. It is a polished playable representative slice that proves the city architecture and production pipeline can scale.

## Experience pillars
### A. A city that feels large
- A larger city plan exists from the start, even when only a subset is fully detailed.
- District boundaries, arterial/secondary roads, alleys, plazas, landmarks, transit corridors and skyline silhouettes are intentional.
- Sightlines reveal depth and destinations.
- Convincing continuation beyond the playable boundary uses controlled background geometry and skyline composition.

### B. High-density authored architecture
- Mix unique hero buildings, configurable modular families, procedural infill and optimized distant structures.
- Avoid copy-paste repetition through variation in silhouette, facade rhythm, materials, signage, rooftop equipment and wear.
- Ground-level storefronts and street interfaces receive more detail than inaccessible upper floors.
- Every building has role, footprint, height range, facade family, entrance policy and performance tier.

### C. Believable infrastructure
- Connected drivable road graph with lane direction, width, junctions, sidewalks, crossings, parking/loading and service access.
- Layered infrastructure where justified: elevated roads, pedestrian bridges, transit structures, ramps, stairs and selected underpasses.
- Road/building placement respects clearance, slope, collision and vehicle turning radii.

### D. Playable systems
- Third-person on-foot movement, camera, collision and interaction.
- Vehicle possession, enter/exit, driving camera, acceleration, braking, steering, reverse, handbrake, collision and recovery.
- Cars required for first driving milestone; motorcycles planned before final vertical-slice acceptance unless re-scoped.
- Basic AI traffic follows a validated road graph, handles intersections at prototype level and avoids persistent blocking.
- NPCs provide ambient life and mission interaction; do not claim full systemic simulation.

### E. Mission proving the world
Working title: The First Signal (placeholder original IP).
- Player starts at a safe interior or apartment entrance.
- Receives a message/objective.
- Travels on foot or by vehicle to a destination.
- Interacts with an NPC, terminal or object.
- Completes an objective and receives a completion state.
- Mission can restart and does not depend on inaccessible content.

## World scale strategy
Do not promise arbitrary square kilometers before performance and content throughput are measured. Use three nested scales:
1. City framework: district map, arterial network, landmarks, skyline, transit and terrain logic.
2. Playable urban footprint: connected blocks, drivable roads, sidewalks, public spaces and selected interiors.
3. High-detail focus zone: mission route, hero intersections, storefronts, hero building and vehicle interaction locations.

The city framework can be larger than the fully playable zone. Boundaries and transitions must be deliberate.

## Quality tiers
- Tier A — Hero: landmarks, mission spaces, key intersections, close-up vehicles/interactables; custom geometry/materials and detailed collision.
- Tier B — Street-ready: modular buildings and props seen during normal traversal; controlled variation and optimized materials/collision.
- Tier C — Background: skyline and distant city massing; strong silhouette, simplified geometry and HLOD/impostor strategy.

## Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Original city masterplan and district/block/road data | P0 |
| FR-002 | Procedural/modular building placement driven by authored rules | P0 |
| FR-003 | Hero building and street-level high-detail asset pipeline | P0 |
| FR-004 | Unreal world streaming and stable traversal | P0 |
| FR-005 | Third-person on-foot traversal | P1 |
| FR-006 | Drivable car with enter/exit | P1 |
| FR-007 | Connected road graph and traffic prototype | P1 |
| FR-008 | One complete mission loop | P1 |
| FR-009 | Motorcycle vehicle class | P2 |
| FR-010 | Ambient NPC system and basic interactions | P2 |
| FR-011 | Weather/time-of-day variation | P2 |
| FR-012 | Additional districts and expanded city content | P2 |

## Non-functional requirements
- Deterministic asset IDs and manifests.
- Reproducible generation settings and prompts.
- Versioned source files and generated outputs.
- No secrets in Git; use environment variables or local secret stores.
- Third-party assets have documented usage rights and provenance.
- Automated smoke tests for project open/build/package where supported.
- Performance targets set after hardware audit and baseline profile.
- No unreviewed destructive operations on project or user data.

## Acceptance evidence
Each accepted milestone includes source commit, engine/plugin versions, fixed-camera screenshots, traversal/driving capture, test report, known issues, asset manifest/provenance, and performance capture on named hardware.