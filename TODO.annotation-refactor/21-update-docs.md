# TODO-21: Update ARCHITECTURE-SPEC.md and READMEs

## Problem

The architecture spec and READMEs are out of date. Recent additions not reflected:
- `BookBuilder` and `LibraryBuilder` classes (OOP orchestrators)
- `yaml-typer.ts` boundary helpers
- `book-config-loader.ts` hierarchical config
- Types split into `types/{core,book,output,registry,validation,epub}.ts`
- `model.ts` and `resolver.ts` barrel exports
- Validator accepts `{ kindRegistry }` options bag
- `PieceSources` / `BookSources` / `LibraryData` types

## Solution

Update:
1. `TODO.annotation-refactor/ARCHITECTURE-SPEC.md` — full architecture rewrite
2. `cham-js/README.md` — mention BookBuilder/LibraryBuilder
3. `cham-js/packages/cham/README.md` — document new classes and yaml-typer
4. `cham-js/packages/cham-browser/README.md` — mention pipeline entry points
5. `library/README.md` — confirm migration is done

## Acceptance Criteria

- [ ] ARCHITECTURE-SPEC.md matches current module structure
- [ ] READMEs show BookBuilder/LibraryBuilder usage
- [ ] All public exports documented
