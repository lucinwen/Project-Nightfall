# Task Queue

Statuses: PLANNED, READY, RUNNING, VALIDATING, DONE, BLOCKED, NEEDS_APPROVAL, FAILED_RETRYABLE, FAILED_FINAL.

The queue is a living plan. The orchestrator may add, split, merge, reorder, reprioritize or retire tasks when evidence improves the plan. Preserve dependencies and explain material changes in DECISIONS.md.

| ID | Priority | Owner | Dependencies | Task | Acceptance | Status |
|---|---|---|---|---|---|---|
| NF-000 | P0 | A0 | — | Review and approve planning baseline | Core ambition and boundaries understood | READY |
| NF-001 | P0 | A0 | NF-000 | Audit local development environment and Codex capabilities | Evidence-backed hardware/software/tool/runtime inventory | PLANNED |
| NF-002 | P0 | Dynamic | NF-001 | Verify Unreal automation route | Small editor/commandlet task produces logs and capture | PLANNED |
| NF-003 | P0 | Dynamic | NF-001 | Verify Blender automation route | Headless asset creation/normalization/validation proof | PLANNED |
| NF-004 | P0 | A0 | NF-002,NF-003 | Prove resumable end-to-end task | A bounded task survives checkpoint, interruption and resume without duplicate paid work | PLANNED |
| NF-005 | P0 | Dynamic | NF-000 | Autonomously create the City Bible | Original, coherent, visually explored, technically buildable city design; adaptive deliverables under the City Bible protocol | PLANNED |
| NF-013 | P0 | A0 | NF-001 | Design AI STUDIO CORE against actual Codex/runtime capabilities | Capability gap analysis, minimal architecture and proof-of-concept plan | PLANNED |
| NF-014 | P0 | Dynamic | NF-004,NF-013 | Build AI STUDIO CORE thin-slice orchestrator | Demonstrated state read, task selection, tool/agent invocation where supported, validation, checkpoint and resume | PLANNED |
| NF-015 | P1 | Dynamic | NF-014 | Add evidence-backed skill/workflow evolution | Successful repeated workflow proposed as versioned skill, sandbox-tested and regression-checked before promotion | PLANNED |
| NF-006 | P0 | Dynamic | NF-005 | Translate winning City Bible into buildable generation inputs | City source data, architecture grammar and UE5 mapping validated | PLANNED |
| NF-007 | P0 | Dynamic | NF-003,NF-006 | Build first asset production workflow | Representative assets pass validation and provenance checks | PLANNED |
| NF-008 | P0 | Dynamic | NF-002,NF-007 | Build first UE city test cell | In-engine world generation, streaming, capture and repeatable build | PLANNED |
| NF-009 | P1 | Dynamic | NF-008 | Implement on-foot and car enter/exit prototype | Playable walk/drive loop in test cell | PLANNED |
| NF-010 | P1 | Dynamic | NF-008,NF-009 | Establish visual/performance evaluation | Fixed-camera captures, report and measured baseline | PLANNED |
| NF-011 | P1 | Dynamic | NF-009,NF-010 | Implement mission vertical slice | Restartable mission with vehicle traversal | PLANNED |
| NF-012 | P1 | A0 | NF-011 | Package and accept vertical slice | Clean-location Windows build and evidence pack | PLANNED |

Do not mark a task DONE without evidence. If the runtime lacks true parallel agents, execute sequentially. NF-005 and NF-013 may proceed in parallel after NF-000 where practical; implementation assumptions remain provisional until the local audit passes.
