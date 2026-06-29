# TODO-10: Serializer Refactoring

## Problem

`serializer.ts` (303 lines) mixes 5 responsibilities:
1. YAML value serialization (`serializeValue`)
2. Frontmatter serialization (`serializePrimaryMeta`, `serializeSecondaryMeta`, `serializePartMeta`, `serializeFrontmatter`)
3. Marker insertion (`insertMarkers`, `serializeTextBlocks`)
4. Kind ordering (`KIND_ORDER`, `getKindOrder`, `targetSortKey`, `sortEntriesForOutput`)
5. Annotation serialization (`serializeTarget`, `serializeParams`, `serializeBracket`, `serializeEntry`, `serializeSection`)

## Solution

Split into focused modules. Kind ordering moves to the kind model (TODO-01). Target serialization moves to target-serializer (TODO-06).

### Target Structure

```
src/
├── serializer/
│   ├── frontmatter-serializer.ts  # serializeFrontmatter + meta serializers
│   ├── text-serializer.ts         # serializeTextBlocks + insertMarkers
│   ├── annotation-serializer.ts   # serializeEntry, serializeSection, serializeParams, serializeBracket
│   └── cham-serializer.ts         # ChamSerializer class (orchestrator)
├── serializer.ts                  # re-export shim
```

## Files Changed

| File | Change |
|------|--------|
| `src/serializer/frontmatter-serializer.ts` | **NEW** |
| `src/serializer/text-serializer.ts` | **NEW** |
| `src/serializer/annotation-serializer.ts` | **NEW** — uses `serializeTarget` from target-serializer |
| `src/serializer/cham-serializer.ts` | **NEW** — orchestrator |
| `src/serializer.ts` | **SHRINK** — re-export shim |
| `src/index.ts` | No change |

## Acceptance Criteria

- [ ] `serializer/` directory has 4 focused modules
- [ ] `serializer.ts` is ≤ 20 lines (re-export shim)
- [ ] No kind ordering or target type switching in serializer modules (use model/target-serializer)
- [ ] All existing serializer tests pass
- [ ] Round-trip parse → serialize → parse produces identical documents
