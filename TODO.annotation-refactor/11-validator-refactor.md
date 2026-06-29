# TODO-11: Validator Refactoring (OCP)

## Problem

`validator.ts` (942 lines) is a god class with 25+ private methods. Adding a new validation rule requires editing this class — violating Open/Closed Principle.

## Solution

Rule-based architecture: each validation concern is a `ValidationRule` class. Rules are registered in a `RuleRegistry`. The `ChamValidator` orchestrator runs all registered rules.

### Design

```typescript
// src/validation/validation-rule.ts

export interface ValidationContext {
  readonly doc: ChamDocument
  readonly filePath: string
  readonly primaryDoc?: ChamDocument        // for secondary file validation
  readonly bookConfig?: BookConfig
  readonly registries?: ChamRegistries
  readonly textIndex?: TextIndex            // for text-quote target validation
}

export interface ValidationRule {
  readonly id: string
  readonly category: 'frontmatter' | 'marker' | 'target' | 'kind' | 'structure' | 'registry' | 'quality'

  // Returns issues found; empty array = no issues
  check(ctx: ValidationContext): ValidationIssue[]
}
```

### Rule Registry

```typescript
// src/validation/rule-registry.ts

export class RuleRegistry {
  private readonly rules = new Map<string, ValidationRule>()

  static readonly DEFAULT: RuleRegistry  // built-in rules

  register(rule: ValidationRule): void
  unregister(id: string): void
  get(id: string): ValidationRule | undefined
  all(): readonly ValidationRule[]
  byCategory(category: string): readonly ValidationRule[]
}
```

### Built-in Rules

| Rule ID | Category | Concern |
|---------|----------|---------|
| `frontmatter-required` | frontmatter | Required fields per meta type |
| `marker-interleaving` | marker | `{N}...{/N}` interleaving errors |
| `marker-uniqueness` | marker | No duplicate marker IDs |
| `marker-integrity` | marker | Marker text matches text block |
| `marker-sequential` | marker | Sequential numbering warning |
| `marker-annotated` | marker | Every marker has an annotation |
| `target-resolution` | target | All targets resolve (markers exist, text quotes found) |
| `target-verse-bounds` | target | Verse targets within bounds |
| `kind-params` | kind | Required params present per kind |
| `kind-values` | kind | Value format per kind (fanqie ends with 切, etc.) |
| `kind-known` | kind | No unknown kinds |
| `compound-annotation` | quality | Detect compound annotations |
| `bracket-balance` | structure | Balanced brackets |
| `nested-brackets` | structure | No nested brackets |
| `pinyin-ipa` | quality | No IPA chars in pinyin |
| `annotation-quality` | quality | No empty values |
| `speaker-annotation` | kind | Speaker requires marker + value |
| `date-consistency` | quality | Era/year matches ISO |
| `nature-valid` | quality | Known nature values |
| `text-section` | structure | Text section integrity |
| `registry-refs` | registry | Author/place/event refs exist |
| `dynasty-refs` | registry | Dynasty refs exist |
| `book-config` | structure | book.yaml validation |
| `hierarchy` | structure | Hierarchy refs valid |

### Validator Orchestrator

```typescript
// src/validation/validator.ts

export class ChamValidator {
  constructor(
    private readonly registry: RuleRegistry = RuleRegistry.DEFAULT,
  ) {}

  validateFile(filePath: string): ValidationResult
  validateBook(bookDir: string): ValidationResult
  validateBookWithRegistries(bookDir: string, dataDir: string): ValidationResult
}
```

### Benefits

- **OCP**: New rule = new class + register. No editing of existing code.
- **Testable**: Each rule tested in isolation.
- **Configurable**: Disable specific rules, add custom rules.
- **Clear**: Each rule has a single responsibility.

## Files Changed

| File | Change |
|------|--------|
| `src/validation/validation-rule.ts` | **NEW** — rule interface + context |
| `src/validation/rule-registry.ts` | **NEW** — registry |
| `src/validation/rules/*.ts` | **NEW** — ~24 rule classes |
| `src/validation/validator.ts` | **NEW** — orchestrator |
| `src/validator.ts` | **SHRINK** — re-export shim |
| `src/index.ts` | Export `ValidationRule`, `RuleRegistry` |

## Acceptance Criteria

- [ ] Each rule is a separate file ≤ 80 lines
- [ ] `ChamValidator` orchestrator is ≤ 80 lines
- [ ] All existing validation behavior preserved (same issues reported)
- [ ] New rule can be added without editing existing rule files
- [ ] All 297 existing tests pass
- [ ] Custom rule registration works: `registry.register(myRule)`
- [ ] Rules can be disabled: `registry.unregister('marker-sequential')`
