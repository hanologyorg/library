# Hanology Library — CHAM Content

Classical Chinese annotated text library in [CHAM format](https://github.com/hanologyorg/cham-format).

## Source Provenance

All annotation content is derived from original source materials. No annotation content is fabricated or composed by editors.

### Collections with original PDF/image resources

These collections have source PDFs in `resources/` that were manually transcribed and annotated:

| Collection | Content dir | Source | Pieces |
|---|---|---|---|
| Primary (初中古詩文) | `content/primary/` | `resources/primary/` | 150 |
| Primary-culture | `content/primary-culture/` | `resources/primary-culture/` | 31 |
| Secondary (高中古詩文) | `content/secondary/` | `resources/secondary/` | 150 |
| NSS (論仁論孝論君子) | `content/nss/` | `resources/nss/` | 16 |
| Difan (帝範, education ed.) | `content/difan/` | `resources/difan/` | 15 |
| Culture | `content/culture/` | `resources/culture/` | 10 |

### Collections converted from wikisource EPUBs

These SKQS (四庫全書) collections were machine-converted from EPUB sources in `resources/wikisource/` and then manually corrected:

| Collection | Content dir | EPUB source | Pieces |
|---|---|---|---|
| 帝範 (SKQS) | `content/skqs-difan/` | `帝範_(四庫全書本).epub` (via 帝學 EPUB) | 14 |
| 山海經廣注 (SKQS) | `content/skqs-shanhaijing/` | `山海經_(廣注本).epub` | 18 |
| 揚子法言 (SKQS) | `content/skqs-fayan/` | `揚子法言_(四庫全書本).epub` | 11 |
| 鶡冠子 (SKQS) | `content/skqs-heguanzi/` | `鶡冠子_(四庫全書本).epub` | 19 |
| 鬼谷子 (SKQS) | `content/skqs-guiguzi/` | `鬼谷子_(四庫全書本).epub` | 24 |
| 帝學 (SKQS) | `content/skqs-dixue/` | `帝學_(四庫全書本).epub` | 20 |
| 文子 (SKQS) | `content/skqs-wenzi/` | `文子_(四庫全書本).epub` | 25 |
| 尹文子 (SKQS) | `content/skqs-yinwenzi/` | `尹文子_(四庫全書本).epub` | 4 |
| 家語 (SKQS) | `content/skqs-jiayu/` | `孔子家語_(四庫全書本).epub` | 44 |
| 家範 (SKQS) | `content/skqs-jiafan/` | `家範_(四庫全書本).epub` | 23 |
| 六韜 (SKQS) | `content/skqs-liutao/` | `六韜_(四庫全書本).epub` | 12 |
| 孟子注疏 (SKQS) | `content/skqs-mengzi-zhushu/` | `孟子注疏_(四庫全書本).epub` | 64 |
| 鹽鐵論 (SKQS) | `content/skqs-yantielun/` | `鹽鐵論_(四庫全書本).epub` | 75 |
| 孫子 (SKQS) | `content/skqs-sunzi/` | `孫子_(四庫全書本).epub` | 3 |
| 素書 (SKQS) | `content/skqs-sushu/` | `素書_(四庫全書本).epub` | 1 |
| 尉繚子 (SKQS) | `content/skqs-weiliaozi/` | `尉繚子_(四庫全書本).epub` | 5 |
| 吳子起鳳 | `content/skqs-woqijing/` | `吳子_(起鳳本).epub` | 1 |

### Laozi collections — special case

The `laozi-boshu` collection is special: the same base text (Mawangdui silk manuscript) has **two sets of annotations applied from different commentary traditions** (Wang Bi and Heshanggong). These are stored as subordinate files sharing the same marker table:

| Collection | Content dir | Source | Pieces |
|---|---|---|---|
| 帛書老子 甲本 | `content/laozi/` | Wikisource (Mawangdui text) | 26 (ch. 1–26) |
| 老子（帛書校勘版） | `content/laozi-boshu/` | `老子_(帛書校勘版).epub` | 81 |
| 王弼本 (wiki) | `content/laozi-wangbi-wiki/` | `道德經_(王弼本).epub` | 81 |
| 河上公本 (wiki) | `content/laozi-heshanggong-wiki/` | `老子河上公章句.epub` | 81 |
| 河上公老子 | `content/heshanggong-laozi/` | `老子河上公章句.epub` | 81 |

### Collections derived from other sources

| Collection | Content dir | Source | Pieces |
|---|---|---|---|
| 臣軌 | `content/shengui/` | 早稲田大学図書館 scan | 13 |
| 帝範 | `content/difan/` | Tang-era text (education edition) | 15 |

## Data Registries

Reference data in `data/`:

- `authors.yaml` — 230+ author/commentator entries (A001–A258, C001–C043)
  - Includes classical commentators: 郭璞 (C020), 吳任臣 (C030), 顏師古 (C040), 宋咸 (C041), 吳祕 (C042), 柳宗元 (C043), 司馬光 (A258), 陶弘景 (C016), etc.
- `dynasties.yaml` — 50+ dynasty/period entries (traditional Chinese only)
- `places.yaml` — 75+ place entries (P001–P075)
- `events.yaml` — 30+ historical event entries (E001–E030)
- `sources.yaml` — 28+ classical text source entries
- `lexicon.yaml` — 120+ pronunciation entries
- `eras.yaml` — era name records
- `sexagenary.yaml` — sexagenary cycle records

## Multi-Scholar Commentary

Some SKQS collections contain interleaved commentary from multiple scholars. Each collection has a book-specific `scholar-map.yaml` that documents the scholars and their prefix patterns:

- `content/skqs-shanhaijing/scholar-map.yaml` — 郭璞 (郭曰) + 吳任臣 (任臣案)
- `content/skqs-fayan/scholar-map.yaml` — 顏師古 (顔曰 / 顔師古曰) + 宋咸 (咸曰) + 吳祕 (祕曰) + 司馬光 (光曰) + 柳宗元 (宗元曰)

These maps drive the per-scholar layer splitting migration. See [`TODO.annotation-refactor/`](./TODO.annotation-refactor/) for migration documentation.

## Validation

All collections pass `cham validate` with 0 errors.

```bash
# Validate a single collection
cham validate content/<collection>/

# Validate with registry cross-references
cham validate content/<collection>/ --registry data/
```

## Annotation Refactor

The library is undergoing a major annotation architecture refactor. See:
- [`TODO.annotation-refactor/README.md`](./TODO.annotation-refactor/README.md) — master plan and status
- [`TODO.annotation-refactor/ARCHITECTURE-SPEC.md`](./TODO.annotation-refactor/ARCHITECTURE-SPEC.md) — full architecture specification

Key improvements:
- **Dual reference syntax**: inline `{N}` markers AND external `@[quote]` text-quote references
- **Per-annotation contributor**: section-level `@contributor` propagates to each annotation
- **Per-scholar layers**: multi-scholar commentary split into toggleable layers
- **Rule-based validator**: 25 rules, extensible via registry (OCP)
- **Single source of truth**: kind specs, target operations, validation rules all centralized
