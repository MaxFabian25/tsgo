---
"@effect/tsgo": patch
---

Keep the `missedPipeableOpportunity` diagnostic but skip “Convert to pipe style” when a later data-first argument could change if evaluated earlier. For example, converting `Option.map(Option.flatMap(value, f), makeG())` would call `makeG()` before `f` runs.
