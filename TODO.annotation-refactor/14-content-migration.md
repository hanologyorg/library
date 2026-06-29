# TODO-14: Content Migration — Multi-Scholar Files

## Problem

Multi-scholar commentary files (`commentary.cham.md`) need splitting into per-scholar files. This is a large manual/automated migration task that follows once TODO-01 through TODO-13 are complete.

## Scope

This TODO documents the migration strategy. The actual migration work is tracked in the memory files (`migration-patterns.md`, `semantic-annotations-progress.md`).

### Migration Strategy

For each chapter directory with a `commentary.cham.md` containing multiple scholars:

1. **Split** at `○` and `　` boundaries (per migration-patterns rules)
2. **Route** each annotation to the correct scholar file based on prefix:
   - `郭曰...` → `guopu.cham.md`
   - `任臣案...` → `wurenchen.cham.md`
   - `顔曰...` / `顔師古曰...` / no prefix → `yanshigu.cham.md`
   - `咸曰...` → `songxian.cham.md`
   - `祐曰...` → `wumi.cham.md`
   - `光曰...` → `simaguang.cham.md`
3. **Remove** the prefix from the annotation value (e.g., `郭曰即少華山` → `即少華山`) since the layer/contributor already identifies the scholar
4. **Convert** marker references to text-quote references where appropriate (for non-overlapping ranges)

### Conversion: `{N}` → `@[text]`

For each `{N}` reference in a scholar file, replace with `@[<text at marker N>]`.

Example:
```
# Before (commentary.cham.md):
{3} meaning [郭曰在蜀伏山山南之西頭濵西海也]

# After (guopu.cham.md):
@[臨于西海之上] commentary [在蜀伏山山南之西頭濵西海也]
```

The converter can do this mechanically since it knows the marker text.

### Primary Text Cleanup

After all commentary files are migrated to text-quote references:
1. Remove all `{N}...{/N}` markers from `text.cham.md`
2. Text becomes clean content
3. No dependency between text and annotation numbering

**Note**: This step is deferred until all commentary files in a collection are migrated. Until then, keep markers in text for backward compatibility.

## Collections to Migrate

| Collection | Scholars | Chapters | Priority |
|---|---|---|---|
| skqs-fayan | 4 | 10 content files | High (○ splitting in progress) |
| skqs-shanhaijing | 2 | 17 content files | High (largest task) |
| skqs-mengzi-zhushu | 2 | ~28 files | Medium (already partially layered) |

## Acceptance Criteria

- [ ] Migration strategy documented (this file)
- [ ] shanhaijing fayan mengzi-zhushu each have clear per-scholar file naming plan
- [ ] Actual migration tracked in memory files (not in this TODO)
- [ ] No `commentary.cham.md` files remain after migration (all split into per-scholar files)
