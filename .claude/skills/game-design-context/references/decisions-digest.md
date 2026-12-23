# Confirmed decisions digest (from `00 - Core/06 - Design Decision Log.md`, through 2026-09-27)

One line per decision: **what** — why/implication. Read the log entry for full text. New decisions made after the digest date exist in the vault, not here — check the log.

## Expedition & progression lifetimes
- **No loot-loss extraction** (08-29) — earned persistent rewards are never confiscated on death/return; the loss is the temporary build ending.
- **Party defeat ends the expedition** (09-07) — gives stakes to world time/escalation/build; supersedes defeat → BetweenLevels → Continue.
- **Persistent vs expedition progression are separate lifetimes** (09-07) — RunBuild seeded from persistent preparation; permanent rewards can't live only in RunState.
- **Apex defines expedition success** (09-07) — level clear ≠ victory; post-Apex death doesn't erase success.
- **Expeditions support variable commitment** (09-22) — voluntary Return is normal; reward curves mustn't make repeated short resets the optimum.
- **Expedition Currency ≠ persistent resources** (09-26) — resources stage during a run and bank on any normal end incl. defeat; placeholder tiers L1/L2/L3.
- **Character Mastery is the primary character persistent progression** (09-26) — authored nodes, prerequisites, resource costs; prepared modifiers copied into RunBuild but stay distinct from temporary stats. Weapon/Armour/Focus levels retained only for compat/tooling.
- **Roster ≠ ownership ≠ selection** (09-26) — `PlayableCharacterRosterDefinition` / `PersistentProgression` / `RunSetup`.
- **Narrative discovery is non-fungible progression** (09-22) — can't be bought by farming generic currency; Exploratory.
- **Objectives provide short-horizon intention** (09-22) — the preferred way to fix the 1–3 minute horizon.
- **Ranger identity = range control** (09-27) — Power Shot (Signature), Smoke Step (Utility; the log entry of 09-27 originally named Backstep, which Smoke Step later replaced — a short hop + directional Fear for disengagement and enemy formation setup), Guard (Sustain = mitigation); multi-shot is a future Evolution; auto-kiting is separate from baseline nav AI.

## Expedition scheduling & world
- **Encounter generation ≠ forecasting** (09-06).
- **Always three quick encounter options** (09-06) — maps to controller face buttons; supply must backfill.
- **Redirection responds immediately** (09-06) — drops previous encounter's autonomous targets; abandoned enemies may keep pursuing.
- **Selected/engaged encounters don't normally expire** (09-06) — commitment concept.
- **World modifiers don't rewrite committed combat** (09-06); **ending a World Event doesn't rewrite generated actors** (09-08).
- **Ambient activity gives default autonomous travel** (09-06) — hero follows designer routes when nothing selected; **explicit encounter travel suppresses auto-targeting; ambient travel yields to local combat and resumes** (09-07).
- **Accelerated world clock** (09-07) — configurable 24 h cycle over multiple days; separate from Escalation/Intensity; sim speed affects it.
- **Forecast is a plan, not an immutable script** (09-08) — entries may resolve early/change.
- **World Events are run-owned; effects live in the owning domain system** (09-08) — no central effect switch.
- **Escalation pulls encounter-content levers, not just stats** (09-14) — population, elite frequency, composition, rhythm, phases, rules, pools; authored Definitions stay immutable base content; a future resolution layer produces the modified occurrence.

## Encounters
- **Phases ≠ spawn batches** (09-10); phases advance on timer **or** early clear; timers use scaled sim time.
- **Encounter Started is an explicit transition** (09-10) — pre-spawned dormant content isn't "started".
- **Announcements are independent stacked views** (09-10).
- **Workshop edits an explicit Draft; changes apply on fresh replay** (09-11) — never mutate saved source or an in-progress encounter; Source → Draft → Runtime Preview.
- **Encounter content is portable data (`EncounterDefinition` SO); Definition ≠ Site** (09-11); Definition owns phase topology and may materialize runtime content under a site (09-12).
- **Advanced behaviour = composable Rules (Trigger + ordered Actions)** (09-12); **spectacle via generic Signal IDs** whose meaning is site/presentation-owned.
- **Authored start Rules own approach boundary** (09-12).
- **Workshop sliders = snapped slider + direct numeric entry** (09-12).
- **Route Context in Workshop is separate from portable content** (09-17) — Entry/Core/Exit test roles not persisted.

## Route geography & ecology
- **Routes = Nodes + Segments + Groups** (09-14); routes are geography, not Encounter occurrences; Encounters occupy them via Sites/footprints.
- **Route authoring = scene-owned topology with editor-assisted tooling; manual Inspector remains an escape hatch; validation non-destructive** (09-15). Don't move the graph into ScriptableObjects.
- **Traversal can start formal Encounters** (09-15) — behaviour depends on whether an explicit strategic directive exists.
- **Route Tags = reusable data assets with Group inheritance** (09-15); no hardcoded tag enum; Sites derive effective tags, don't duplicate them.
- **Placement = Required / Preferred / Forbidden tags; auto-placement is opt-in** (09-16).
- **Ambient population = Route-bound `AmbientActivityArea`** (09-16); ambient wandering uses `ActorNavigationIntent`/`MovementSystem`; engagement is one-way (09-17).
- **Region authoring uses task-focused progressive disclosure** (09-17): Route Layout · Ambient Life · Encounter Placement.
