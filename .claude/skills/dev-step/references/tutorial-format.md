# Tutorial format — template and phrasing

Source: vault `Workflow and Validation.md` (Mandatory Implementation Tutorial Format, Code Instructions Must Be Explicit) and `Core Instructions - Always Follow.md` (Instruction Quality Contract).

## Audience
Write for a beginner-followable, hands-on tutorial grounded in the inspected project. Don't assume the user knows which menu, Inspector field, hierarchy object or code block an abbreviated instruction refers to. Don't sacrifice executable detail to keep a response short; prefer many small individually verifiable steps over dense numbered paragraphs.

## Skeleton

```
Roadmap Check: Already current.
Documentation Preflight: No changes required.

## Current Progress Context
<2-4 sentences>

## Implementation Contract
- Goal:
- Deliberately NOT included:
- Files CREATE:
- Files MODIFY:
- Files DELETE:
- Unity / Scene / Prefab / UI Work Contract: <when relevant>
- Expected end state:

## Implementation Steps

### Step 1 — <descriptive action>
**Purpose**  what and why
**File / Unity Location**  full project-relative path or exact hierarchy path
**Instructions**  literal operations in order
**Expected Result**  what should exist / compile / appear
**Checkpoint**  focused check before continuing

...

## Focused Verification
- [ ] observable result 1
- [ ] observable result 2

## Documentation Closure   (after user reports verification)
Design impact / Technical impact / Authoring Guide impact / Roadmap impact

## Checkpoint Decision
```

## Code step content
For every code change: (1) exact class and method; (2) show the current code to find (unique signature or opening block); (3) say whether it is insert / replace / delete; (4) complete paste-ready replacement; (5) every other affected call site; (6) expected final structure when useful. A partial block must be labelled: complete method / complete class / replacement block / insertion. Never present an incomplete method as a complete replacement.

Example of good wording:
> In `RunDirector.cs`, replace the complete `TryRerollPendingReward()` method with: …
> Immediately after the complete `Refresh()` method, insert this complete `RefreshRerollPresentation()` method: …

Avoid: "change line A, then find another line lower down, then add these two lines near the end."

## Unity Editor step content
1. Name the scene or prefab to open. 2. Identify the exact hierarchy object. 3. Literal menu/creation actions (`Right-click parent → UI → Panel`, `Add Component → Z`, `Drag A into field B`). 4. Required component settings with actual values. 5. All serialized references and UnityEvents. 6. What to save and where. Show the expected hierarchy as a tree when helpful.

## Documentation step content
Per `vault-docs`: document path, exact heading, replace/insert/delete, boundary, complete Markdown.

## Banned phrases unless immediately followed by full explicit detail
"something like this", "behaviour equivalent to", "update the other methods similarly", "wire up the button", "configure the layout appropriately", "repeat for the remaining calls", "create a text object / panel / UI object".

## Step granularity
One coherent operation (or tightly related set) per step; substeps for complex operations. For substantial UI work, separate hierarchy construction, reference wiring, layout configuration, visual styling, runtime validation.
