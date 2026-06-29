# TODO-07: Parser Refactoring

## Problem

`parser.ts` (548 lines) is a monolith mixing 4 responsibilities:
1. Frontmatter parsing (`splitFrontmatter`, `buildMeta`)
2. Text block + marker parsing (`parseMarkers`, `buildTextBlocksAndMarkers`)
3. Annotation parsing (`parseAnnotationEntry`, `parseAnnotationSections`, `parseBracketValue`)
4. Document/piece orchestration (`ChamParser` class)

`parseAnnotationEntry` itself mixes 4 concerns: target parse, kind parse, param parse, value parse.

## Solution

Split into focused modules. The `ChamParser` class becomes a thin orchestrator.

### Target Structure

```
src/
├── parser/
│   ├── annotation-parser.ts   # parseAnnotationEntry, parseAnnotationSections, parseBracketValue
│   ├── frontmatter-parser.ts  # splitFrontmatter, buildMeta
│   ├── marker-parser.ts       # parseMarkers, buildTextBlocksAndMarkers, parseSectionHeader
│   └── cham-parser.ts         # ChamParser class (orchestrator)
├── parser.ts                  # Re-export shim: imports from parser/ for backward compat
```

### Refactored parseAnnotationEntry

```typescript
// src/parser/annotation-parser.ts

import { parseTarget } from './target-parser.js'
import { AnnotationKindRegistry } from '../model/annotation-kind.js'

export function parseAnnotationEntry(line: string): AnnotationEntry | null {
  const targetResult = parseTarget(line)
  if (!targetResult) return null

  const rest = line.slice(targetResult.consumed).trimStart()

  const kindMatch = rest.match(/^([\w-]+)\s*/)
  if (!kindMatch) return null

  const kind = kindMatch[1]
  const afterKind = rest.slice(kindMatch[0].length)

  const { params, rest: afterParams } = parseParams(afterKind)
  const { headword, value } = parseBracketValue(afterParams)

  return { target: targetResult.target, kind, params, headword, value }
}

// Separate param parsing — clearer, testable
function parseParams(text: string): { params: Record<string, string>; rest: string }

// Separate value parsing — already extracted, just moves here
function parseBracketValue(text: string): { headword?: string; value: string; consumed: number }
```

### Backward Compatibility

`parser.ts` becomes a re-export shim:
```typescript
// src/parser.ts — backward compatibility
export { ChamParser, parse, ChamParseError } from './parser/cham-parser.js'
export { splitFrontmatter } from './parser/frontmatter-parser.js'
export { parseAnnotationEntry } from './parser/annotation-parser.js'
```

## Files Changed

| File | Change |
|------|--------|
| `src/parser/frontmatter-parser.ts` | **NEW** — frontmatter parsing |
| `src/parser/marker-parser.ts` | **NEW** — text block + marker parsing |
| `src/parser/annotation-parser.ts` | **NEW** — annotation parsing |
| `src/parser/cham-parser.ts` | **NEW** — ChamParser orchestrator |
| `src/parser.ts` | **SHRINK** — becomes re-export shim |
| `src/index.ts` | No change (exports still work) |

## Acceptance Criteria

- [ ] `parser/` directory has 4 focused modules
- [ ] `parser.ts` is ≤ 20 lines (re-export shim)
- [ ] No free functions mixing >1 concern
- [ ] All 297 existing tests pass
- [ ] `parse()` and `new ChamParser()` produce identical results to before
- [ ] No circular imports between parser modules
- [ ] `parseAnnotationEntry` is ≤ 20 lines (each concern delegated)
