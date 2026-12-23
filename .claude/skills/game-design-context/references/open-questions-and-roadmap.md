# Open questions and roadmap orientation

Snapshot as of the vault read on this setup (Roadmap baseline 2026-09-22). **Always re-check `ProjectManagement/Roadmap.md` (grep the milestone ID — it's ~100 KB, never read it whole) and `00 - Core/05 - Open Design Questions.md`.**

## Rule: open questions are not requirements
Don't implement an answer to an open question without a user decision. When a task depends on one, name it, state current thinking, and ask. Open Questions format: Question / Current Thinking / Blocks / Need to decide by.

## Open questions (summary; current thinking in the vault)
- Preparation screen role; combat HUD information priority; encounter choice information (keep *some* uncertainty, no omniscience); encounter discovery visibility.
- Voluntary Return rules (available during combat? blocked by unresolved states?) — Return must not be primarily a loot-protection gamble.
- **Persistent power ceiling** — persistent progression should unlock possibilities, not bypass expedition buildcraft with raw stats (Armour prototype trivialised damage).
- Ability capacity (now: 6 active positions implemented), support capacity/tactics complexity, encounter direction scope (whole party vs individual), active encounter in quick slots, intensity measurement signals, generic encounter site selection, strategic-view slow-motion vs pause, expanded encounter browser.
- World day duration (prototype: 1 real sim minute = 1 world hour; tunable), expedition start time, day cycle vs escalation, region-specific rhythm, daily recurrence.
- Persistent economy, resource conversion (no arbitrage; deep acquisition much more efficient), Apex success reward, save-file lifetime (don't build saves just to prove the loop — in-memory is enough until content is costly to recreate), objective selection, encounter Reward Vector visibility.
- Quick Encounter Focus (Balanced / Character Growth / Ability implemented as soft preferences; more focuses only when matching gameplay data exists).
- Equipment-tree open backlog (respec, branching, per-item mastery…) is largely superseded by Character Mastery — check status before treating as live.

## Programme and roadmap orientation
- `Active Feature Programme.md` = canonical high-level feature list (15 areas, **not** Now/Soon/Later; ordered by dependency and value; scope favours coherent high-value work, not the smallest possible implementation, yet reviewable with no unrelated speculative expansion). `High-Level Feature Priorities.md` = unordered planning list. `Roadmap.md` = ordered milestones + completed history.
- Milestone naming: `3.0<Letter><Number>` (e.g. 3.0N4, 3.0O4, 3.0K5A); lettered sub-steps (`O4C4`). Completed milestones carry ✅. As of 2026-09-22 baseline: 3.0K/M done; 3.0N (core loop, stats, rewards) done except N4 meta progression; 3.0O (characters, weapon mods, abilities) with O4 Character Buildcraft Foundation & Content Review as the then-current frontier; 3.0P (enemy roster, targeting, objectives, encounter variety, ambient population) and 3.0Q (pacing/escalation/endings, strategic world, UI structure & finalisation, holistic review) ahead; art/presentation is a parallel track. 3.0L authoring docs and 3.0M5 combat-authoring audit are deliberately **parked**.
- Evaluation lens for everything: *player retention / core loop*, especially the 1–3 minute horizon.
- The roadmap is a best current order, not a lock; reshape it when evidence says so — but update it only when outcomes are verified.
- Do not remove the existing multi-allied-actor architecture destructively; future autonomous Companions may reuse it.
