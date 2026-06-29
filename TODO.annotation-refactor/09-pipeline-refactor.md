# TODO-09: Pipeline Refactoring

## Problem

`pipeline.ts` (596 lines) mixes 8+ unrelated responsibilities:
1. Kind mapping (`mapKind`)
2. Range building (`entryToRange`)
3. Annotation building (`buildAnnotations`, `buildAnnotationsFromLayer`)
4. Headword extraction (`getHeadword`)
5. Annotation text rendering (`buildAnnotationsText`)
6. Verse grouping (`groupBlocksIntoVerses`, `remapAnnotationVerses`)
7. Layer building (`buildAnnotationLayers`, `parseCommentaryLayers`)
8. Markdown helpers (`cleanHardWraps`, `splitMdFrontmatter`)
9. Prose parsing (`parseProseSections`)
10. Part/Piece/Book/Library building (5+ functions)

## Solution

Split into focused modules under `pipeline/`. Keep `pipeline.ts` as a re-export shim for the public API.

### Target Structure

```
src/
├── pipeline/
│   ├── range-builder.ts        # entryToRange (delegates to TargetResolver)
│   ├── annotation-builder.ts   # buildAnnotations, buildAnnotationsFromLayer, getHeadword, buildAnnotationsText
│   ├── verse-grouper.ts        # groupBlocksIntoVerses, remapAnnotationVerses
│   ├── layer-builder.ts        # buildAnnotationLayers, parseCommentaryLayers
│   ├── prose-parser.ts         # parseProseSections, cleanHardWraps, splitMdFrontmatter
│   ├── part-builder.ts         # buildPartOutput
│   ├── piece-builder.ts        # buildPieceFromCham
│   ├── book-builder.ts         # buildBookMeta, buildBookData
│   └── library-builder.ts      # buildCrossRefs, buildLibraryIndex, detectScale, buildAuthorsJson, buildDynastiesJson
├── pipeline.ts                 # re-export shim
```

### Design Decisions

1. **Kind mapping** moves to `model/annotation-kind.ts` (TODO-01). Pipeline calls `registry.mapToOutput()`.
2. **Range building** delegates to `TargetResolver` (TODO-04) instead of switching on target type.
3. **Each module** has a single responsibility and a clean interface.
4. **Public API** preserved — `pipeline.ts` re-exports everything.

### Annotation Builder with Resolver

```typescript
// src/pipeline/annotation-builder.ts

export function buildAnnotations(
  doc: ChamDocument,
  pieceId: number,
  resolver: TargetResolver,
  registry: AnnotationKindRegistry = AnnotationKindRegistry.DEFAULT,
): OutputAnnotation[]
```

The resolver is injected (dependency inversion) rather than the builder constructing it. This makes the builder testable with mock resolvers.

## Files Changed

| File | Change |
|------|--------|
| `src/pipeline/range-builder.ts` | **NEW** — delegates to TargetResolver |
| `src/pipeline/annotation-builder.ts` | **NEW** — annotation building |
| `src/pipeline/verse-grouper.ts` | **NEW** — verse grouping |
| `src/pipeline/layer-builder.ts` | **NEW** — layer building |
| `src/pipeline/prose-parser.ts` | **NEW** — prose parsing + markdown helpers |
| `src/pipeline/part-builder.ts` | **NEW** — part building |
| `src/pipeline/piece-builder.ts` | **NEW** — piece building |
| `src/pipeline/book-builder.ts` | **NEW** — book building |
| `src/pipeline/library-builder.ts` | **NEW** — library building |
| `src/pipeline.ts` | **SHRINK** — re-export shim |
| `src/index.ts` | No change (exports still work) |

## Acceptance Criteria

- [ ] `pipeline/` directory has 9 focused modules
- [ ] `pipeline.ts` is ≤ 30 lines (re-export shim)
- [ ] Each module file is ≤ 100 lines
- [ ] No circular imports
- [ ] All 297 existing tests pass
- [ ] Public API (`buildPieceFromCham`, `buildLibraryIndex`, etc.) unchanged
- [ ] `buildAnnotations` accepts a `TargetResolver` parameter (dependency injection)
