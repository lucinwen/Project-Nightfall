# Task Queue

Statuses: PLANNED, READY, RUNNING, VALIDATING, DONE, BLOCKED, NEEDS_APPROVAL, FAILED_RETRYABLE, FAILED_FINAL.

| ID | Priority | Owner | Dependencies | Task | Acceptance | Status |
|---|---|---|---|---|---|---|
| NF-000 | P0 | A0 | — | Review and approve planning baseline | Charter, requirements, architecture and roadmap reviewed | READY |
| NF-001 | P0 | A0 | NF-000 | Audit local RTX 5090 development environment | Hardware/software inventory with evidence | PLANNED |
| NF-002 | P0 | A4 | NF-001 | Verify Unreal automation routes | Demonstrate editor/commandlet build, logs and capture | PLANNED |
| NF-003 | P0 | A3 | NF-001 | Verify Blender automation and asset normalization | Headless Blender task creates and validates test asset | PLANNED |
| NF-004 | P0 | A0 | NF-002,NF-003 | Prove resumable end-to-end automation | Task survives interruption/checkpoint and resumes | PLANNED |
| NF-005 | P0 | A0+A1+A2+A3+A4+A6 | NF-000 | Autonomously research, invent, select and complete the City Bible | Three distinct concepts scored; winning city has complete visual atlas, masterplan, districts, mobility, architecture grammar, validated machine-readable data, UE5 mapping, reference ledger and three review passes | PLANNED |
| NF-006 | P0 | A2 | NF-005 | Translate winning City Bible into building grammar and modular kits | Building recipes, facade families, dimensions, material rules and representative kit specification | PLANNED |
| NF-007 | P0 | A3 | NF-003,NF-006 | Build first asset factory slice | Manifested asset passes Blender validation and provenance checks | PLANNED |
| NF-008 | P0 | A4 | NF-002,NF-007 | Build first UE city test cell | Imported assets, PCG placement, streaming, capture and repeatable build | PLANNED |
| NF-009 | P1 | A5 | NF-008 | Implement on-foot and car enter/exit prototype | Playable walk/drive loop in test cell | PLANNED |
| NF-010 | P1 | A6 | NF-008,NF-009 | Establish visual/performance benchmark | Fixed cameras, report and measured baseline | PLANNED |
| NF-011 | P1 | A5 | NF-009,NF-010 | Implement mission vertical slice | Restartable complete mission with vehicle traversal | PLANNED |
| NF-012 | P1 | A0 | NF-011 | Package and accept vertical slice | Clean-location Windows build and evidence pack | PLANNED |

Do not start tasks with unmet dependencies. Record task reports and evidence before changing status to DONE. NF-005 may proceed in parallel with local environment audit once NF-000 is accepted, but implementation-dependent decisions must remain marked as provisional until the UE5 audit is complete.
