<p align="center"><img src="images/icon.png" width="96" alt="Import Assist icon"></p>

# Import Assist: Kotlin + TypeScript

Imports the exact class, function or type you use, from the right library, with one key. Put the cursor on a
name with a red underline and press **Option+Enter** (Alt+Enter on Windows and Linux), the same key as in
IntelliJ:

- **One match:** it is imported at once.
- **Several matches:** a short list shows where each one comes from. Your own project first, then
  dependencies, then the standard library, and the one you picked last time at the top.

This repository is the home of the extension: report problems, suggest ideas and ask questions here.
The source code is not public at the moment.

![Picking where to import Instant from in Kotlin](images/screenshot-kotlin.png)

![Picking where to import clamp from in TypeScript](images/screenshot-typescript.png)

## What it does

**Option+Enter** imports the name under the cursor. On a name that is already imported, it opens the usual
quick-fix menu, so the key never does nothing.

**Option+Shift+Enter** imports every missing name in the file, for example after pasting code. Names with
one match go in at once; for each of the others the list asks once. Esc skips a name.

**As you type**, a missing name with exactly one place to import it from is imported by itself, about a
second after you stop typing or paste. Names with several matches are never picked for you: they keep the
red underline until you press Option+Enter. Turn this off with `importAssist.autoImport`.

**Only what you use.** Every import is a single named import:

| | Imported as |
| --- | --- |
| Kotlin class | `import java.time.Instant` |
| Kotlin top-level or extension function | `import com.acme.util.slug` |
| TypeScript | `import { debounce } from 'lodash-es'` |

Never `import *`, `import * as`, or a whole package. For TypeScript, when a name is both re-exported by an
`index` file (a barrel) and declared in its own file, it is imported from its own file
(`@/lib/theme`, not `@/lib`). For packages it is the public entry (`@acme/client/testing`, not a file behind it).
Internal paths of packages (`lodash/_baseGet`, `pkg/dist/...`) and JDK
internals (`sun.*`, `java.awt.*`) are never offered.

**In the right place.** Kotlin imports go in ktlint and IntelliJ order, so ktlint passes. TypeScript
imports are merged into an existing import from the same module.

**Light and fast.** No index of its own: the Kotlin and TypeScript language servers already know every
symbol, and Import Assist asks them. The package is a single 12 KB file.

## Works well with Import Tidy

[Import Tidy](https://marketplace.visualstudio.com/items?itemName=ziadjendi.import-tidy) folds the import
list and cleans it up on save: unused imports go, the rest is grouped and sorted. Import Assist adds
what is missing while you write. Each works on its own.

## Requirements

| Language | Needs |
| --- | --- |
| Kotlin | [Kotlin by JetBrains](https://marketplace.visualstudio.com/items?itemName=JetBrains.kotlin-server). While it is still indexing a project, Import Assist says so instead of guessing. |
| TypeScript, JavaScript | Nothing: VS Code and Cursor have it built in |

## Commands and keys

| Command | Mac | Windows, Linux |
| --- | --- | --- |
| **Import Assist: Import Name at Cursor** | Option+Enter | Alt+Enter |
| **Import Assist: Import All Missing Names** | Option+Shift+Enter | Alt+Shift+Enter |
| **Import Assist: Forget My Picks** | | |

To use other keys, open Keyboard Shortcuts and search for "Import Assist".

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `importAssist.enabled` | `true` | Turns Import Assist on or off. |
| `importAssist.languages` | `kotlin`, `typescript`, `typescriptreact` | Languages it works on. Add `javascript` and `javascriptreact` if you like. |
| `importAssist.autoImport` | `true` | Import names with exactly one match by itself as you type or paste. |
| `importAssist.exclude` | `[]` | Never import from these. Kotlin: names like `java.util.Date` or `org.junit.*`. TypeScript: modules like `lodash` or `@mui/*`. |
| `importAssist.debug` | `false` | Write what it does to the Import Assist output channel. |

The first time it imports into a TypeScript file, Import Assist asks once whether to turn on TypeScript's
`preferTypeOnlyAutoImports`, so that names only used as types are imported with `import type`. It never
changes your settings without asking.

## Install

- **Cursor**: Extensions panel, search for "Import Assist", or see it on
  [Open VSX](https://open-vsx.org/extension/ziadjendi/import-assist).
- **VS Code**: Extensions panel, search for "Import Assist", or see it on the
  [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ziadjendi.import-assist).

See the [changelog](CHANGELOG.md) for what changed in each version.

## Feedback

- **Wrong import, or no import?** [Report it](../../issues/new?template=bug_report.yml). Turning on
  `importAssist.debug` and pasting the output channel lines helps a lot.
- **Have an idea?** [Suggest it](../../issues/new?template=feature_request.yml).
- **A question?** [Ask in Discussions](../../discussions) or open an issue.

Click **Watch**, then **Custom**, then **Releases** to hear about new versions.

## Licence

Free to use; see [LICENSE](LICENSE).

Not affiliated with JetBrains, Microsoft or Cursor. IntelliJ and Kotlin are trademarks of JetBrains s.r.o.
