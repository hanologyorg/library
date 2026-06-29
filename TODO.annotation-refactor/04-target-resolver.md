# TODO-04: Target Resolver

## Problem

Target resolution is scattered:
- `parser.ts:506-511` — marker target validation (in `parsePiece`)
- `pipeline.ts:20-46` — `entryToRange` resolves marker/verse/title/full to `OutputRange`
- `pipeline.ts:487-491` — missing marker returns fallback title range (silently hides errors)

Text-quote targets (`@[text]`) need a new resolution path that searches the primary text.

## Solution

Create a `TargetResolver` that centralizes all target resolution logic.

### Design

```typescript
export interface ResolvedTarget {
  readonly verseIndex: number    // -1 for title/full
  readonly charStart: number
  readonly charEnd: number       // exclusive
  readonly scope: 'title' | 'verse'
}

export class TargetResolver {
  constructor(
    private readonly markers: MarkerTable,
    private readonly textIndex: TextIndex,
    private readonly textBlocks: readonly TextBlock[],
  )

  // Resolve any target to a concrete range.
  // Throws TargetResolutionError on failure (missing marker, ambiguous text, etc.)
  resolve(target: AnnotationTarget): ResolvedTarget

  // Resolve without throwing; returns undefined on failure (for validation)
  tryResolve(target: AnnotationTarget): ResolvedTarget | undefined
}

export class TargetResolutionError extends Error {
  constructor(
    message: string,
    readonly target: AnnotationTarget,
    readonly reason: 'missing-marker' | 'ambiguous-text' | 'unresolved-text' | 'invalid-verse'
  )
}
```

### Resolution Rules

| Target Type | Resolution |
|---|---|
| `marker` | Look up `markers.get(markerId)`. If not found → `missing-marker` error. |
| `verse` | Validate `line` within textBlocks range, `char`/`end` within block. If invalid → `invalid-verse` error. |
| `text` | Use `textIndex.resolveUnique(quote, verseHint)`. If 0 matches → `unresolved-text`. If >1 matches without hint → `ambiguous-text`. |
| `verse-all` | Look up `textBlocks[line]`. If out of range → `invalid-verse`. Otherwise `[0, text.length)`. |
| `title` | Return `{ scope: 'title', verseIndex: -1, charStart: 0, charEnd: 1 }`. |
| `full` | Return `{ scope: 'title', verseIndex: -1, charStart: 0, charEnd: 0 }`. |

### Error Handling

`pipeline.ts:28-29` currently silently returns a fallback for missing markers. The resolver should **report the error** instead. Pipeline can catch `TargetResolutionError` and decide to skip or warn — but it should NOT silently produce wrong output.

## Files Changed

| File | Change |
|------|--------|
| `src/resolver/target-resolver.ts` | **NEW** — the resolver |
| `src/pipeline.ts` | `entryToRange` delegates to resolver when available; keep existing as fallback |
| `src/index.ts` | Export `TargetResolver`, `ResolvedTarget` |

## Acceptance Criteria

- [ ] `TargetResolver` resolves all 6 target types
- [ ] `resolve({ type: 'marker', markerId: 1 })` throws if marker 1 doesn't exist
- [ ] `resolve({ type: 'text', quote: '南山經' })` resolves to correct position
- [ ] `resolve({ type: 'text', quote: 'ambiguous' })` throws `TargetResolutionError` with reason `ambiguous-text`
- [ ] `tryResolve` returns `undefined` instead of throwing
- [ ] `ResolvedTarget` has `charEnd` as exclusive (slice-compatible)
- [ ] Unit tests for all 6 target types + all 4 error reasons
