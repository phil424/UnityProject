# Verification, documentation closure and checkpoints

## Verification philosophy
- Manual and focused on the behaviour just changed. Short, easy to perform.
- Do not routinely create automated/EditMode tests; the user asks for them explicitly. (No standing test assembly exists.)
- End with a short acceptance checklist for the feature just changed. Do not automatically include every earlier feature, a complete run regression, or dozens of cases.
- Broader regression only when: a change crosses lifetime boundaries; a central shared system changed; the change is high-risk; there is evidence of a regression; the user asks.
- Place verification at dependency boundaries: after shared C# changes → compile; after hierarchy migration → inspect hierarchy; after reference wiring → check Inspector for `None`/`Missing`; after layout → inspect appearance; after runtime integration → Play Mode with real data.
- Acceptance criteria must describe an observable result. "Test that it works" is not acceptable.
- When a feature touches lifetime boundaries (Persistent / Setup / Expedition / Region / Encounter / Actor), explicitly validate recreation/reset behaviour (start a new expedition, change region, die).

## Diagnose from evidence
Inspect the exact error/screenshot/behaviour → identify the broken layer → change the smallest relevant part → don't alter several systems at once.
- Correct health number, wrong position → UI/layout problem.
- NullReferenceException binding UI → lifecycle/reference initialization.
- Run upgrade persists incorrectly → run/runtime lifetime problem.
Not every visible problem is a gameplay-system failure.

## Prototype values
Current numbers may be deliberately extreme so architectural effects are visible. "Does the mechanic work?" ≠ "Is it balanced?". Balance changes are intentional and separate.

## Documentation Closure (after verification)
Only update docs genuinely affected by the verified work. Assess separately: Design / Technical / Authoring Guide / Project Management (Roadmap). Roadmap status changes only when the outcome is verified, not because files were edited. If nothing needs changing say so explicitly: `Documentation Impact: None.` See `vault-docs`.

## Checkpoint decision (adapted for git)
The vault's "Complete.zip snapshot" ≈ a meaningful git commit now. Suggest a commit when:
- a coherent gameplay/architectural progression point is complete;
- an important runtime seam or ownership model changed;
- scene/prefab/ScriptableObject/UI serialization changed enough that inspecting the real project matters;
- several small steps have accumulated;
- a risky change would benefit from a rollback point;
- a milestone is complete.
Don't suggest one for a single small edit, and don't make changes just to justify a checkpoint. If the next instruction depends on serialized state I cannot read reliably, ask for a screenshot/paste first. Never commit unless the user asks.

## Working state vs authoritative state
Several verified lettered steps may exist after the last commit. If more work depends on files changed since, inspect the working tree (git status/diff) before giving exact code changes.
