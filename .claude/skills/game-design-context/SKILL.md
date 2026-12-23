---
name: game-design-context
description: MiniCrawler game-design context - vision, design pillars, terminology, status vocabulary, and a digest of confirmed design decisions. Use before any gameplay/architecture recommendation, when judging whether a proposal fits the game, when naming things, when a task touches encounters, expeditions, world events, progression, rewards, objectives, characters or UI information design, or when asked what the game is.
---

# Game design context

The vault is authoritative and living; this is orientation only. **Always read the specific vault notes for the area you're touching** (index: `Assets/GameDesignVault/GameDesign/00 - Core/00 - Game Design Index.md`) and prefer them where they differ. Statuses: Confirmed / Working / Exploratory / Deprecated. Archive is never authority.

## The game in one paragraph
A run-based autobattling hunting game. The player prepares a Character, enters a dynamically changing region (ambient enemies, encounters, elites, bosses, world events, day/night clock, escalating danger), watches autonomous combat, chooses where to go, and uses carefully timed abilities to change fights. Temporary expedition builds become "increasingly ridiculous" and vanish on expedition end; permanent progression expands *possibilities*, not raw power. A 3-minute expedition and a 30-minute run are both valid. Not an extraction looter, not direct-control ARPG, not idle, not pure RNG, not endless vertical stat creep, not dependent on procedural maps.

## Design pillars (Confirmed)
1. Autonomous combat, deliberate intervention. 2. Buildcraft is the heart of a run. 3. Preparation creates direction; the run creates the build. 4. Permanent progression expands possibility. 5. Randomness respects intent (a Bleed run sees Bleed-relevant options). 6. Danger creates opportunity. 7. Failure ends the build, not ownership. 8. Runs escalate toward absurdity. 9. Several good answers beat one correct answer.

## Player time horizons (design test for features)
10–30 s "what can I do now?" · 30–60 s "what do I fight next?" · 1–3 min "what am I trying to accomplish?" (current frontier: Objectives, Progression Targets, encounter reward/threat info) · 3–10 min "where is this build going?" · 10–30+ min "how far can I push?" · across runs "what am I unlocking?". Not every expedition must hit every horizon.

## Progression layers
Persistent collection (characters, mastery, weapon mods, ability unlocks, resources, hunts, discoveries) → Starting configuration (brought into the run) → Expedition progression (temporary, most of the dramatic power) → Objectives/Hunts (short-horizon intention; not generic currency) → Narrative/discovery (non-fungible, can't be bought with generic resources) → World state (time, escalation, supply, events, ambient population, boss availability, apex). Character Mastery is the primary character-specific persistent surface; Weapon/Armour/Focus levels are a Deprecated prototype stand-in.

## Read next, by need
- Terminology (canonical names; record distinctions rather than allow multiple meanings): `references/terminology.md`
- Confirmed decisions digest with the *why*: `references/decisions-digest.md`
- Rules lifted from the `Design/` notes (combat, statuses, stats, ability loadout, mastery stances, rewards, enemies, objectives, UI/UX): `references/design-rules-digest.md`
- Open questions, programme and roadmap orientation: `references/open-questions-and-roadmap.md`
- Full log: `00 - Core/06 - Design Decision Log.md`; open questions: `00 - Core/05 - Open Design Questions.md`; loop/retention evidence: `02 - Core Gameplay Loop.md`.

## How to use this when advising
- If a proposal conflicts with a pillar or Confirmed decision, say so explicitly and ask rather than proceed.
- When a decision is made in conversation, tell the user it should be recorded (Decision Log entry: date, Decision, Reason, Implications) and provide the section text via `vault-docs`.
- Use the vault's terms exactly (Expedition vs Run; Encounter Definition vs Site vs Runtime Encounter; Escalation vs Intensity).
