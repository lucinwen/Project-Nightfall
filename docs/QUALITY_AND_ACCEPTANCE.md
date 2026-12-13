# Quality and Acceptance

## Philosophy
Target premium open-world game presentation and systemic believability. This is not a claim of feature parity with commercial AAA games. Acceptance uses repeatable in-engine evidence, not adjectives or AI self-assessment.

## Visual benchmark protocol
For each benchmark camera lock position, rotation, focal length/FOV, exposure, time/weather, scalability and resolution. Required views:
1. City skyline / long-distance silhouette.
2. District aerial / block rhythm.
3. Main arterial street.
4. Dense commercial street at pedestrian height.
5. Elevated road / layered infrastructure.
6. Hero facade close-up.
7. Rooftop/service detail.
8. Rain/night material and lighting response.
9. Driving camera through representative junction.
10. Interior-to-exterior transition.

Compare composition, density, silhouette variety, facade logic, material response, lighting, signage, prop scale, visual clutter and repetition. Image metrics assist but do not replace expert review.

## City acceptance
- Road graph connected for intended routes.
- Blocks/parcels obey masterplan and zoning.
- Buildings have plausible footprints, entrances, height transitions and street interfaces.
- No large unintended empty areas on playable route.
- No obvious repeated facade stamps in hero views.
- Distant skyline supports depth and city scale.
- Pedestrian paths and vehicle routes are collision/navigation valid.
- Elevated roads/bridges/ramps meet clearance and slope constraints.
- Streaming boundaries do not cause visible pop-in or dead ends on demo route.

## Asset acceptance
Every production asset has stable ID/category, source/reference, generation provenance, license status, correct scale/orientation/pivot, valid mesh/normals, UV/material validation where applicable, appropriate collision, documented LOD/Nanite decision, naming/folder compliance, and in-engine preview approval.

## Gameplay acceptance
### On foot
Movement, camera and collision work; critical route has no stuck points; respawn/recovery works.

### Vehicles
Player can approach, enter, drive, brake, reverse, steer, exit and recover. Collision/camera are stable. Road widths, curbs, turning radii and junctions support vehicles. Traffic follows road graph and avoids persistent blocking. Vehicle/pedestrian interactions are tested.

### Mission
Mission starts, objectives update, interactions work, completion triggers, and restart/recovery works without soft-lock on critical path.

## Performance acceptance
Do not lock numerical FPS targets until target machine, engine version, resolution, scalability and representative scene are measured. Publish baseline and agreed target afterward.

Capture average/percentile frame times, GPU/CPU frame time, VRAM/system memory, draw calls/primitive counts, shader complexity, streaming hitch frequency/duration, load times and NPC/vehicle simulation cost. Include hardware, driver, engine version, resolution and quality settings.

## Release acceptance
Packaged Windows build launches from clean test location; player completes vertical-slice route; on-foot and driving controls work; no blocker/critical crash on acceptance path; evidence pack, known issues, controls and build hash are published; source commit/build artifact are traceable.