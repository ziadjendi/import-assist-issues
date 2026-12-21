# Changelog

## 0.1.0

- First release for Kotlin and TypeScript.
- Option+Enter (Alt+Enter) imports the name under the cursor: at once when there is one match, from a short
  list when there are several, ranked your project, dependencies, standard library, with your last pick first.
- Option+Shift+Enter (Alt+Shift+Enter) imports every missing name in the file.
- Names with exactly one match are imported by themselves as you type or paste.
- Single named imports only; no wildcards, namespaces, barrels or package internals.
- Kotlin imports in ktlint order.
