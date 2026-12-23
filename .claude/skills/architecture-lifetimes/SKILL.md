---
name: architecture-lifetimes
description: MiniCrawler runtime architecture and state-lifetime rules. Use whenever a change affects ownership, where state lives (Persistent/Meta, Setup, Expedition/Run, Region/Level, Encounter, Runtime Actor), RunState/RunBuild/PersistentProgression, expedition end/defeat/return, or separation of runtime vs progression vs presentation vs debug code. Also use before proposing any new system, manager, enum or framework.
---

# Architecture and lifetimes

Canonical vault sources: `Development Rules/Architecture and Lifetimes.md`, `Technical/Progression Lifetimes.md`, `Technical/Character Stats.md`. Re-read them if the task is non-trivial; this is the working checklist.

## 1. Preserve and extend
Prefer: small extensions, explicit seams, reusable generic components, data-driven behaviour, composition, existing lifecycle ownership, existing systems that already solve part of the problem.
Avoid: speculative rewrites, duplicate systems, giant manager classes, giant effect enums, per-character/enemy special cases where a generic seam fits, solving distant future systems.
If an implementation exists but is crude, inspect and evolve it. Search the codebase for an existing equivalent before proposing anything new.

## 2. The lifetime ladder (keep state in the right rung)

```
Persistent / Meta  →  Setup  →  Expedition / Run  →  Region / Level  →  Encounter  →  Runtime Actor
```
(`Run` is the implementation term for the active Expedition lifetime.)

| Lifetime | Owns (examples) | Ends |
|---|---|---|
| Persistent / Meta | `PersistentProgression`, equipment progression, permanent ability unlocks, characters/supports, persistent resources, Character Mastery, roster ownership | never on expedition end |
| Setup | `RunSetup`, `RunStartConfiguration` (selected character; rejects non-roster / non-owned) | consumed at start |
| Expedition / Run | `RunState`, `RunBuild`, `WorldClockState`, expedition currency, acquired abilities, ability levels, evolutions, temp augments, schedule/escalation, World Events, Objective progress, staged persistent-resource earnings | expedition ends (defeat / voluntary return) |
| Region / Level | scene-authored encounter sites, ambient routes/activity areas, local encounter supply, region runtime objects | region transition (expedition continues) |
| Encounter | availability, commitment, expiry, spawn-group state, membership, Started state | encounter completes/expires |
| Runtime Actor | Health, cooldowns, `ForcedMotion`, temp buffs/debuffs, runtime ability instances, targets, navigation intent | actor destroyed |

**Never** move temporary actor state into `RunBuild`, expedition state into persistent progression, or persistent progression into runtime components. When a feature touches a boundary, explicitly validate recreation/reset (new expedition, region change, defeat).

## 3. Separation of concerns

```
Gameplay/runtime logic ≠ Run/meta progression ≠ Player-facing presentation ≠ Developer/debug tools
```
- UI buttons request ability activation; they don't execute Whirlwind logic.
- Reward cards request reward application; they don't mutate stats.
- Debug tools may inspect/trigger gameplay but must not become required gameplay paths.
- Gameplay code never depends on `Presentation/` or `Tools/` implementations; runtime never depends on UnityEditor tooling.
- Death presentation must never own, delay or reverse the gameplay defeat result.

## 4. Invariants worth re-checking on every change
- Party defeat ends the expedition immediately: `RunProgress` ends, World Time stops, temp build discarded, pending temp rewards discarded; persistent progression and already-earned persistent resources remain (banked on any normal end, including defeat). Visual level cleanup happens after a bounded presentation lifetime.
- A new expedition gets fresh World Clock, build, schedule, escalation, encounter state.
- Normal level/region/boss clear ≠ expedition victory. Apex is the intended success threshold.
- Persistent and temporary rewards must not silently share ownership; Expedition Currency and persistent resources are separate economies.
- World Time belongs to the expedition lifetime and does not own long-term difficulty. Escalation ≠ Intensity.
- `RunBuild` owns expedition progression, not live Actor components; actors are reconstructed from progression state.
- Temporary timed effects stay runtime-owned and never permanently mutate base character values, `AbilityDefinition` or `RunBuild`.
- ScriptableObject definitions are immutable base content; never store temporary evaluation state in them.
- Add a stat only with a real gameplay consumer; no giant universal stat enum.
- Spawning ≠ combat engagement. Route geography ≠ Encounter occurrence (a road can't be "completed").
- Encounter generation ≠ forecasting. Target selection ≠ action selection ≠ action execution. Trigger condition ≠ trigger response.
- World Events are run-owned; the domain-owning system implements the effect (no central effect switch). Ending an event doesn't rewrite generated actors; new modifiers don't rewrite committed combat.

## 4b. Combat lifetime and presentation rules
- Gameplay death is immediate at Health 0; targeting/movement/combat/encounter completion/rewards use gameplay death, never GameObject destruction. Visual cleanup follows the presentation lifetime.
- Presentation observes authoritative events: *Action Impact* (source-side; fires even on a whiff) vs *Damage Resolved* (target-side; none on a whiff). Presentation never applies damage, decides hits, owns death or drives combos.
- Engagement Snapshot: world changes never rewrite committed enemies; snapshot relevant modifiers before engagement.
- Selection ≠ execution everywhere: encounter selection ≠ enemy selection; targeting *rules* ≠ *priorities* (no mode per combination).

## 5. Checklist before giving instructions
1. Which lifetime owns each piece of new state? Name the owning class.
2. What resets it, and when? Include that in verification.
3. Does an existing seam already own this? (grep before inventing.)
4. Does any runtime code now reference tools/presentation/editor code?
5. Is this solving a future requirement without a current consumer? If yes, cut it and note it as Exploratory.
