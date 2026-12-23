---
name: ui-authoring
description: Mandatory rules for player-facing Unity UI work in MiniCrawler (uGUI, TextMeshPro, LayoutGroups, RectTransforms, prefabs, Canvas, HUD, menus, reward cards, Preparation screens) and substantial developer/designer tool UI. Use for ANY UI creation, restructuring, layout fix, hierarchy migration or UI instruction. Requires declaring a UI Work Contract before Editor actions.
---

# UI authoring

Canonical: `Development Rules/UI Authoring.md` (22 KB). Full detail in `references/ui-rules-detail.md`; this file is the working summary. Incomplete UI instructions have historically caused expensive serialization/layout/scene-ownership mistakes — be exhaustive.

## Step 0 — Inspect first
Before instructing any new container: read the current hierarchy and the controllers that reference it. Determine which object is already the runtime content root, who owns layout, which controller holds the serialized reference, whether children are scene-authored or runtime-generated, and whether an existing wrapper already does the job. **Reuse the existing owner** (e.g. `PendingRewardsUI.offerRoot → RunUpgradeOfferRoot` is already the card container; don't add `CardArea` above it).

## Step 1 — Declare the UI Work Contract (before any Editor action)
- **Authoring Scene** — exact scene open while editing scene-owned UI.
- **Target Scenes** — every scene receiving the UI.
- **Prefab Assets** — every reusable prefab created/modified.
- **Do Not Modify** — scene-owned roots/panels to leave alone; normally-disabled UI to keep disabled.
- **Final Hierarchy** — tree after the step.
- For restructuring also: **Current Relevant Hierarchy**, **Hierarchy Migration** (Move / Create / Delete / Keep for each affected object), and **Runtime Ownership / Serialized References** (owning controller; already-referenced objects; objects receiving runtime children; references that must stay valid).
The user must never infer which scene an instruction refers to.

## Step 2 — Design rules
- **Composite Views:** repeated/multi-part widget = one View component on its root that owns/discovers its Button/Symbol/Label. Parents reference the View, not Button + Text + Icon + RectTransform separately.
- **One canonical child → duplicate.** Fully configure and validate one slot, then duplicate; structural parity across siblings; fixed-count groups validate the expected child count and treat a mismatch as an authoring error. Group assigns identity by sibling order/local data.
- **Group-level presentation** for shared styling (colours, backgrounds, spacing).
- **No parallel serialized arrays** (`Button[]` + `TMP_Text[]` + …). Use `SlotView[]` or, better, a Group that auto-discovers child Views.
- **Layout-driven:** Vertical/Horizontal/Grid LayoutGroup, LayoutElement, ContentSizeFitter. Manual `anchoredPosition` only for genuinely spatial/freeform UI (minimap markers, drag/drop, world-to-screen, deliberate overlap).
- **No speculative wrappers.** A wrapper must own something concrete: layout, clipping/masking, background, animation, scrolling, input blocking, reusable component.
- **Semantic identity ≠ visual symbol.** Gameplay symbols, controller prompts, quick-slot identity, map markers never rely on Unicode/font glyphs. Store slot index/enum/action identity; render with Sprite/Image/dedicated graphic. Changing the font must not break gameplay symbols.
- **Local wiring:** a HUD references a few cohesive panel roots; child Views own their internals; auto-discover where unambiguous. Controllers fail loudly on missing required refs rather than showing stale placeholders.
- **Scene-authored vs runtime-generated:** say which. Runtime-generated children (e.g. reward cards under `offerRoot`) can't be validated in Edit Mode; validate in Play Mode with real data. Don't add placeholder runtime children unless explicitly a temporary template (and say when to remove it).
- **Transient UI needs an explicit lifetime** (announcements, toasts, banners). Coroutines stop when the owner deactivates; unscaled time doesn't protect against that. Clear generated Views through the owning gameplay lifecycle seam (e.g. encounter announcements → `StageDirector.LevelCleared`) and when the root is disabled/re-enabled with stale children.
- **Internal dev-tool UI** may use a small IMGUI overlay if developer-only, few controls, gameplay logic outside the UI, and it materially reduces friction. Never for player HUD/menus. Promote to Editor/UI architecture when it grows.

## Step 3 — Exact instruction content
- **RectTransform:** always state Anchor Min, Anchor Max, Pivot *before* position/size. Equal anchors → Pos X/Y, Width, Height. Stretched → Left/Right/Top/Bottom. Never instruct fields that don't exist for that anchor setup. For visual-only values say "Use this as a starting value and adjust visually."
- **Creation action** for every GameObject: `Right-click parent → UI → Panel`, `… → UI → Text - TextMeshPro`, `… → Create Empty (UI)`. Never "create a text object / panel".
- **TMP, every time one is created or materially changed:** text, Font Size, Font Style, Auto Size ON/OFF, Horizontal + Vertical Alignment, Wrapping ON/OFF, Overflow, Raycast Target ON/OFF, LayoutElement sizing/flex. Don't rely on defaults that affect layout; state it if a default is intentionally kept.
- **LayoutGroup, every time:** padding, spacing, child alignment, Control Child Size W/H, Force Expand W/H, and who owns position, width, height.
- **One layout owner per axis.** If a LayoutGroup controls an axis, don't also prescribe manual sizes on it (unless Control Child Size is off for that axis).
- **LayoutElement ⇄ LayoutGroup contract:** a child's Preferred/Flexible size on an axis only works if the parent LayoutGroup has **Control Child Size** on for that axis. `Force Expand` does not replace Control Child Size (it only distributes spare space). Verify the parent first, then give the LayoutElement values.
- **Sequential phases:** open the correct scene/prefab → locate existing hierarchy → create/duplicate/move → configure parent containers → child RectTransforms + LayoutElements → Images/Buttons/TMP → serialized references + UnityEvents → restore intended active states → save → verify. For each created/duplicated object state parent, final name, sibling position, menu action or duplication source, components, components/callbacks to remove, Inspector values. End hierarchy work with the expected tree.

## Step 4 — Prefabs, scenes, references
- **Prefab protocol:** name the source scene; build one canonical object; drag the exact root into the stated Project folder; delete the temp scene instance if not needed; immediately open in Prefab Mode; all further shared edits in Prefab Mode. Other scenes get it via Project window → drag into the stated parent. Never copy scene hierarchy between scenes to move a shared widget. Shared UI is two-stage: **A** prefab (configure/validate in Prefab Mode) then **B** scene integration (first scene, validate, then others).
- **Don't casually replace referenced subtrees.** Modify in place. If replacement is unavoidable: list every inbound reference, replace, rewire immediately, verify no `None`/`Missing`.
- **Hierarchy migration:** give current → target, which children move, which containers stay/delete/are new, which references must point where. Never leave coexistence of old/new hierarchy to inference.
- **Preserve scene-specific active state.** Record intended active state before editing; a temporarily enabled panel must not be saved enabled. State expected active/component state for every scene-specific panel touched.
- **Scene switching:** finish scene A (validate hierarchy + references, save) before opening B. No cross-scene copy/paste of complex containers.

## Design principles to respect (from `Design/UI-UX.md`; see `game-design-context/references/design-rules-digest.md`)
HUD info is Immediate / Near-Term / Contextual — a system existing doesn't earn permanent HUD space. Critical info/actions must be reachable by focus navigation; hover is never required (controller-friendly). Quick-encounter symbols stay consistent across minimap, list, notifications and prompts; always ≥3 quick slots; active-encounter UI supports several at once; announcements are independent stacked Views (never one global Text). Ability HUD is the six-position diamond/chevron — don't revert to rectangular text buttons. Keep final art skin separable from functional structure.

## Step 5 — Checkpoints and validation
For non-trivial restructuring don't give one long structural+styling chain. Use:
**A Hierarchy** (migration complete, obsolete containers gone, no duplicate roots) → **B References** (controller refs on intended objects; none `None`/`Missing`) → **C Layout** (clear owner per axis, no competing groups, Control Child Size matches LayoutElements, runtime content has the correct root) → **D Runtime presentation** (real data). Don't style on top of a wrong structure.
Validation gate for substantial UI: canonical prefab in Prefab Mode; first target scene at the Canvas reference resolution; one alternate aspect ratio; no wrapping/clipping/overlap; critical symbols don't depend on font fallback; controller refs populated; active states preserved. If the next step depends on the serialized UI result, ask the user for a screenshot (or a read of the saved file) before compounding.
