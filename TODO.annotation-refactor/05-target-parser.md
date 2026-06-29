# TODO-05: Target Parser Module

## Problem

Target parsing is embedded in `parseAnnotationEntry` in `parser.ts:341-369`. It handles 4 syntax forms inline. Adding a new syntax (text-quote) would add more complexity to an already complex function.

## Solution

Extract target parsing into a dedicated `TargetParser` module with a clean dispatch architecture.

### Design

```typescript
// src/parser/target-parser.ts

export interface TargetParseResult {
  readonly target: AnnotationTarget
  readonly consumed: number     // characters consumed from input
}

// Parse a target reference from the start of a line.
// Returns null if the input doesn't start with a recognized target syntax.
export function parseTarget(line: string): TargetParseResult | null

// Internal: individual target parsers
// Each parser returns null if it doesn't match its syntax.
function parseMarkerTarget(line: string): TargetParseResult | null     // {N}
function parsePositionTarget(line: string): TargetParseResult | null   // @verse:N:C-E
function parseTextQuoteTarget(line: string): TargetParseResult | null  // @[text] or @N[text]
function parseVerseAllTarget(line: string): TargetParseResult | null   // @v:N
function parseSpecialTarget(line: string): TargetParseResult | null    // @title, @full
```

### Syntax Specs

| Syntax | Target | Example |
|---|---|---|
| `{N}` | `{ type: 'marker', markerId: N }` | `{1}` |
| `@title` | `{ type: 'title' }` | `@title` |
| `@full` | `{ type: 'full' }` | `@full` |
| `@verse:N:C-E` | `{ type: 'verse', line, char, end? }` | `@verse:3:0-5` |
| `@position:N:C-E` | alias for `@verse` | `@position:3:0-5` |
| `@v:N` | `{ type: 'verse-all', line: N }` | `@v:3` |
| `@[text]` | `{ type: 'text', quote: text }` | `@[南山經之首曰䧿山]` |
| `@N[text]` | `{ type: 'text', quote: text, verseHint: N }` | `@3[又東三百里]` |

### Parser Chain

```typescript
export function parseTarget(line: string): TargetParseResult | null {
  // Order matters: more specific patterns first
  if (line.startsWith('{')) return parseMarkerTarget(line)
  if (line.startsWith('@title')) return parseSpecialTitle(line)
  if (line.startsWith('@full')) return parseSpecialFull(line)
  if (line.startsWith('@verse:') || line.startsWith('@position:')) return parsePositionTarget(line)
  if (line.startsWith('@v:')) return parseVerseAllTarget(line)
  if (line.startsWith('@[')) return parseTextQuoteUnhinted(line)
  if (/^@\d+\[/ .test(line)) return parseTextQuoteHinted(line)
  return null
}
```

### Edge Cases for Text-Quote Parsing

- `]` inside the quote: Not currently possible in CHAM (annotation values are bracketed). But quote should be balanced-aware.
- `\` escapes: Not currently needed. Add later if needed.
- Multi-line quotes: Not supported — quote must be on a single line.

For now, simple `find matching ]` is sufficient (the parser reads until the first `]` after `@[` or `@N[`).

## Files Changed

| File | Change |
|------|--------|
| `src/parser/target-parser.ts` | **NEW** — the target parser |
| `src/parser.ts` | `parseAnnotationEntry` calls `parseTarget` for the target portion |
| `src/index.ts` | Export `parseTarget` |

## Acceptance Criteria

- [ ] All 8 syntax forms parse correctly
- [ ] Invalid syntax returns `null` (not throws)
- [ ] `@[南山經之首曰䧿山]` produces `{ type: 'text', quote: '南山經之首曰䧿山' }`
- [ ] `@3[又東三百里]` produces `{ type: 'text', quote: '又東三百里', verseHint: 3 }`
- [ ] `@v:3` produces `{ type: 'verse-all', line: 3 }`
- [ ] Backward compatibility: `{1}`, `@title`, `@full`, `@verse:0:3` all work as before
- [ ] Unit tests for all syntaxes
