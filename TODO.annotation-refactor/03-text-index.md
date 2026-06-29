# TODO-03: Text Search Index

## Problem

When annotations use external text-quote references (`@[quote]`), the parser must resolve the quoted text to a specific verse + character range. This requires searching the primary text for exact matches.

Naive approach (search every annotation against the full text) is O(n*m) — too slow for large texts.

## Solution

Build a `TextIndex` data structure that pre-indexes all text blocks for fast lookup.

### Design

```typescript
export interface TextIndexEntry {
  readonly verseIndex: number
  readonly charStart: number
  readonly charEnd: number    // exclusive
}

export class TextIndex {
  private readonly entries: TextIndexEntry[]

  constructor(textBlocks: TextBlock[])

  // Find all occurrences of `quote` in the indexed text
  findAll(quote: string): readonly TextIndexEntry[]

  // Find the unique occurrence, or throw if ambiguous/missing
  resolveUnique(quote: string, verseHint?: number): TextIndexEntry

  // Check if a target is resolvable
  canResolve(target: AnnotationTarget): boolean
}
```

### Algorithm

1. **Index construction** (O(n)): Walk all text blocks, concatenate into a searchable string with offset tracking.
2. **Lookup** (O(m*k) where m = quote length, k = number of occurrences): Scan for exact matches. Classical Chinese quotes are typically 2-12 characters, so this is fast.
3. **Disambiguation** with `verseHint`: If the quote appears in multiple verses, filter to those matching the hint.

### Performance

For shanhaijing chapter 1: ~150 text blocks, ~3,000 characters total, ~150 annotations.
- Index build: O(3000) — single pass
- Per-annotation resolve: O(3000) worst case (full scan), but typical quote is 4-8 chars and matches in O(quote_length * text_length/256) using simple string search

A more advanced approach (suffix array) is not justified at this scale.

## Files Changed

| File | Change |
|------|--------|
| `src/resolver/text-index.ts` | **NEW** — the text index |
| `src/index.ts` | Export `TextIndex` |

## Acceptance Criteria

- [ ] `TextIndex` builds from a list of `TextBlock` objects
- [ ] `findAll('南山經')` returns all positions where 該 string appears
- [ ] `resolveUnique('南山經之首曰䧿山')` returns the single position
- [ ] `resolveUnique('多桂')` returns the position in the correct verse
- [ ] `resolveUnique('nonexistent', ...)` throws a descriptive error
- [ ] `resolveUnique(quote, verseHint=3)` filters to verse 3 only
- [ ] Performance: < 1ms per resolution for typical quote length
- [ ] Unit tests for all cases
