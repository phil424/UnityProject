---
name: code-health-pass
description: Optional small legacy-cleanup step for MiniCrawler - bring one project-owned C# file up to current compact style and readability without changing behaviour. Use at the end of a milestone/lettered slice, or when the user asks for a code health pass, cleanup, tidy, formatting or modernising of an old file.
---

# Code Health Pass

Canonical: bottom of `Development Rules/Workflow and Validation.md`. It is its **own** small housekeeping step using the normal `dev-step` structure — never mixed into a feature diff.

## When
Optionally after a milestone or coherent slice, once feature validation has passed. **Skip** when: the milestone was unusually risky; there's no worthwhile low-risk candidate; cleanup would obscure an important gameplay diff; context is insufficient to verify behaviour safely.

## Scope (default)
- **One** project-owned legacy source file. Preserve runtime behaviour. No new gameplay. No architecture redesign (scope separately). Don't cascade into neighbouring files for style consistency.
- Never touch third-party, package or imported-asset code.
- If a genuine architectural problem appears, record it or scope it as future work.

## Candidate selection (in order)
1. old project-owned files not modernised since early development
2. files with especially poor / vertically-exploded formatting
3. files repeatedly encountered in normal development
4. small stable files where behaviour-preserving cleanup is easy to verify
5. larger architectural files only if responsibilities are well understood
Tie → prefer the older file. Use `git log` age to judge.

## Allowed changes
Format to compact C# (run csharpier); remove obsolete formatting patterns; simplify awkward local code; rename misleading names **only** when clearly behaviour-preserving (check serialized fields — renaming a serialized field breaks Inspector data; use `[FormerlySerializedAs]` or don't rename); remove obviously dead local code when safe and verified; small readability wins; align with current Development Rules.
Style target: ordinary clean readable C#, not maximal compression — horizontal signatures/calls, compact trivial guards, grouped logical blocks, explicit braces where lifecycle scope matters.

## Validation
Proportional: must compile + one focused manual check of the behaviour the file owns. No full regression for a readability pass. Then offer a commit point.
