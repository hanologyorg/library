# TODO-18: Parser/Serializer/Validator — Eliminate Unsafe Casts

## Problem

Four `as` casts remain in core library code, bypassing type safety:

| File | Line | Cast | Issue |
|------|------|------|-------|
| `parser/annotation-parser.ts` | 160 | `meta as unknown as SectionMeta` | SectionMeta construction bypasses type check |
| `serializer/frontmatter-serializer.ts` | 66 | `meta.source.range as Record<string, unknown>` | Untyped range serialization |
| `serializer/frontmatter-serializer.ts` | 106 | Same as above (part meta) | |
| `validation/validator.ts` | 251 | `parseYaml(...) as unknown as BookConfig` | Bypasses BookConfig shape validation |
| `cli.ts` | 163 | `date as any` | Date object cast to any |

## Solution

1. **parser/annotation-parser.ts**: Build SectionMeta as a proper typed object using yaml-typer's `pickString` for each field.

2. **serializer/frontmatter-serializer.ts**: The `source.range` is already typed as `PieceSource['range']` which is a record. Access its entries via `Object.entries()` without casting.

3. **validation/validator.ts**: Use `parseBookConfig(rawRecord)` from `book-config-loader.ts` (already exists) instead of `as unknown as BookConfig`.

4. **cli.ts**: Type the date object properly or use yaml-typer helpers.

## Files Changed

| File | Change |
|------|--------|
| `src/parser/annotation-parser.ts` | Build SectionMeta typed, no cast |
| `src/serializer/frontmatter-serializer.ts` | No `as Record` on range |
| `src/validation/validator.ts` | Use `parseBookConfig` from book-config-loader |
| `src/cli.ts` | Eliminate `date as any` |

## Acceptance Criteria

- [ ] Zero `as unknown as`, `as Record<string, unknown>`, or `as any` casts in parser/serializer/validator (excluding yaml-typer.ts internals)
- [ ] All tests pass
- [ ] Type check passes
