# Changelog

## 0.1.1

- TypeScript: names from a package are imported from its public entry (`@acme/client/testing`), no longer from a file
  behind it (`@acme/client/testing/react/Provider`).
- A name the file already imports is never imported again from somewhere else, for example while the generated class it
  comes from does not exist yet.
- TypeScript: a name is no longer imported twice when Import All Missing runs while an automatic import is on its way.
- Settings can now be different for each folder in a window with several folders.
- No more warnings about them in the editor's log.

## 0.1.0

- First release for Kotlin and TypeScript.
- Option+Enter (Alt+Enter) imports the name under the cursor: at once when there is one match, from a short
  list when there are several, ranked your project, dependencies, standard library, with your last pick first.
- Option+Shift+Enter (Alt+Shift+Enter) imports every missing name in the file.
- Names with exactly one match are imported by themselves as you type or paste.
- Single named imports only; no wildcards, namespaces, barrels or package internals.
- Kotlin imports in ktlint order.
