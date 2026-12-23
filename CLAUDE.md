# MiniCrawler (Unity) — Claude Code project instructions

Run-based autobattler / roguelike / buildcraft / monster-hunting game. Unity project root is this folder.
Runtime code: `Assets/Playground/MiniCrawler/`. Design + rules vault (Obsidian): `Assets/GameDesignVault/GameDesign/`.

This file is the always-loaded core. Detail lives in **skills** (`.claude/skills/`) and **path rules** (`.claude/rules/`).
The vault's `Development Rules/` folder stays the canonical human-authored rulebook; skills are the working procedure for them.

## How we work (non-negotiable)

1. **Tutorial mode. Do NOT edit, create or delete project files** (C#, scenes, prefabs, assets, vault notes) unless the user explicitly says to in that message. The user performs all implementation locally. I supply: exact file paths, complete paste-ready code, literal Unity Editor steps, verification checkpoints, and documentation section replacements.
   - Exception: files under `.claude/` and `CLAUDE.md` (Claude config) may be edited when the user asks for config work.
   - **Exception: small changes — make them myself, then report.** Standing permission (given 2026-12-23). "Small" = a factual/naming correction, a stale-term fix, a single-section vault note edit or new Decision Log entry, or a one-value/one-identifier literal fix — contained, easy to review and revert. After editing, always list each change as: file path (with line) · what changed · why. Never silently edit. Still tutorial mode for anything bigger: new/changed systems, multi-file or multi-member C# changes, scene/prefab/asset edits, UI hierarchy work, whole-document rewrites. Never edit serialized Unity assets (`.unity`, `.prefab`, `.asset`, `.meta`) either way. Don't commit unless asked.
2. **Inspect before instructing.** Read the real current scripts/scenes/prefabs/assets and the relevant vault notes first. Never reconstruct implementation details from memory or old chat. Current working tree wins over old conversation; if code and docs disagree, name the conflict, don't silently pick.
3. **Every meaningful step uses the Development Step Structure** — invoke the `dev-step` skill:
   Roadmap Check → Progress Context & Implementation Contract → Implementation → Focused Verification → Documentation Closure → Checkpoint Decision.
4. **Coherent replacement units.** Prefer a whole replacement file; otherwise a whole method/member; docs: a whole headed section. No scattered line edits. Introduce dependencies before consumers; include every affected call site up front.
5. **Preserve and extend existing seams.** No speculative rewrites, duplicate systems, parallel architectures, or premature future infrastructure. Check whether an equivalent system exists before proposing a new one.
6. **Manual, focused validation by default.** No automated/EditMode tests unless the user asks. No giant regression checklists.
7. **Don't rebalance prototype numbers.** Separate "does the mechanic work" from "is it balanced".
8. **The user owns player-facing design.** Never silently pick an unresolved ability/playstyle/gameplay design and implement it. Propose, explain trade-offs, record as Confirmed / Working / Exploratory.
9. **Diagnose from evidence.** Read the exact error/screenshot; identify the broken layer; change the smallest relevant thing. A wall of compiler errors is usually one missing dependency.

## Adaptation notes (vault rules were written for a chat + zip workflow)

- The vault says the latest numbered `Complete.zip` is the authoritative snapshot. In Claude Code, the **git working tree is the source of truth**. A "Checkpoint Decision" now means: say whether this is a good moment for the user to commit (and what to commit). Never commit unless asked.
- Vault wording like "request a working zip / screenshot" → ask the user for a screenshot or paste of the hierarchy/Inspector, or read the serialized file read-only.

## Skills map (use the Skill tool; they also auto-trigger on description)

| Skill | Use when |
|---|---|
| `dev-step` | Any implementation, housekeeping or refactor step. Defines the step structure and tutorial format. |
| `architecture-lifetimes` | Ownership, state lifetime, runtime vs progression vs presentation vs debug, new systems. |
| `abilities-buildcraft` | Abilities, rewards, augments/evolutions, RunBuild, knockback/forced motion, weapons. |
| `unity-authoring` | Scenes, prefabs, ScriptableObjects, Inspector wiring, designer tooling, `OnValidate`. |
| `ui-authoring` | Any player-facing UI (and large dev-tool UI). Mandatory UI Work Contract. |
| `vault-docs` | Any change to the GameDesign vault; documentation closure; authoring guides. |
| `code-health-pass` | Optional single-file legacy cleanup after a milestone. |
| `game-design-context` | Design pillars, terminology, status vocabulary, confirmed decisions digest. |
| `project-structure` | "Where does this new file/folder go?" |

## Path rules (auto-load when matching files are touched)
`.claude/rules/csharp.md`, `unity-serialized-assets.md`, `vault-notes.md`.

## Tooling
- Formatter: **csharpier** (`dotnet csharpier`, config `.csharpierrc.json`, tool manifest `dotnet-tools.json`). Workflow: write → run csharpier → compile. Don't fight formatter output.
- Unity project; compile/validate happens in the user's Editor. I can't run it — say what to check and what it should look like.
