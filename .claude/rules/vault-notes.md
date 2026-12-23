---
paths:
  - "Assets/GameDesignVault/**/*.md"
---

# GameDesign vault notes

The vault is part of the project's source of truth. Before changing or advising on documentation, invoke the `vault-docs` skill.

- Keep responsibilities separate: **Design** = what the game should be; **Technical** = how it is structured and why; **Guides** = how the approved workflow is used.
- Status vocabulary: **Confirmed** (actively designed around), **Working** (current preferred, revisable), **Exploratory** (preserved idea, not a requirement), **Deprecated** (history only). Never quietly promote Exploratory to a requirement.
- Documentation describes the **verified** implementation, not the plan. Remove stale future tense, resolved limitations, obsolete names, superseded ownership descriptions.
- Edit unit = one complete headed section (replace / insert / delete). Whole-document replacement when many sections are stale. Give: document path, exact heading, operation, boundary (next equal-or-higher heading), complete Markdown.
- `Archive/` is not design authority. `Core Instructions - Always Follow.md` must stay small and stable: no current milestone, roadmap status, content lists or chat handoff material.
- `Roadmap.md` is only updated when the matching outcome has actually been verified.
- Don't create new rule monoliths; focused rulebooks live in `Development Rules/`.
- `Untitled.md` in the vault root is an unrelated scratch note (character backstory); ignore it for rules purposes.
