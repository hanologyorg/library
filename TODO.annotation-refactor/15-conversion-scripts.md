# TODO-15: Conversion Script Cleanup

## Problem

8 conversion/migration scripts live in `src/` alongside library code:

- `add-missing-sections.ts`
- `fix-commentary-ids.ts`
- `fix-swapped-markers.ts`
- `normalize-frontmatter.ts`
- `normalize-ipa.ts`
- `renumber-markers.ts`
- `repair-markers.ts`
- `revert-duplicate-sections.ts`

These are one-off tools, not part of the library API. They:
- Pollute the published package
- Mix concerns with library code
- Use `console.log/error` (not library-appropriate)

## Solution

Move scripts to `scripts/` directory. Keep `src/` for library code only.

### Target Structure

```
packages/cham/
├── src/                    # library code only
│   ├── index.ts
│   ├── parser/
│   ├── pipeline/
│   ├── serializer/
│   ├── validation/
│   └── ...
├── scripts/                # one-off conversion tools
│   ├── add-missing-sections.ts
│   ├── fix-commentary-ids.ts
│   ├── fix-swapped-markers.ts
│   ├── normalize-frontmatter.ts
│   ├── normalize-ipa.ts
│   ├── renumber-markers.ts
│   ├── repair-markers.ts
│   └── revert-duplicate-sections.ts
```

## Files Changed

| File | Change |
|------|--------|
| `scripts/*.ts` | **MOVED** from `src/*.ts` |
| `src/*.ts` (scripts) | **REMOVED** from src |
| `package.json` | Add `scripts` field if needed |
| `tsconfig.json` | Include scripts in compilation if needed |

## Acceptance Criteria

- [ ] `src/` contains only library code
- [ ] `scripts/` contains all conversion tools
- [ ] Scripts import from `../src/` not from compiled dist
- [ ] No `console.log` in src/ library code (only in CLIs and scripts)
- [ ] Build still succeeds
- [ ] Tests still pass
