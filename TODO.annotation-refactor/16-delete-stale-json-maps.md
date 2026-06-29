# TODO-16: Delete Stale JSON Scholar Maps

## Problem

Two stale JSON files remain in `TODO.annotation-refactor/`:
- `shanhaijing-scholar-map.json`
- `fayan-scholar-map.json`

These were replaced by YAML maps in each book directory (`content/skqs-*/scholar-map.yaml`). The JSON files are unused and inconsistent with the project's YAML-only convention.

## Solution

Delete both files. The canonical scholar maps are:
- `content/skqs-shanhaijing/scholar-map.yaml`
- `content/skqs-fayan/scholar-map.yaml`

## Acceptance Criteria

- [ ] Both JSON files removed
- [ ] No references to JSON scholar maps in any code or documentation
