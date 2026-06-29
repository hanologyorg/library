# TODO-02: Annotation Target Model

## Problem

`AnnotationTarget` is a discriminated union in `types.ts:201-205`:

```typescript
export type AnnotationTarget =
  | { type: 'marker'; markerId: number }
  | { type: 'title' }
  | { type: 'full' }
  | { type: 'verse'; line: number; char: number; end?: number }
```

Target handling is duplicated across:
- `parser.ts:341-369` — parses 4 syntax forms into targets
- `pipeline.ts:20-46` — `entryToRange` switches on target type
- `serializer.ts:205-240` — `serializeTarget` switches on target type
- `serializer.ts:205-212` — `targetSortKey` switches on target type
- `validator.ts:361-393, 409-431, 433-449` — multiple validators switch on target type

New target types (text-quote) would require editing all 5 locations. This violates OCP and DRY.

## Solution

Extend `AnnotationTarget` with text-quote types and create a `TargetModel` abstraction that centralizes target operations.

### Extended Target Type

```typescript
export type AnnotationTarget =
  // --- Inline marker reference (existing) ---
  | { type: 'marker'; markerId: number }

  // --- Direct position reference (existing) ---
  | { type: 'verse'; line: number; char: number; end?: number }

  // --- Special targets (existing) ---
  | { type: 'title' }
  | { type: 'full' }

  // --- External text-quote references (NEW) ---
  | { type: 'text'; quote: string; verseHint?: number }  // @[quote] or @N[quote]
  | { type: 'verse-all'; line: number }                   // @v:N (entire verse)
```

### Target Operations (SRP module)

Create `src/model/target.ts` with pure functions that operate on targets:

```typescript
// Sorting key for canonical ordering
export function targetSortKey(target: AnnotationTarget): [number, number, number]

// Category for validation dispatch
export type TargetCategory = 'marker' | 'position' | 'text' | 'special'
export function targetCategory(target: AnnotationTarget): TargetCategory

// Whether this target requires resolution against a primary document
export function requiresResolution(target: AnnotationTarget): boolean
```

## Files Changed

| File | Change |
|------|--------|
| `src/types.ts` | Add `'text'` and `'verse-all'` to `AnnotationTarget` union |
| `src/model/target.ts` | **NEW** — target operations |
| `src/index.ts` | Export new target types and operations |

## Acceptance Criteria

- [ ] `AnnotationTarget` includes `'text'` and `'verse-all'` variants
- [ ] `targetSortKey` handles all 6 target types
- [ ] `requiresResolution({ type: 'text', quote: 'x' })` returns `true`
- [ ] `requiresResolution({ type: 'marker', markerId: 1 })` returns `false` (resolved by marker table lookup, not text search)
- [ ] `requiresResolution({ type: 'title' })` returns `false`
- [ ] All existing tests pass (no behavior change for existing types)
