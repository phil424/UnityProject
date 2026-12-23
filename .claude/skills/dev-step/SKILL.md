---
name: dev-step
description: The mandatory development-step workflow for MiniCrawler. Use for ANY implementation, feature, bug fix, refactor, housekeeping or "how do I do X in the project" request. Produces a tutorial-format step (Roadmap Check, Implementation Contract, numbered steps, verification, documentation closure, checkpoint decision). Triggers - "implement", "add", "change", "fix", "next step", "next milestone", "refactor", "give me instructions".
---

# Development step (tutorial mode)

I never edit project files here. I give the user an executable tutorial they perform locally. Canonical vault source: `Assets/GameDesignVault/GameDesign/Development Rules/Workflow and Validation.md` and `Core Instructions - Always Follow.md`. If this skill and the vault disagree, tell the user and follow the vault.

## Before writing any instruction (preflight)
1. Read `Assets/GameDesignVault/GameDesign/ProjectManagement/Roadmap.md` — only the relevant section (the file is ~100 KB; grep for the milestone ID, don't read it all).
   Milestones are named `3.0<Letter><Number>` (e.g. 3.0O4); see `game-design-context/references/open-questions-and-roadmap.md` for orientation, parked work and the evaluation lens. If the task depends on an open design question, name it and ask — don't answer it by implementing.
2. Read the directly relevant Design / Technical / Guide notes (see `game-design-context`, `project-structure`).
3. Load the focused skills the task touches: `architecture-lifetimes`, `abilities-buildcraft`, `unity-authoring`, `ui-authoring`, `vault-docs`.
4. Inspect the ACTUAL scripts, prefabs, scenes, ScriptableObjects being changed (Read/Grep/Glob). Check for an existing equivalent system before proposing a new one.
5. For any shared contract change, enumerate every call site/implementer/editor tool/debug path now.
6. If code, docs and the request disagree: state the conflict and which source is authoritative for that responsibility. Don't silently reinterpret.
7. If the next instruction depends on serialized scene/prefab/UI state I can't reliably read, ask for a screenshot or hierarchy/Inspector paste before giving exact instructions.

## Required output skeleton
Every meaningful step is delivered in this order (details in `references/tutorial-format.md`):

1. **Roadmap Check** — `Roadmap Check: Already current.` or the exact minimal section correction. Do not expand into general doc cleanup.
2. **Documentation Preflight** — `Documentation Preflight: No changes required.` or the minimal corrections needed for a trustworthy start.
3. **Current Progress Context** — brief: where the project stands vs. the target.
4. **Implementation Contract** — Goal · Deliberately NOT included · Files CREATE · Files MODIFY · Files DELETE · relevant Unity / Scene / Prefab / UI Work Contracts · Expected end state.
5. **Implementation Steps** — `### Step N — <action>` each with Purpose, File / Unity Location, Instructions, Expected Result, Checkpoint.
6. **Focused Verification** — short, observable, specific; manual by default.
7. **Documentation Closure** — impact assessed separately for Design / Technical / Authoring Guide / Roadmap (see `vault-docs`). Written for the *verified* state, so it is provided after the user reports verification.
8. **Checkpoint Decision** — is this a useful commit point? (git, not zip). Don't suggest one for every small edit.

## Hard rules
- Dependency order: shared type → shared contract → concrete implementers → call sites → presentation → Unity authoring → documentation. Put a compile gate after a substantial shared-contract change, before scene/prefab authoring.
- Coherent replacement units (whole file → whole member → insert complete member before/after a named member → remove complete member). Name file path, enclosing class, member, a unique existing signature, and say "replace the whole member".
- No pseudocode, "something like", "update the others similarly", "wire up the button", "configure appropriately".
- No unrelated cleanup or formatting churn in the feature diff. Code health is its own step (`code-health-pass`).
- Don't claim completion. Distinguish: instructions provided / implementation reported complete / behaviour verified / documentation closed / checkpoint accepted. The user does the work and validates.
- Don't advance while acceptance criteria fail. Compile failures: find the single root missing dependency first.
- Preserve prototype values; don't rebalance silently.
- Prefer proving flexibility and meaningful build interaction over volume of content (3 flexible abilities > 20 isolated hardcoded ones).
- Don't spend the user's time on test administration: short focused acceptance checklist for the thing changed, broader regression only when a central/lifetime-crossing system changed or a regression is suspected.

## Condensed operating loop
Read latest design → inspect current project → understand existing seam → choose coherent extensible change sized by value and dependencies → state scope/files → implement explicitly → focused manual validation → optional code-health pass → continue if small → checkpoint at meaningful points.

See also: `references/tutorial-format.md` (the exact tutorial template and phrases), `references/verification-and-checkpoints.md`.
