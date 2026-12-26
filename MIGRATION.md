# Migration Guide

Upgrade notes for breaking changes between major versions of `@almothafar/auto-complete`. The major version tracks the supported Angular major (`@almothafar/auto-complete@N` ⇒ Angular `N`).

---

## From `@ngui/auto-complete`

The API is the same, so only the package name changes.

```bash
npm uninstall @ngui/auto-complete
npm install @almothafar/auto-complete@22
```

```diff
- import { NguiAutoCompleteComponent, NguiAutoCompleteDirective } from '@ngui/auto-complete';
+ import { NguiAutoCompleteComponent, NguiAutoCompleteDirective } from '@almothafar/auto-complete';
```

Templates (`ngui-auto-complete`), inputs, outputs and the `--ngui-ac-*` CSS variables stay as they are.
