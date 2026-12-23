---
name: project-structure
description: Where files and folders belong in the MiniCrawler Unity project and the GameDesign vault. Use when creating new scripts, assets, prefabs, scenes, tools or vault notes, when asked "where should this go", or when planning a housekeeping/move step.
---

# Project structure

Canonical: `Assets/GameDesignVault/GameDesign/ProjectManagement/Project Structure.md`. If the project disagrees with this summary, read the canonical note and the real folders (`Glob`) first.

## Runtime code — `Assets/Playground/MiniCrawler/` (Scripts)
| Folder | Holds |
|---|---|
| `Abilities/` (`Abilities/Core/`) | concrete ability behaviours; generic ability infrastructure in `Core/`. No folder-per-ability without volume. |
| `Camera/` | camera follow and camera-specific presentation |
| `Combat/` | health, damage, attacks, buffs, forced motion, telemetry |
| `Ecology/` | ambient population (`AmbientActivityArea`, `AmbientEnemy`, `ZombieSurgeAmbientEffect`); separate from Encounter lifecycle |
| `Encounters/` | portable definitions, runtime state, direction, phase/rule behaviour, site bindings, encounter commands/actions. **Not** Workshop UI/tool orchestration |
| `Expedition/` | expedition-owned strategic state: World Time, schedules, World Events |
| `Movement/` | movement intent / forced-motion primitives |
| `Presentation/{Actors,Effects,Frontend}` | visual presentation observing gameplay; gameplay must not depend on it. `Frontend` = pre-expedition live-world (outside Expedition reward/Encounter ownership) |
| `Progress/{Persistent,Run,Setup,Rewards}` | by lifetime. `Run/Objectives/` for expedition Objectives. Rewards stay generic |
| `Spawning/` | generic spawn groups/sources |
| `Systems/{Combat,Movement,Flow,Expedition}` | high-level simulation processors/directors; cross-boundary systems (e.g. `SimulationPause.cs`) stay directly under `Systems/` |
| `Tools/{EncounterWorkshop,Debug,RouteAuthoring/Editor}` | dev/designer tooling; may consume runtime, never vice-versa |
| `UI/{Combat,Encounter,Strategic,Progression,Flow,Common,Preparation}` | player-facing UI by responsibility |

## Content — `Assets/Playground/MiniCrawler/Assets/`
`Data/` (ScriptableObject definitions by domain: Abilities, Encounters, Enemies, Party, Run Rewards, Run Upgrades, World Events, Objectives; `RouteTags/` = reusable semantic data assets, not an enum) · `Prefabs/` (grouped by broad responsibility: Abilities, Actors/Party, Enemies/Zombies, UI/Combat|Encounter|Progression|Preparation) · icons under `Imported Assets/Icons/`.
Scenes: `Assets/Scenes/` — `PlaygroundScene.unity` (normal expedition), `EncounterWorkshop.unity` (authoring/testing).

## Vault — `Assets/GameDesignVault/GameDesign/`
`00 - Core/` · `Design/` · `Technical/` (domain folders `Encounters/`, `Expedition/` when several docs share a domain; cross-cutting docs stay at top level) · `Guides/{Tutorials,How-To}/` · `ProjectManagement/` · `Development Rules/` · `Archive/`. Canonical nav page: `00 - Core/00 - Game Design Index.md` (add new notes there).

## Structural rules
- Organise by **responsibility**, not file type: no `Scripts/`, `Misc/`, `Managers/`, `Components/` where a domain exists.
- No premature depth / one-file folders. Add a category only when several related assets justify it.
- Move assets through the Unity Project window (keeps GUIDs/`.meta`). Never recreate-to-move.
- Folder moves don't require namespace changes.
- Housekeeping is behaviour-preserving: move → compile → validate → continue. Keep structural and behavioural refactors separate.
- Tools never imported by runtime code. Workshop route context doesn't persist geography into Encounter Definition assets.
- No standing automated test assembly; don't preserve obsolete APIs for retired tests.
