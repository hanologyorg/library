# CHAM Architecture Specification

This document specifies the architecture of the `cham-js` package.

## 1. Module Organization

The package follows a layered, single-source-of-truth architecture:

```
┌─────────────────────────────────────────────────┐
│  index.ts (Public API barrel export)             │
├─────────────────────────────────────────────────┤
│  CLI / EpubConverter / ChamJsonConverter         │
├─────────────────────────────────────────────────┤
│  validation/ (rule-based validator)              │
├─────────────────────────────────────────────────┤
│  pipeline/ (pure transformation, BookBuilder)    │
├─────────────────────────────────────────────────┤
│  parser/ ↔ serializer/ (text ↔ model)            │
├─────────────────────────────────────────────────┤
│  resolver/ (target resolution)                   │
├─────────────────────────────────────────────────┤
│  model/ (domain models / SSOT)                   │
├─────────────────────────────────────────────────┤
│  types/ (type definitions, domain-segregated)    │
└─────────────────────────────────────────────────┘
```

### Barrel Exports

Each subdirectory has a barrel file (the parent-namespace shim) that re-exports its contents. Internal and external code imports from these barrels, not from individual files:

- `types.ts` → re-exports from `types/{core,book,output,registry,validation,epub}.ts`
- `model.ts` → re-exports from `model/{annotation-kind,target}.ts`
- `resolver.ts` → re-exports from `resolver/{text-index,target-resolver}.ts`
- `parser.ts` → re-exports from `parser/*.ts`
- `serializer.ts` → re-exports from `serializer/*.ts`
- `pipeline.ts` → re-exports from `pipeline/*.ts`
- `validator.ts` → re-exports from `validation/*.ts`
- `epub.ts` → re-exports from `epub/*.ts`

This is the TypeScript equivalent of Ruby's `autoload` — definitions collected in the immediate parent namespace's file.

## 2. Domain Models (model/)

Single source of truth for cross-cutting data structures.

### `model/annotation-kind.ts`

The `AnnotationKindRegistry` is the ONLY place that defines:
- Known annotation kinds (18+ built-in)
- Required/optional params per kind
- Output kind mapping (parser → pipeline)
- Display ordering (for serializer)

**Adding a new kind**: add a `spec({...})` entry to `BUILTIN_SPECS`. No edits to validator, pipeline, serializer.

### `model/target.ts`

Pure functions operating on `AnnotationTarget`:
- `targetCategory(target)` — classify for validation dispatch
- `requiresResolution(target)` — whether target needs primary-doc resolution
- `targetSortKey(target)` — canonical ordering
- `describeTarget(target)` — human-readable description

## 3. Resolver (resolver/)

### `resolver/text-index.ts`

Searchable index over `TextBlock[]` for exact-match text lookup.
- Construction: O(n) where n = total text length
- Lookup: O(m*k) where m = quote length, k = matches
- Throws typed errors: `TextQuoteNotFoundError`, `TextQuoteAmbiguousError`

### `resolver/target-resolver.ts`

`TargetResolver` resolves any `AnnotationTarget` to a `ResolvedTarget`:
- `{ verseIndex, charStart, charEnd, scope }`
- Typed errors: `TargetResolutionError` with `reason` field
- `tryResolve()` for non-throwing validation use

## 4. Parser (parser/)

Parses CHAM markdown text into `ChamDocument`. One responsibility per module:

| Module | Responsibility |
|---|---|
| `frontmatter-parser.ts` | YAML frontmatter → `ChamMeta` |
| `text-parser.ts` | Text body → `TextBlock[]` + `MarkerTable` + `TextSection[]` |
| `annotation-parser.ts` | Annotation body → `AnnotationSection[]` |
| `target-parser.ts` | All 8 target syntaxes → `AnnotationTarget` |
| `cham-parser.ts` | `ChamParser` orchestrator + `parsePiece` |

### Target Syntaxes

| Syntax | Target Type | Example |
|---|---|---|
| `{N}` | `marker` | `{42}` |
| `@title` | `title` | `@title` |
| `@full` | `full` | `@full` |
| `@verse:N:C-E` | `verse` | `@verse:3:0-5` |
| `@position:N:C-E` | `verse` (alias) | `@position:1:2` |
| `@v:N` | `verse-all` | `@v:5` |
| `@[text]` | `text` | `@[多桂]` |
| `@N[text]` | `text` with verseHint | `@3[又東三百里]` |

## 5. Serializer (serializer/)

Inverse of parser: `ChamDocument` → CHAM markdown. One responsibility per module.

## 6. Pipeline (pipeline/)

Pure transformation from parsed documents to `OutputPiece`/`BookData`/`LibraryData`.

### Builder Classes (OOP Orchestrators)

| Class | Purpose |
|---|---|
| `BookBuilder(config, authors)` | Builds `BookData` from `PieceSources[]` |
| `LibraryBuilder(authors)` | Builds `LibraryData` from `BookSources[]` |

These are the canonical entry points for book/library assembly. `ChamJsonConverter` and `cham-browser` CLI both delegate to them.

```typescript
import { BookBuilder, LibraryBuilder } from '@hanology/cham'

const bookData = new BookBuilder(config, authors).buildFromSources(pieceSources)
const libraryData = new LibraryBuilder(authors).buildFromBooks(bookSources)
```

### Pipeline Modules

| Module | Responsibility |
|---|---|
| `range-builder.ts` | `AnnotationTarget` → `OutputRange` (uses `TargetResolver`) |
| `annotation-builder.ts` | `AnnotationEntry` → `OutputAnnotation[]` |
| `verse-grouper.ts` | Block → Verse grouping (zero-width marker boundaries) |
| `layer-builder.ts` | Parse layer files + build `OutputAnnotationLayer[]` |
| `prose-parser.ts` | Prose `.md` files → `OutputProseSection[]` |
| `part-builder.ts` | `ChamPart` → `OutputPart` |
| `piece-builder.ts` | `buildPieceFromCham` (orchestrator) |
| `book-builder.ts` | `buildBookMeta`/`buildBookData` + `BookBuilder` class |
| `library-index-builder.ts` | `buildLibraryIndex`, `buildCrossRefs`, `detectScale` |
| `library-builder.ts` | `LibraryBuilder` class + library JSON-LD |
| `frontend-jsonld.ts` | `buildAuthorsJson`, `buildDynastiesJson` |

## 7. Validation (validation/)

Rule-based architecture. Each rule is a class implementing `ValidationRule`.

### Rule Interface

```typescript
interface ValidationRule {
  readonly id: string
  readonly category: RuleCategory
  readonly description: string
  check(ctx: ValidationContext): readonly ValidationIssue[]
}
```

### Context

```typescript
interface ValidationContext {
  readonly doc: ChamDocument       // document under inspection
  readonly filePath: string        // for issue reporting
  readonly primaryDoc?: ChamDocument  // when doc is secondary
  readonly bookConfig?: BookConfig    // when validating within a book
  readonly registries?: ChamRegistries  // for registry-aware rules
  readonly resolver?: TargetResolver   // for target resolution
  readonly secondaryMarkerRefs?: ReadonlySet<number>  // cross-file context
  readonly kindRegistry?: AnnotationKindRegistry  // custom kind override
}
```

### Validator Options

`ChamValidator` accepts an options bag:

```typescript
new ChamValidator()                                  // default rules + kinds
new ChamValidator(ruleRegistry)                      // custom rules
new ChamValidator({ kindRegistry: customKinds })     // custom kinds
new ChamValidator({ rules, kindRegistry })           // both
```

### Adding a New Rule (OCP)

1. Create `validation/rules/my-rule.ts` extending `BaseRule`
2. Register in `validation/rule-registry.ts`
3. Done. No edits to existing rules, the orchestrator, or any consumer.

### Built-in Rules (25)

| Category | Rules |
|---|---|
| `frontmatter` | `frontmatter-required` |
| `marker` | `interleaving`, `uniqueness`, `integrity`, `sequential`, `annotated` |
| `target` | `target-resolution`, `verse-bounds` |
| `kind` | `kind-params`, `kind-values`, `known-kind`, `speaker` |
| `structure` | `bracket-balance`, `nested-brackets`, `text-section`, `duplicate-section` |
| `quality` | `compound-annotation`, `pinyin-ipa`, `annotation-quality`, `date-consistency`, `nature-valid` |
| `registry` | `registry-refs`, `dynasty-refs` |
| `config` | `book-config`, `hierarchy` |

## 8. YAML Boundary Type Safety

`yaml-typer.ts` provides type-safe accessors for untrusted YAML data:

```typescript
import { asRecord, pickString, pickNumber } from '@hanology/cham'

const raw = asRecord(loadYaml(path))
if (!raw) throw new Error('invalid YAML')
const name = pickString(raw, 'name') ?? 'anonymous'
const year = pickNumber(raw, 'year')  // undefined if not a number
```

Used at every system boundary: `registry.ts`, `parser/frontmatter-parser.ts`, `book-config-loader.ts`, and migration scripts.

## 9. Book Config Loading

`book-config-loader.ts` provides hierarchical `book.yaml` loading:

```typescript
import { loadBookConfig, loadBookConfigHierarchy, parseBookConfig } from '@hanology/cham'

// Walks dir + ancestors, merges configs (closer overrides parent)
const config = loadBookConfig('/path/to/book/dir')

// Or use the pure transform directly
const raw = loadYaml(path)
const config = parseBookConfig(raw, fallbackId)
```

## 10. ePub Conversion

The `epub/` subpackage converts Wikisource SKQS ePub files to CHAM:

| Module | Responsibility |
|---|---|
| `epub-converter.ts` | `EpubConverter` orchestrator class |
| `epub-io.ts` | ePub zip extraction + file discovery |
| `xhtml-parser.ts` | XHTML → structured `ParsedFile` |
| `title-detector.ts` | Section title detection heuristics |
| `volume-detector.ts` | Volume label detection + numeral conversion |
| `annotation-splitter.ts` | Split compound annotation text |
| `utils.ts` | Tag stripping, regex escaping |

## 11. Public API Stability

The public API (`index.ts`) exports:
- All types (via `types.ts` barrel)
- `parse()`, `ChamParser`, `ChamParseError`
- `serialize()`, `ChamSerializer`
- `ChamValidator`, `RuleRegistry`, `ValidationRule`, `BaseRule`
- `BookBuilder`, `LibraryBuilder`, pipeline functions
- `TextIndex`, `TargetResolver`, `parseTarget`, `serializeTarget`
- `AnnotationKindRegistry`, model target functions
- `parseYaml`, `loadYaml` (YAML helpers)
- `asRecord`, `pickString`, etc. (yaml-typer boundary helpers)
- `loadBookConfig`, `parseBookConfig` (book config loader)
- `EpubConverter`, `ChamJsonConverter`

Backward compatibility: all barrel shims (`parser.ts`, `serializer.ts`, `pipeline.ts`, `validator.ts`, `types.ts`, `model.ts`, `resolver.ts`) preserve the public API. Existing consumer code continues to work unchanged.

## 12. Design Principles Enforced

| Principle | How |
|---|---|
| **DRY** | No duplicated type switches; kind/target/model logic centralized |
| **SSOT** | One source per concern (kinds in model, target ops in model, etc.) |
| **OCP** | New rule/kind/syntax = new file + register, no existing edits |
| **SRP** | One responsibility per module; largest non-orchestrator file < 250 lines |
| **MECE** | Modules don't overlap; collectively cover all concerns |
| **Encapsulation** | Private fields, typed errors, no `as any` in library code |
| **Model-driven** | `AnnotationKindRegistry`, `TargetResolver` are domain models |
| **Performance** | WeakMap resolver cache; O(n) text index build |
| **Type Safety** | yaml-typer at every system boundary; no unsafe casts in core |

## 13. Testing

- **472 tests** across 25 files, all passing
- Tests cover: parser, serializer, pipeline, validator, target resolver, text index, annotation kinds, OCP verification, book-builder, library-builder, yaml-typer, registry
- Rule-based validator OCP verified: custom rules registered without modifying existing code
- Custom AnnotationKindRegistry injection verified
