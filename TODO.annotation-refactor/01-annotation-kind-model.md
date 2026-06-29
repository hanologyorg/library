# TODO-01: Annotation Kind Taxonomy Model

## Problem

Annotation kind metadata is scattered across four files:
- `validator.ts:13-34` — `KIND_PARAMS` (required/optional params per kind)
- `validator.ts:44` — `KNOWN_KINDS` (set derived from KIND_PARAMS)
- `pipeline.ts:12-16` — `mapKind` (kind → output kind mapping)
- `serializer.ts:186-199` — `KIND_ORDER` (canonical ordering for output)

This violates DRY and SSOT. Adding a new kind requires editing 3-4 files.

## Solution

Create `src/model/annotation-kind.ts` as the **single source of truth** for all annotation kind metadata.

### Model Design

```typescript
export interface AnnotationKindSpec {
  readonly kind: AnnotationKind
  readonly outputKind: string          // mapped kind for pipeline output
  readonly displayOrder: number        // canonical ordering for serializer
  readonly params: {
    readonly required: readonly string[]
    readonly optional: readonly string[]
  }
}

export class AnnotationKindRegistry {
  private readonly specs: ReadonlyMap<string, AnnotationKindSpec>

  static readonly DEFAULT: AnnotationKindRegistry  // built-in kinds

  get(kind: string): AnnotationKindSpec | undefined
  has(kind: string): boolean
  allKinds(): readonly string[]
  mapToOutput(kind: string): string
  sortByDisplayOrder(kinds: string[]): string[]
  requiredParams(kind: string): readonly string[]
  optionalParams(kind: string): readonly string[]
}
```

### Design Decisions

1. **Immutable**: `AnnotationKindRegistry` is constructed once; specs are `readonly`.
2. **Open/Closed**: New kinds added by extending the specs map at construction, not by editing methods.
3. **Single consumer**: validator, serializer, pipeline all import the same `DEFAULT` instance.
4. **Extension point**: Custom registries can be constructed with additional kinds (e.g., future `skqs-variant` family).

## Files Changed

| File | Change |
|------|--------|
| `src/model/annotation-kind.ts` | **NEW** — the model |
| `src/types.ts` | Remove `VALID_NATURES` export? No — natures are separate. Keep kind-related stuff. |
| `src/validator.ts` | Replace `KIND_PARAMS`, `KNOWN_KINDS` with `AnnotationKindRegistry.DEFAULT` |
| `src/pipeline.ts` | Replace `mapKind` with `registry.mapToOutput` |
| `src/serializer.ts` | Replace `KIND_ORDER` with `registry.sortByDisplayOrder` |
| `src/index.ts` | Export `AnnotationKindRegistry`, `AnnotationKindSpec` |

## Acceptance Criteria

- [ ] `AnnotationKindRegistry.DEFAULT` provides all currently-known kinds
- [ ] `mapToOutput('pron')` returns `'pronunciation'`
- [ ] `mapToOutput('meaning')` returns `'semantic'`
- [ ] `sortByDisplayOrder(['commentary', 'fanqie', 'meaning'])` returns `['fanqie', 'meaning', 'commentary']`
- [ ] `requiredParams('fanqie')` returns `['upper', 'lower']`
- [ ] All 297 existing tests pass
- [ ] No duplicate kind definitions across files
