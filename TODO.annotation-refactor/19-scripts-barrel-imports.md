# TODO-19: Update Migration Scripts to Use Barrel Exports

## Problem

Three migration scripts import directly from `../src/index.js`:
- `scripts/clean-text-markers.ts`
- `scripts/migrate-book-commentary.ts`
- `scripts/split-commentary-layers.ts`
- `scripts/renumber-markers.ts`

This bypasses the barrel export (`src/index.ts`) and creates brittle coupling. The barrel export is the public API — scripts should use it.

## Solution

Change all script imports from:
```typescript
import { parse, serialize } from '../src/index.js'
import { parseYaml } from '../src/yaml.js'
```

to use the barrel re-export paths consistently.

### Cleaner Pattern

The scripts currently mix `../src/index.js` (public API) with `../src/yaml.js` (subpath). Standardize on the public API:

```typescript
import { parse, serialize, parseYaml } from '../src/index.js'
```

Wait — `parseYaml` is not currently exported from `index.ts`. Let me check... Actually it's not. Either:
a) Add `parseYaml`/`loadYaml` to the barrel export, or
b) Keep the `../src/yaml.js` subpath import for YAML helpers

Option (a) is cleaner — YAML parsing is part of the public API.

## Files Changed

| File | Change |
|------|--------|
| `src/index.ts` | Add `parseYaml`, `loadYaml` exports from `./yaml.js` |
| `scripts/*.ts` | Standardize imports |

## Acceptance Criteria

- [ ] Scripts import from barrel export
- [ ] YAML helpers exported from index.ts
- [ ] All scripts still work
