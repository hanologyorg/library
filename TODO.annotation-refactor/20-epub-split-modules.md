# TODO-20: ePub Converter — Extract Parsers & Split Large Modules

## Problem

Two epub-related files exceed 350 lines:
- `epub/xhtml-parser.ts` (356 lines) — XHTML → CHAM text blocks + marker extraction
- `epub/epub-converter.ts` (355 lines) — orchestrates EPUB → CHAM conversion

The xhtml-parser mixes three concerns:
1. XHTML tag/attribute parsing
2. SKQS marker extraction (`{N}text{/N}`)
3. Text block/section building

## Solution

Split `xhtml-parser.ts` into:
- `xhtml-parser.ts` (~200 lines) — pure XHTML → text + tag model
- `skqs-marker-extractor.ts` (~100 lines) — extracts `{N}...{/N}` from SKQS XHTML

And split `epub-converter.ts` into:
- `epub-converter.ts` (~200 lines) — top-level orchestrator
- `epub-options.ts` (~50 lines) — EpubConversionOptions parsing/normalization

## Files Changed

| File | Change |
|------|--------|
| `src/epub/xhtml-parser.ts` | SHRINK — keep XHTML parsing, delegate SKQS marker extraction |
| `src/epub/skqs-marker-extractor.ts` | NEW — SKQS-specific marker extraction |
| `src/epub/epub-converter.ts` | SHRINK — keep orchestrator, delegate option parsing |
| `src/epub/epub-options.ts` | NEW — option normalization |

## Acceptance Criteria

- [ ] No epub file exceeds 250 lines
- [ ] All epub tests pass
- [ ] XHTML parsing cleanly separated from SKQS marker extraction
