---
status: accepted
---

# The library is published as @almothafar/auto-complete

The library was `@ngui/auto-complete`, in the ng2-ui organisation's repo, which was archived in December 2026. Development continues in Al-Mothafar's fork, almothafar/auto-complete, and the package is published under his own npm scope as `@almothafar/auto-complete`. The changelog and migration guide start fresh for the new name; anyone who needs an older version keeps installing it from `@ngui/auto-complete`.

## Considered options

- **Keep publishing `@ngui/auto-complete`** while npm still allows it: no rename for users, but the scope belongs to the ng2-ui organisation, and the repository, issues and README links would point at an archived repo.
- **Rename the public API to match the new scope** (selectors, `NguiAutoComplete*` classes, `--ngui-ac-*` variables): a matching name, at the cost of every user editing their templates, imports and styles, not just one import. The maintainer chose to keep the `ngui` names. If they ever change, it happens in an Angular major, with the old selectors and class names kept as aliases for that major.

## Consequences

- Moving from `@ngui/auto-complete` only changes the package name in `package.json` and imports; [`MIGRATION.md`](../MIGRATION.md) has the steps.
- `LICENSE.md` keeps the original copyright line, as the MIT licence requires.
- The first version under the new name, 22.0.0, is published by hand, because npm trusted publishing can only be set up for a package that already exists.
