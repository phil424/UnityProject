---
paths:
  - "Assets/Playground/**/*.cs"
---

# C# conventions (project-owned code)

- Compact, conventional Visual Studio / Rider-style C#. Signatures and calls stay horizontal; compact trivial guards; ordinary assignments on one line; group logical blocks. No one-argument-per-line unless the formatter forces it.
- Csharpier is the formatter (`printWidth: 200`, 4 spaces). Workflow: write → `dotnet csharpier <file>` → compile. Accept its output; never hand-reformat it to match instruction text.
- Keep explicit braces where lifecycle-critical scope must be unmistakable.
- Don't reformat unrelated files during feature work. Never restyle third-party / package / imported asset code.
- Don't preserve obsolete runtime compatibility APIs only to support retired test code (there is no standing test assembly).
- Gameplay/runtime code must not depend on `Tools/` (developer tooling) or `Presentation/` implementations. Tools and presentation may consume runtime.
- Runtime code must not depend on `UnityEditor` tooling.
- UI buttons request actions (e.g. ability activation); they never contain the gameplay logic. Reward cards request reward application; they never mutate stats directly. Debug tools may trigger gameplay but must not be a required gameplay path.
- Adding a stat/enum value/effect type needs a concrete gameplay consumer. No giant universal stat or effect enums, no per-character special cases where a generic seam fits.
- Prefer composition, data-driven behaviour (ScriptableObject definitions) and small explicit seams over manager classes.
- When changing a shared contract (constructor/method signature, event/delegate, abstract member, interface, shared enum/data type): find ALL call sites, subclasses/implementers, editor/Workshop tooling, debug paths and runtime paths first, and put every affected file in the instruction scope.
