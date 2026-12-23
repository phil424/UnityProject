---
name: abilities-buildcraft
description: Rules for MiniCrawler's generic ability, reward, augment/evolution, RunBuild, buildcraft, knockback/forced-motion, projectile and weapon architecture. Use when creating or changing abilities, rewards, reward pools, evolutions/augments, ability levels, temporary modifiers, weapons, Character roles (Signature/Utility/Sustain), or Character Mastery. Also use when the user wants to design a new ability or playstyle (design approval rules apply).
---

# Abilities and buildcraft

Canonical vault sources: `Development Rules/Abilities and Buildcraft.md`, `Design/Characters/Abilities.md`, `Technical/Ability Loadout and Runtime.md`, `Technical/Rewards and Pending Choices.md`, `Technical/Projectile Combat.md`, `Technical/Character Stats.md`, `Guides/How-To/Author Abilities.md`, `Author Run Rewards.md`, `Author Character Mastery Trees.md`.

## Design approval (player-facing)
The user has final authority over ability identity, character playstyle and major gameplay design. I may analyse, flag conflicts, propose alternatives, explain trade-offs, recommend. If a player-facing choice is unresolved, **do not pick and implement**. Record as Confirmed / Working / Exploratory. Treat a design as locked only after the user approves; then implement it without quietly changing its role.

## Ability architecture
- **Actor-generic.** Abilities don't assume Player / Punchy / Enemy / Boss. Keep distinct: *ability behaviour* ≠ *ability ownership* ≠ *activation policy*. Player UI and enemy AI both request activation through the same execution seam (`ActorAbility.TryActivate()`).
- **Deliberate intervention.** Baseline combat (targeting, movement, basic attacks, support behaviour) is autonomous. Player abilities are normally manually triggered. Do not bake automatic activation into the generic `AbilitySystem`; autocast, if ever, is a separate policy.
- **Behaviour shapes.** Don't design only for instant AoE. Must remain able to support instant (Whirlwind), timed runtime effect (Rage), movement-duration (Charge), and later targeted/directional/ground/cast/channelled/charge-based — without implementing them generically before needed.
- **Three state layers:** Ability Definition (static identity) · Run Ability State (owned, level, augments/evolutions — in `RunBuild`) · Runtime Ability State (cooldown, active duration, execution state — on the actor). Runtime actors rebuild from run-owned state. Enemy/boss loadouts use the same definitions without needing `RunBuild` or currency.
- **Level ≠ expansion.** Level = predictable incremental numbers (damage, radius, cooldown, knockback, duration). Expansion/augment/evolution = transformative behaviour (applies Fire, leaves a trail, knockback explodes). Don't reduce buildcraft to number increases. Generic infrastructure manages ownership/config; concrete abilities interpret their own augment behaviour. No giant universal effect framework. An `AbilityEvolutionDefinition` describes identity/prerequisites/presentation; it does not invent gameplay — the concrete ability must implement the effect.
- **Don't encode Character roles** (Signature/Utility/Sustain) onto shared Ability Definitions; roles are Character-owned. Don't move Expedition slot assignment into persistent progression.
- **Element** is content identity only (no automatic damage/resistance); assign only if the implemented behaviour supports it.
- **Every player-facing active ability authors an icon** (readable at ~40×40, square, clear silhouette).

## Loadout, roles and stances (details: `game-design-context/references/design-rules-digest.md`)
- Six simultaneously active Active-Ability positions: 3 Prepared/Core (Signature, Utility, Sustain — fixed per expedition) + 3 Expedition slots. **Ownership ≠ active-slot assignment**; slot assignment lives in `RunBuild`, survives region transitions, is swapped only via the loadout interface while simulation is paused; unslotting keeps level/evolutions. Passive Abilities are a separate future concept and don't use these positions.
- Weapon Mastery: Core + 3 Alternate stances; the original Basic Attack is never re-entered; persistent Mastery decides which stances enter `RunBuild`, which snapshots persistent levels and owns temporary ones; the runtime actor owns the active stance.
- Statuses (Stun, Fear, hit-Shields, HoT, Invulnerability) are Runtime-Actor state, never stored in `RunBuild`/persistent; damage order Invulnerability → Shield → Armour → Health; control priority Forced Motion → Stun → Fear → normal. A new stat or status needs a concrete consumer; deferred stats (Crit, Dodge, generic Resistance, Healing/Ability/Status Power, Knockback Resistance) must not be added by RPG habit.
- Rarity controls reward *frequency*, not power; rarity is rolled only among represented tiers of the eligible pool.

## Temporary modifiers
Stay runtime-owned (Rage etc.). Never permanently mutate base character values, `AbilityDefinition` or `RunBuild` for a short-lived buff. Prefer central stat/damage seams so modifiers apply to all appropriate sources consistently. Ability projectiles don't inherit Basic Attack Penetration; Basic Attacks don't use Ability Damage.

## Forced movement / knockback / projectiles
Reuse `ForcedMotion`, `KnockbackResolver`, `KnockbackPropagation`, `MovementSystem`, `AvoidanceSystem` (Charge = self movement → enemy contact → `KnockbackResolver`). Don't build a second movement/physics or projectile framework for abilities; don't add a new launch method just because two existing ones differ slightly. Don't pre-implement knockback modifiers/resistance/extra-damage without a use case.

## Rewards
A reward is a *delivery mechanism*, not a stat increase. Don't grow `CharacterStatModifierType` into content unlocks (`AcquireCharge`, `WhirlwindFire`…). Use generic reward-definition types that know: can it apply / what does it display / how does it modify the build. Reward sources **request** rewards; they never mutate `RunBuild`. Reward-vector filtering precedes eligibility. Pending choices retain source context. Reward generation should respect existing build, eligibility, synergies, avoid dead choices, offer interesting pivots. Reward Vectors expand only with real reward systems.
Keep **major random reward choices** (learn Charge, augment) distinct from **small deterministic purchases** (Whirlwind Lv1→Lv2): they may modify the same `RunBuild` but needn't share economy or presentation.

## Buildcraft & future-proofing
Builds hold abilities, levels, expansions, temp augments, stats, synergies, runtime effects — not just flat stat bonuses. Synergy tags (Melee, Projectile, Area, Bleed, Fire, Knockback, Critical…) are *not* to be built until there's a concrete need, but don't make them hard later. Weapons define autonomous playstyle (combo, cadence, range, innate abilities, augment capacity) — don't assume `Damage + AttackSpeed`.
Do **not** start crafting/resource architecture (Monster-Hunter-style materials, gear talents) — it needs its own design pass; just keep gear/abilities modular and lifetimes clean.

## Prove flexibility before volume
Three abilities that exercise acquisition, levels, augments, different activation patterns and synergy beat twenty isolated hardcoded abilities. Same for monsters, gear and levels.
