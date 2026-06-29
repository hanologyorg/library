# TODO-17: Registry Loader — Use yaml-typer Boundary Helpers

## Problem

`registry.ts` (337 lines) manually casts raw YAML to typed records at every field read:

```typescript
result[id] = {
  name: item.name as string || id,          // ← unsafe cast
  dynasty: item.dynasty as string | undefined,
  ...
}
```

If the YAML is malformed (e.g., `name: 123`), the `as string` cast silently propagates the wrong type. The user has already built `yaml-typer.ts` with type-safe accessors (`pickString`, `pickNumber`, etc.) — the registry loader should use them.

## Solution

Refactor each registry loader (`loadAuthors`, `loadDynasties`, `loadPlaces`, etc.) to use `pickString`/`pickNumber`/`pickBoolean`/`pickStringArray`/`pickRecord` instead of `as` casts.

### Before
```typescript
result[id] = {
  name: item.name as string || id,
  dynasty: item.dynasty as string | undefined,
  era: item.era as string | undefined,
  ...
}
```

### After
```typescript
result[id] = {
  name: pickString(item, 'name') ?? id,
  ...pickOptionalAuthorFields(item),
}
```

Where `pickOptionalAuthorFields` uses `pickString` for each known field.

## Files Changed

| File | Change |
|------|--------|
| `src/registry.ts` | Replace all `as string` / `as number` casts with yaml-typer helpers |

## Acceptance Criteria

- [ ] Zero `as string` / `as number` / `as string[]` casts in registry.ts
- [ ] All registry loading uses `pickString`, `pickNumber`, etc.
- [ ] Existing registry tests pass
- [ ] New test: malformed YAML (e.g., `name: 123`) produces undefined, not "123"
