# TODO-06: Target Serializer Module

## Problem

Target serialization is in `serializer.ts:230-240` (`serializeTarget`). It handles 4 target types. New target types (text-quote, verse-all) need serialization support.

Also, `targetSortKey` (serializer.ts:205-212) duplicates the type switch.

## Solution

Extract target serialization into a dedicated module, using the target operations from TODO-02.

### Design

```typescript
// src/serializer/target-serializer.ts

export function serializeTarget(target: AnnotationTarget): string

// Internal serializers
function serializeMarkerTarget(target: MarkerTarget): string   // {N}
function serializeVerseTarget(target: VerseTarget): string     // @verse:N:C-E
function serializeTextTarget(target: TextTarget): string       // @[quote] or @N[quote]
function serializeVerseAllTarget(target: VerseAllTarget): string // @v:N
function serializeTitleTarget(): string                         // @title
function serializeFullTarget(): string                          // @full
```

### Serialization Rules

| Target Type | Output Syntax |
|---|---|
| `marker` | `{N}` |
| `verse` (no end) | `@verse:N:C` |
| `verse` (with end) | `@verse:N:C-E` |
| `text` (no hint) | `@[quote]` |
| `text` (with hint) | `@N[quote]` |
| `verse-all` | `@v:N` |
| `title` | `@title` |
| `full` | `@full` |

### Round-Trip Guarantee

`serializeTarget(parseTarget(output).target) === output` for well-formed targets.

For text targets with a `verseHint`, we prefer the simpler `@[quote]` form when possible (hint becomes a comment to the serializer, not always emitted). But for ambiguity-safe serialization, always emit the hint. Decision: **always emit the hint if present** to preserve information.

## Files Changed

| File | Change |
|------|--------|
| `src/serializer/target-serializer.ts` | **NEW** — the target serializer |
| `src/serializer.ts` | Replace inline `serializeTarget` with import; replace `targetSortKey` with `target.targetSortKey` from model |
| `src/index.ts` | Export `serializeTarget` |

## Acceptance Criteria

- [ ] `serializeTarget({ type: 'marker', markerId: 1 })` → `'{1}'`
- [ ] `serializeTarget({ type: 'text', quote: '多桂' })` → `'@[多桂]'`
- [ ] `serializeTarget({ type: 'text', quote: '多桂', verseHint: 3 })` → `'@3[多桂]'`
- [ ] `serializeTarget({ type: 'verse-all', line: 5 })` → `'@v:5'`
- [ ] `serializeTarget({ type: 'title' })` → `'@title'`
- [ ] Round-trip: parse → serialize → parse produces identical target
- [ ] Unit tests for all target types
- [ ] Existing serializer tests pass
