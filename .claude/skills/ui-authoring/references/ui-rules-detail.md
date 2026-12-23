# UI authoring — detail and worked examples

Source of truth: `Assets/GameDesignVault/GameDesign/Development Rules/UI Authoring.md`. Read it directly for edge cases; this file holds the worked examples that are most often needed.

## Example — repeated composite widget
```
EncounterList
├── EncounterSlot0   (EncounterSlotView on root; owns Button, Symbol, Label)
├── EncounterSlot1
└── EncounterSlot2
```
Build `EncounterSlot0` completely → validate → duplicate for 1 and 2. A fixed-count Group expecting 3 Views that finds 1–2 reports an authoring error.

## Example — hierarchy migration (must be written this explicitly)
Current:
```
RewardWindow
└── PendingRewardSection
    ├── RewardTitle
    └── OfferRoot
```
Target:
```
RewardWindow
├── Header
│   └── RewardTitle
├── OfferRoot
└── Footer
```
Instructions must say: move `RewardTitle` into `Header`; move `OfferRoot` directly under `RewardWindow`; delete `PendingRewardSection` once empty; verify `PendingRewardsUI.offerRoot` still references `OfferRoot`.

## Example — don't add a duplicate container
If `PendingRewardsUI.offerRoot → RunUpgradeOfferRoot` and cards instantiate beneath it, prefer `RewardWindow → RunUpgradeOfferRoot`, not `RewardWindow → CardArea + RunUpgradeOfferRoot`, unless the wrapper has a separately required layout responsibility.

## Example — layout axis contract
Child `LayoutElement.PreferredHeight = 58` requires parent `VerticalLayoutGroup → Control Child Size → Height = On`. If Control Child Size is off for an axis, the child's RectTransform owns that axis. Use exactly one model per axis:
- LayoutGroup controls axis + LayoutElement supplies preferred/flexible size, **or**
- LayoutGroup doesn't control the axis + RectTransform supplies manual size.
Example ownership statement: RewardWindow VerticalLayoutGroup → vertical ordering of Header/OfferRoot/Footer; OfferRoot HorizontalLayoutGroup → horizontal placement of cards; Reward Card LayoutElement → preferred card footprint.

## Example — transient UI lifetime
Encounter announcements belong to the current Level/Region runtime → clear on `StageDirector.LevelCleared`. Each announcement is its own short-lived View inside a layout-driven feed (stackable; later events don't erase earlier ones; unscaled UI time). Transient presentation must not survive into a new gameplay lifetime unless persistence is explicitly designed.

## Example — scene-specific active state
`StrategicEncounterPanel` may be active in normal expedition play but deliberately inactive in the Encounter Workshop. Instructions end with the expected active state for every scene-specific panel touched.

## Complete TMP block template (paste into steps)
```
Text:            <authored/placeholder>
Font Size:       <n>        Auto Size: OFF/ON
Font Style:      <Normal/Bold/…>
Alignment:       Horizontal <Left/Center/Right>   Vertical <Top/Middle/Bottom>
Wrapping:        ON/OFF     Overflow: <Truncate/Ellipsis/Overflow/…>
Raycast Target:  ON/OFF
LayoutElement:   Preferred W/H <n>, Flexible W/H <n> (or "none")
```

## Complete LayoutGroup block template
```
Padding L/R/T/B: <n>        Spacing: <n>
Child Alignment: <…>
Control Child Size:  Width ON/OFF   Height ON/OFF
Force Expand:        Width ON/OFF   Height ON/OFF
Owns: X pos <obj>, Y pos <obj>, Width <obj>, Height <obj>
```

## Validation list (UI-heavy changes)
Canvas reference resolution + one other aspect ratio; no accidental overlap; nothing important outside its parent; readable hierarchy; correct scaling; critical symbols render without font fallback; high-level controllers have no `None`/`Missing`; intended active states restored; for runtime-generated UI — verified in Play Mode with real data.
