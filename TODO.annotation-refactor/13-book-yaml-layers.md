# TODO-13: Book YAML — Multi-Scholar Layers

## Problem

shanhaijing and fayan `book.yaml` files define only one commentary layer with `contributor: C010`. Multi-scholar commentary is not represented as separate toggleable layers with proper contributor attribution.

## Solution

Add separate layers per scholar in `book.yaml`.

### shanhaijing/book.yaml

```yaml
layers:
  - id: guopu
    label: 郭璞注
    shortLabel: 郭
    contributor: C020
    role: annotator
    nature: zhu
    displayOrder: 1
  - id: wurenchen
    label: 吳任臣廣注
    shortLabel: 吳
    contributor: C030
    role: annotator
    nature: jian
    displayOrder: 2
```

### fayan/book.yaml

```yaml
layers:
  - id: yanshigu
    label: 顔師古注
    shortLabel: 顔
    contributor: C040
    role: annotator
    nature: gu
    displayOrder: 1
  - id: songxian
    label: 宋咸注
    shortLabel: 咸
    contributor: C041
    role: annotator
    nature: zhu
    displayOrder: 2
  - id: wumi
    label: 吳祕注
    shortLabel: 祐
    contributor: C042
    role: annotator
    nature: zhu
    displayOrder: 3
  - id: simaguang
    label: 司馬光注
    shortLabel: 光
    contributor: A258
    role: annotator
    nature: zhu
    displayOrder: 4
```

### Layer ID Naming Convention

- File naming: `guopu.cham.md`, `wurenchen.cham.md`, etc.
- Pipeline maps `filename.cham.md` → layer ID = `filename`
- So `guopu.cham.md` → layer `guopu` → `OutputAnnotationLayer.id = 'guopu'`

## Files Changed

| File | Change |
|------|--------|
| `content/skqs-shanhaijing/book.yaml` | Replace single layer with 2 scholar layers |
| `content/skqs-fayan/book.yaml` | Replace single layer with 4 scholar layers |

## Acceptance Criteria

- [ ] shanhaijing has 2 layers (guopu, wurenchen) with correct contributors
- [ ] fayan has 4 layers (yanshigu, songxian, wumi, simaguang) with correct contributors
- [ ] Layer IDs match the planned file naming convention
- [ ] `nature` values are valid (zhu, jian, gu are in VALID_NATURES)
- [ ] Validator passes on updated book.yaml
