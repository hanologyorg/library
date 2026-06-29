# TODO-12: Author Registry — Add Scholars

## Problem

Multi-scholar collections (shanhaijing, fayan) have annotations from specific named scholars, but those scholars are not in `data/authors.yaml`. The commentary files all attribute to `C010` (四庫全書館臣) which is incorrect for individual scholar annotations.

## Solution

Add scholar entries to `data/authors.yaml`.

### Scholars to Add

| ID | Name | Dynasty | Bio | Collection(s) | Prefix |
|---|---|---|---|---|---|
| C020 | 郭璞 | 東晉 | 郭璞（276–324），字景純，河東聞喜人。東晉學者、文學家、訓詁學家，注《山海經》、《爾雅》、《方言》、《穆天子傳》等。 | shanhaijing | 郭曰 |
| C030 | 吳任臣 | 清 | 吳任臣（1628?–1690?），字志伊，浙江仁和人。清初學者，著有《山海經廣注》、《十國春秋》等。 | shanhaijing | 任臣案 |
| C040 | 顔師古 | 唐 | 顔師古（581–645），字籀，京兆萬年人。唐代經學家、語言學家，注《漢書》、《急就章》，撰《匡謬正俗》。 | fayan | 顔曰 / 無前綴 |
| C041 | 宋咸 | 宋 | 宋咸，北宋學者，注《揚子法言》。 | fayan | 咸曰 |
| C042 | 吳祕 | 宋 | 吳祕，北宋學者，注《揚子法言》。 | fayan | 祐曰 |
| A258 | 司馬光 | 宋 | （已存在） | fayan | 光曰 |

### Additional Fields (when available)

```yaml
C020:
  name: 郭璞
  dynasty: 東晉
  courtesyName: 景純
  bio: |
    郭璞（276–324），字景純，河東聞喜（今山西聞喜）人。東晉著名學者、文學家、
    訓詁學家。博學高才，好古文奇字，善陰陽曆算。注《山海經》、《爾雅》、
    《方言》、《穆天子傳》等，在訓詁學上有重要貢獻。文學方面以《遊仙詩》、
    《江賦》聞名。
```

## Files Changed

| File | Change |
|------|--------|
| `data/authors.yaml` | Add C020, C030, C040, C041, C042 entries |

## Acceptance Criteria

- [ ] 6 scholars have entries in `data/authors.yaml` (C020–C042, A258 already exists)
- [ ] Each entry has `name`, `dynasty`, `bio`
- [ ] YAML is valid (no duplicate keys)
- [ ] `RegistryLoader` loads them correctly
- [ ] Validator can resolve ref:C020 etc.
