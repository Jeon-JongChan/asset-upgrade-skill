# Plan and execute

## Shared plan

1. Screen every selected stage against the request. Group clearly unrelated stages as excluded by ID range and reason, without inspecting their files or scenes. Retain applicable work only with evidence.
2. Trace relevant assets, shared consumers and constraints. Define a repeatable baseline (scene, camera, inputs, resolution, seed as applicable). Label assumptions and missing evidence.
3. Merge dependencies across pipelines. Keep source IDs (`prop-4` for step 4 of `prop.md`) regardless of order. Add stages as needed with fresh IDs like `prop-x1`. Plan one slice per applicable term.

   `stage ID · term · observation → target and edit · prerequisites · acceptance check`

For planning only, return these IDs, dependencies, assumptions and proposed checks. Stop without writes.

## Execute

Follow project permissions. Preserve user changes. Make authorized, reversible in-place edits within scope. Git tracking alone grants no permission. Before replacing originals or risking unrecoverable work (including binary or untracked sources), deleting, transferring externally or changing permissions, identify targets and reasons and obtain explicit approval.

On resume, reconcile recorded IDs and decisions with current files. Capture the baseline. Implement ready slices, connect live references, test, fix and retest. If blocked, continue independent work. On interruption list completed IDs, blockers and next target.

Compare all requested targets under baseline conditions. Check relevant shared uses, transitions, gameplay, readability, accessibility and performance. Separate static checks from playtests. Never claim unmeasured gains.

Report each pipeline with stage IDs, terms, before/after or rationale, evidence and status (verified change, retained, excluded, unverified, blocked). Group equivalent results while keeping stage coverage traceable. End with integration outcome and remaining decisions. Follow project reporting rules once.
