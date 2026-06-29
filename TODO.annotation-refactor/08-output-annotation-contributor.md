# TODO-08: Per-Annotation Contributor

## Problem

`AnnotationSection.meta.contributor` exists but the pipeline ignores it. `OutputAnnotation` has no contributor field. When a commentary file has annotations from different scholars in different sections, each scholar's annotations can't be attributed.

## Solution

1. Add `contributor?: string` to `OutputAnnotation`.
2. Pipeline propagates `section.meta.contributor` to each annotation.
3. Frontend can then render per-annotation author attribution.

### Type Change

```typescript
// src/types.ts
export interface OutputAnnotation {
  id: string
  range: OutputRange
  kind: AnnotationKind
  lang?: string
  text: string
  source: string
  contributor?: string    // NEW — propagated from section.meta or file-level contributor
}
```

### Pipeline Change

In `buildAnnotationsFromLayer` and `buildAnnotations`:

```typescript
for (const section of doc.sections) {
  const contributor = section.meta.contributor || fileContributor
  for (const entry of section.entries) {
    const range = resolver.resolve(entry.target)
    if (!range) continue
    annotations.push({
      id: ...,
      range,
      kind: ...,
      text: ...,
      source: 'cham',
      ...(contributor ? { contributor } : {}),
    })
  }
}
```

### `OutputAnnotationLayer.contributor` vs `OutputAnnotation.contributor`

- **Layer-level**: The layer's overall contributor (from `book.yaml`). All annotations in the layer share this.
- **Annotation-level**: When a layer has multiple sections with different contributors, each annotation gets its own.

Both fields coexist. Frontend uses annotation-level if present, otherwise layer-level.

## Files Changed

| File | Change |
|------|--------|
| `src/types.ts` | Add `contributor?: string` to `OutputAnnotation` |
| `src/pipeline.ts` | Propagate `section.meta.contributor` in `buildAnnotations`, `buildAnnotationsFromLayer`, `buildPartOutput` |
| `src/index.ts` | No change (type already exported) |

## Acceptance Criteria

- [ ] `OutputAnnotation` has optional `contributor` field
- [ ] When section has `@contributor: C020`, annotations in that section get `contributor: 'C020'`
- [ ] When section has no contributor, annotations inherit file-level contributor (if any)
- [ ] Existing tests pass (new field is optional)
- [ ] New test: section with contributor propagates to annotations
