---
name: sync-spec-tasks
description: Keep docs/SPEC_CAN_Tool.md and TASKS.md in sync with code changes (Spec-Code Sync + Task Management rules). Use at the START of any feature work and again BEFORE committing.
---

# Spec / Code / TASKS Tri-Sync

This repo's core workflow rule: `docs/SPEC_CAN_Tool.md` is the source of truth; `TASKS.md` tracks phased work. Every non-trivial change must keep all three consistent.

## Before implementing

1. Read the relevant SPEC section. Requirement IDs look like `ASC-1`, `GRP-12`, `RT-4`, `EXP-9`, `STA-5`, `TRC-10`.
2. If the requested work is NOT in the spec (e.g., verbal instruction), plan a spec addition: assign the next free ID in the matching prefix series.
3. Add task entries to `TASKS.md` under the right Phase (`- [ ] 説明 (ID)`), in Japanese, matching existing style. Create a new Phase section if the work doesn't fit existing ones.

## While implementing

- Reference the requirement ID in code comments where the spec constrains behavior (existing code does this).
- New tasks discovered mid-work → append to TASKS.md immediately.

## Before committing

1. Update `TASKS.md`: mark finished items `[x]`, keep partial items `[ ]` with a note.
2. Update `docs/SPEC_CAN_Tool.md` for any behavior not yet described — including flags/limits/UI labels you added. Write in Japanese, matching the doc's section style (§ numbering).
3. Grep for drift you may have created: does CLAUDE.md mention the area you changed? Update it too.

## Known drift to fix opportunistically

- `custom_definitions.py` (JSON custom signal/message injection, ~500 lines) is absent from the spec — back-fill a section when touching it.
