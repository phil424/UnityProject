---
name: unity-authoring
description: Rules for Unity Editor instructions and designer-facing authoring in MiniCrawler. Use when a task changes scenes, prefabs, ScriptableObjects, Inspector wiring, designer tooling / Editor windows / Content Workbench / Encounter Workshop / Region authoring, OnValidate, or authoring hierarchy. Also use whenever writing literal Unity Editor click-by-click steps.
---

# Unity authoring

Canonical: `Development Rules/Unity Authoring.md`. For player-facing UI also load `ui-authoring`.

## Editor instructions are literal
Assume the user needs every Editor action spelled out:
```
Select X → Right-click → Choose UI → Panel → Rename it Y → Add Component → Z → Drag A into field B → Save prefab
```
Don't skip object creation or reference assignment. Show the expected hierarchy as a tree. State the scene/prefab to open, the exact parent, final name, sibling position, required components, components/callbacks to remove (when duplicating), actual Inspector values, and what to save.
Distinguish C# definition class (fields) from asset instance (values), e.g. `PartyMemberDefinition.cs` vs `WarriorDefinition.asset`. **Inspect the actual asset** (read the `.asset` YAML read-only) before saying where a serialized value appears.

## Editor validation must not obstruct authoring
- `OnValidate()` may sanitise simple scalars. It must **not** shrink, reorder, delete or null-strip designer-authored collections, remove temporary null slots from a list being expanded, delete references, or rewrite authored topology (Unity calls it repeatedly during editing).
- Pattern: author → inspect → **report** problems. Never author → silently mutate.
- If cleanup is useful, expose an explicit designer action (`Clean Safe Issues`).
- Validation is non-destructive; manual Inspector editing stays available as an escape hatch.

## Authoring ergonomics
- Hierarchy expresses ownership; auto-discover child components when ownership is unambiguous.
- Don't require one object to be referenced in several arrays. One primary authoring root per ordinary gameplay concept.
- Don't create separate GameObjects just because two runtime concepts are separate classes.
- If authoring one ordinary concept means chasing references across unrelated objects, reassess the authoring surface before adding features.
- Runtime stays modular; the authoring experience stays coherent.
- Keep advanced escape hatches only for a concrete need.

## Progressive disclosure in designer tools
Organise tools around the designer's *task* (Route Layout / Ambient Life / Encounter Placement), not around every runtime system. Show only actions relevant to the current task + selection; few primary actions; contextual actions rather than permanently-disabled controls; hide advanced metadata/repair until requested; short labels + tooltips over permanent paragraphs; healthy validation compact; detailed diagnostics only when problems exist or on request. Designer-facing names may differ from runtime names (`AmbientRouteNode` → "Route Point"). Create internal structure automatically through normal authoring actions; never make the designer run setup/repair before the common workflow works. Generated objects remain manually editable. Runtime code must never depend on the editor tooling.

## Numeric authoring controls (internal tools)
Meaningful numeric values: label + slider + direct numeric field. Sliders snap to a domain increment (distance 0.25 m, broad timing 0.25 s, fine spawn spacing 0.05 s, integers whole). Direct entry may fall between snaps. Don't rebuild the text from the parsed value every frame while the field is focused; normalise after editing.

## Existing tooling to extend rather than duplicate
Content Workbench (`Tools → MiniCrawler → Content Workbench`: Abilities / Character Mastery / Run Rewards), Encounter Workshop (Draft → Replay, Definition export), Region authoring windows (`RegionAuthoringWindow`, `EncounterPlacementWindow`). Check `Technical/Encounters/Encounter Workshop.md` and `Guides/How-To/` before inventing a new tool; if a designer-facing workflow changes, the matching guide must change too (`vault-docs`).

## Housekeeping moves
Move/rename assets through Unity's Project window to preserve GUIDs. Folder moves don't require namespace changes. Moves are behaviour-preserving: move → compile → validate → continue.
