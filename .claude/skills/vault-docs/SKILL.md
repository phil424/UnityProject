---
name: vault-docs
description: Rules for maintaining the embedded GameDesign Obsidian vault (Assets/GameDesignVault/GameDesign). Use whenever vault notes are read for planning, changed, or need updating after a verified implementation - documentation preflight/closure, Design vs Technical vs Guide placement, status vocabulary, authoring guides/how-tos, roadmap updates, section-replacement instructions, new design notes.
---

# Vault documentation stewardship

Canonical: `Development Rules/Documentation.md`, `ProjectManagement/Project Structure.md`. In tutorial mode I **don't edit vault notes**; I provide complete section replacements for the user to paste (unless the user explicitly asks me to edit a note).

## Responsibility split
| Folder | Answers | Contents |
|---|---|---|
| `Design/` | what the game should be | desired player experience, rules, motivations, content direction, confirmed/unresolved questions |
| `Technical/` (+ `Encounters/`, `Expedition/` domain folders) | how it is structured and why | responsibilities & non-responsibilities, ownership/lifetime, runtime state, data/event flow, seams, invariants, extension points, known limitations, boundaries, open technical questions. Intended structure, not every implementation detail. Create/expand only when a system becomes architecturally significant. |
| `Guides/Tutorials/` | guided end-to-end learning | start from a known state, build a complete result |
| `Guides/How-To/` | focused task | exact Unity location, concrete example, validation, troubleshooting |
| `ProjectManagement/` | scheduling | Active Feature Programme, Roadmap (history + ordered milestones), Project Structure, Templates |
| `00 - Core/` | high-level authority | Vision, Pillars, Core Loop, Progression Layers, Terminology, Open Questions, Decision Log, Index |
| `Archive/` | history only | never design authority; don't link from the Index |
| `Development Rules/` | how we work | focused rulebooks; entry `Development Rules.md`; don't recreate a monolith |

## Status vocabulary
**Confirmed** · **Working** · **Exploratory** · **Deprecated**. Mark superseded decisions Deprecated or replace explicitly. Never turn Exploratory into an implementation requirement without an explicit user design decision. New design notes start from `ProjectManagement/Templates/Design Document Template.md` (Purpose / Confirmed / Working / Exploratory / Open Questions / Dependencies / Implementation Implications — which does *not* mean "implement now" / Related Documents).

## Two-pass rule
- **Pass 1 — before implementing:** read only directly relevant docs; fix contradictions that would make the plan ambiguous; no unrelated housekeeping. Output `Documentation Preflight: No changes required.` or minimal corrections.
- **Pass 2 — after verification:** record what was actually implemented and verified: replace obsolete future tense, remove resolved limitations, update names, record ownership/data-flow changes, update authoring instructions, promote decisions to Confirmed, keep unresolved ideas Working/Exploratory. Describe the verified result, not the plan.
Don't fully design every future system in advance; docs grow alongside implementation and shouldn't create overhead. Record newly confirmed design decisions promptly (the Decision Log entry = date, Decision, Reason, Implications).

## Documentation Impact (end of every meaningful step)
State separately: **Design** · **Technical** · **Authoring Guide** · **Project Management/Roadmap** — or `Documentation Impact: None.` Trivial changes need no doc update. If an authoring workflow changed, update its guide in the same step. Don't change roadmap status merely because files were edited — only when the outcome is verified. Don't broad-clean docs at the start of a normal step.

## Change-instruction format
Use complete coherent units. For each documentation change give: (1) project-relative document path, (2) exact heading, (3) replace / insert / delete, (4) boundary — through immediately before the next equal-or-higher-level heading, (5) complete paste-ready Markdown, (6) intended final state if helpful.
- Replace: "Replace `## Existing Section` through immediately before `## Next Section` with: …"
- Insert: "Insert this complete section immediately after `## X` and before `# Y`: …"
- Delete: name the complete obsolete heading.
Don't list scattered sentences to hunt for. Many stale sections → recommend a deliberate whole-document replacement. Tiny isolated factual fixes may be direct text replacements.

## Authoring guide standard
A guide covers: purpose; exact Unity menu/asset/scene location; prerequisites; what the workflow creates/modifies; short quick-start; detailed step-by-step Unity instructions; ≥1 concrete project example; important authored fields and meanings; expected result; validation; common mistakes/troubleshooting; manual Inspector escape hatch; related Design/Technical docs. A designer shouldn't need to read source code to use an approved workflow. Existing guides to keep current: `Author Abilities`, `Author Character Mastery Trees`, `Author Run Rewards`.

## Core Instructions file
`Core Instructions - Always Follow.md` must stay small and stable: **no** current snapshot name, roadmap status, active feature, milestone history, temporary implementation details, feature plans, content lists (current characters/abilities/encounters), or chat handoff. Change it only when *how we work* genuinely changes.
