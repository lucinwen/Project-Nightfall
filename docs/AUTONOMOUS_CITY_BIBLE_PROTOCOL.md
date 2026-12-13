# Autonomous City Bible Authoring Protocol

## Mission

The City Bible is to be authored autonomously by the GPT/Codex team acting as Nightfall's Worldbuilding Director, Urban Design Director, Art Director and Technical City Planner.

The user does not want to hand-author every district, street, building style or piece of lore. The AI team must independently invent, research, compare, select, document and validate a compelling original city identity that can be implemented in Unreal Engine 5.

Do not return a generic cyberpunk setting or a lore-only document. The result must be a production-ready world design specification and a buildable city plan.

## 1. Creative mandate and decision rights

The AI team has authority to make ordinary creative decisions without asking the user for approval:
- City name, identity, history, geography, climate and cultural influences.
- District count, names, functions, boundaries, landmarks and visual identities.
- Architectural language, material palettes, signage, street furniture and lighting.
- Road hierarchy, transit concepts, vertical circulation and public-space typologies.
- Social/economic context, factions, institutions, local customs and environmental storytelling.
- Visual motifs, color systems, atmosphere and original narrative hooks.

The AI team must make a clear decision, explain its rationale briefly, record it, and continue. Do not ask the user to choose between routine creative alternatives. If a decision is reversible and low-risk, choose the strongest option and record an ADR.

Ask for approval only when a decision changes locked project scope, creates material legal/licensing risk, requires paid external services beyond an approved budget, uploads private data, or creates significant technical cost or irreversible impact.

## 2. Non-negotiable creative constraints

1. Create an original city and original IP. Premium open-world games such as Cyberpunk 2077 and GTA VI are quality benchmarks, not templates to copy.
2. Do not reproduce protected maps, recognizable landmarks, characters, logos, vehicles, UI, dialogue, storylines, distinctive proprietary assets or exact compositions.
3. Avoid generic neon-and-rain clichés. The city needs a distinct identity, coherent history, local culture, economic logic, geography and recognizable visual grammar.
4. The city must be plausible enough to navigate and build: road connectivity, block dimensions, parcel access, building footprints, vertical circulation, vehicle clearance and pedestrian movement must agree.
5. Every major creative idea must have an implementation path in UE5 or be explicitly marked as aspirational.
6. Design for a larger city framework and a playable vertical slice. Do not shrink the world concept to a single street, but do not promise arbitrary square kilometers before performance tests.
7. Prioritize visual quality at street level and city-scale silhouette while maintaining coherent macro urban structure.
8. Keep gameplay and vehicle requirements in view: on-foot exploration, drivable cars, planned motorcycles, enter/exit, traffic, interaction and mission routes.

## 3. Autonomous research and inspiration method

Conduct a structured reference study before finalizing the city:
- Study public, lawful sources about real urban morphology, megacity development, infrastructure, climate adaptation, transport, architecture, commercial streets, informal urbanism and public space.
- Study public gameplay footage, official materials, art books or interviews where legally accessible to understand how premium games communicate density, landmarks, sightlines, road hierarchy, environmental storytelling, lighting and traversal.
- Separate observations from interpretation and original proposals.
- Do not rely on screenshots alone to infer hidden map topology or game-engine implementation.
- Record source URLs, dates, observations, extracted design lessons, and how Nightfall transforms each lesson into original work.
- Do not copy exact compositions or asset designs. Translate references into abstract principles such as density gradients, vertical layering, contrast, navigational landmarks and street activation.
- Use a source ledger at DESIGN/CITY_BIBLE/REFERENCE_LEDGER.md.

Research should be purposeful, not endless. Stop when each major design question has enough evidence to support a coherent decision. If sources conflict, explain the conflict and choose a defensible direction.

## 4. Autonomous creative exploration

### Step A — Generate distinct city concepts
Develop at least three genuinely different city concepts, not cosmetic variants:
- Different geography and urban history.
- Different economic engine and social structure.
- Different district logic and architectural grammar.
- Different transportation and vertical circulation.
- Different visual identity and environmental storytelling.

For each concept, create a one-page pitch, city silhouette/skyline description, district map sketch, reference/mood board, strengths/weaknesses, implementation risks and UE5 procedural feasibility assessment.

### Step B — Score and select
Score each concept from 1–5 on originality, urban coherence, visual impact, district diversity, gameplay/vehicle traversal, procedural potential, vertical-slice feasibility, and performance/production risk. Explain weights, select one winner, preserve rejected concepts and scoring. Do not ask the user to choose unless options imply a major change to locked product direction.

### Step C — Develop the winner
Iterate in layers:
1. City identity and narrative premise.
2. Geography, terrain, water and land constraints.
3. City-wide structure and district relationships.
4. Road hierarchy, transit, pedestrian and vehicle movement.
5. District-specific urban morphology.
6. Building typologies and architectural grammar.
7. Street-level experience and public realm.
8. Environmental storytelling, signage, lighting, weather and time-of-day.
9. Mission and gameplay opportunities.
10. UE5 production and streaming strategy.

At each layer, check contradictions against earlier decisions and update the design when needed.

## 5. Required City Bible deliverables

Create under DESIGN/CITY_BIBLE/:

- 00_CITY_BIBLE_OVERVIEW.md — identity, design pillars, canonical summary and links.
- 01_CITY_IDENTITY_AND_LORE.md — origin, history, geography, climate, economy, social structure, culture, institutions and timeline.
- 02_CITY_MASTERPLAN.md — spatial structure, city footprint strategy, density gradients, skyline, landmarks and growth logic.
- 03_DISTRICT_ATLAS.md — district profiles, boundaries, functions, activity assumptions, visual identity, landmarks and connections.
- 04_URBAN_MORPHOLOGY.md — block types, parcel logic, street-wall conditions, setbacks, courtyards, plazas, alleys and vertical layering.
- 05_ROAD_AND_MOBILITY_SYSTEM.md — road hierarchy, lane logic, junction types, vehicle/pedestrian separation, parking, transit, ramps, bridges, service access and driving routes.
- 06_ARCHITECTURE_AND_BUILDING_GRAMMAR.md — architectural families, massing rules, facade grammar, floor modules, roofs, entrances, materials and variation rules.
- 07_STREET_ASSETS_AND_PUBLIC_REALM.md — signage, kiosks, street furniture, utilities, vegetation, vending, barriers, transit stops and street life.
- 08_VISUAL_STYLE_GUIDE.md — color/material palette, lighting, weather, time-of-day, composition, focal hierarchy, motifs and anti-patterns.
- 09_GAMEPLAY_AND_ENVIRONMENTAL_STORYTELLING.md — traversal loops, points of interest, mission hooks, interiors, NPC zones and environmental storytelling.
- 10_UE5_CITY_IMPLEMENTATION_SPEC.md — data schemas, coordinate conventions, PCG rules, World Partition/Data Layers, HLOD tiers, asset tiers, streaming and validation hooks.
- 11_CITY_SCALE_AND_PERFORMANCE_BUDGET.md — scale bands, playable/high-detail/background tiers, streaming assumptions and performance hypotheses. Unmeasured values must be labeled hypotheses.
- 12_VISUAL_BENCHMARKS.md — fixed camera locations, reference principles, shot descriptions and visual acceptance rubric.
- REFERENCE_LEDGER.md — sources, dates, observations, lessons and transformation into original design.
- DECISIONS_AND_OPEN_QUESTIONS.md — selected decisions, rejected options, unresolved assumptions and risks.

Also create:
- DESIGN/CITY_BIBLE/CONCEPTS/ for alternatives, comparison matrix, map sketches and mood boards.
- DESIGN/CITY_BIBLE/MAPS/ for masterplan, district maps, road hierarchy, vertical circulation and gameplay-route diagrams.
- DESIGN/CITY_BIBLE/VISUALS/ for original concept art and annotated visual references.
- DESIGN/CITY_BIBLE/DATA/ for machine-readable schemas and initial district/block/road samples.

## 6. Visual exploration requirements

Do not rely on text alone. Where approved image-generation tools are available, create at least:
- One skyline concept per city concept.
- One aerial masterplan visualization per concept.
- District mood boards for the winning city.
- Representative street-level views for each major district.
- Building facade/typology sheets.
- Road/intersection/vertical infrastructure studies.
- Day/night/weather lighting studies.

Label every generated image as concept art, never as an implemented Unreal screenshot. Store prompt, provider/model, date and provenance. Do not present generated concept imagery as evidence of an in-engine feature.

Use consistent camera and design language when comparing alternatives. Select through explicit criteria, not only the flashiest image.

## 7. Machine-readable outputs

Produce validated JSON or YAML schemas and examples for:
- City and district definitions.
- Blocks and parcels.
- Road segments and intersections.
- Building archetypes and recipes.
- Material/signage palettes.
- Landmark registry.
- Spawn and dressing rules.
- Gameplay points of interest and mission route nodes.

Schemas define IDs, units, coordinate system, required fields, constraints and validation rules. Include a small valid sample dataset and validation script.

## 8. Technical feasibility review

For every major feature, specify intended player experience, visual target, data representation, generation method (authored/parametric/procedural/AI-assisted/hybrid), UE5 systems, dependencies, streaming/performance implications, validation method and fallback.

Do not assume UE5 plugins, MCP tools, model APIs or features are installed. Mark them as candidates pending local environment audit.

## 9. Quality review and iteration

Run three reviews:
- Worldbuilding: distinctiveness, internal logic, cultural/geographic coherence.
- Urban design: street/block connectivity, scale, movement, hierarchy, public realm and sightlines.
- Game production: procedural feasibility, asset reuse, UE5 implementation, streaming, performance and vertical-slice scope.

Then audit contradictions:
- Do road widths fit planned vehicles?
- Do building footprints and entrances connect to streets?
- Are bridges, ramps and stairs accessible and plausible?
- Do district identities differ meaningfully?
- Are landmarks visible from useful navigation points?
- Do mission routes work on foot and by vehicle?
- Can the generation approach produce the specified architecture?
- Are scale/performance claims measured or labeled hypotheses?

Create an issue list, fix critical contradictions, and record residual risks.

## 10. Completion gate

City Bible is not complete until:
- Three distinct concepts and scored selection are documented.
- Winning identity and district system are coherent.
- Masterplan and district maps exist in visual and machine-readable forms.
- Road/mobility plan supports on-foot and vehicle traversal.
- Architecture grammar and street asset system are implementable.
- Visual guide includes palettes, lighting and anti-patterns.
- UE5 implementation spec maps design to data and systems.
- Scale/performance assumptions are explicit and testable.
- Reference ledger and asset provenance are complete.
- Machine-readable schemas validate.
- Worldbuilding, urban design and production reviews pass.
- TASKS.md and PROJECT_STATE.md are updated with evidence and next tasks.

## 11. Autonomy and reporting

Do not ask the user to invent the city or choose routine details. Make strong coherent decisions and record rationale. Ask only for scope, budget, legal, privacy, licensing or irreversible decisions requiring user authority.

Work in checkpoints and save all outputs in the repository. If image generation or research tools are unavailable, document the gap and continue with structured text/data deliverables; do not fabricate images or citations.

At completion, report the selected concept and rationale, district identities, masterplan/mobility logic, architecture/visual language, UE5 mapping, validated data, created visuals and provenance, review findings, unresolved risks and exact implementation tasks.


## 12. AI-native creative autonomy amendment

The deliverable list above is a coverage guide, not a mandatory document template. Do not mechanically create every listed file if a better structure communicates the design more clearly. The AI team may add, merge, split, reorder or replace documents, maps, diagrams, datasets and visual studies.

The required outcome is complete coverage of the design problem, not compliance with a prescribed table of contents. Choose the smallest useful set of artifacts that supports creative clarity, implementation, collaboration and validation. Create additional artifacts when research reveals new design dimensions; remove redundant artifacts when they add bureaucracy.

Do not treat the three-concept process, scoring matrix, or initial review stages as rigid ceremony. Use them when they improve decision quality. If an early experiment reveals a stronger direction, pivot and record why. The AI may discover more than three concepts or use a different exploration method.

The AI team is the creative owner of the city. It should surprise the user with original, coherent and implementable ideas rather than merely fill in a cyberpunk checklist. Keep human input focused on ambition, hard constraints, legal/financial boundaries and major irreversible decisions.
