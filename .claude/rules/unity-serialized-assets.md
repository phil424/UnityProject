---
paths:
  - "**/*.unity"
  - "**/*.prefab"
  - "**/*.asset"
  - "**/*.meta"
---

# Unity serialized assets (scenes, prefabs, ScriptableObject assets, .meta)

- These files are read-only reference for me. Read them to inspect real hierarchy, component values and references; do not edit them (tutorial mode) and never suggest hand-editing YAML or `.meta` files.
- Preserve GUIDs: assets are moved/renamed through Unity's Project window so `.meta` GUIDs stay attached. Never recreate an asset just to move it.
- Distinguish the C# definition class (e.g. `PartyMemberDefinition.cs` defines fields) from the actual asset instance (e.g. `WarriorDefinition.asset` holds the values). Inspect the actual asset before telling the user where a serialized value will appear.
- When duplicating a scene/prefab object in instructions, list inherited components, callbacks and references to remove / keep / change. Duplicates don't have safe default wiring.
- When giving Inspector values distinguish: explicitly set / preserve existing / leave Unity default / not applicable.
- Scene-owned containers stay scene-owned; shared widgets travel between scenes as prefab instances, never by copying scene hierarchy.
- Preserve scene-specific active state; a temporarily enabled panel must not be saved enabled.
- Do not delete/recreate a subtree that a controller references. Edit in place, or list every invalidated reference and rewire it; no `None` / `Missing` may remain.
