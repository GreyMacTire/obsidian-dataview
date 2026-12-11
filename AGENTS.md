# AGENTS.md

Guidance for coding agents working in this repository. User-facing documentation lives in `docs/` (MkDocs site) and `README.md`.

## Working rules

Three rules apply to all work in this repository.

1. **No code changes without an explicit instruction.** Do not change code until you are explicitly told to. Do not commit or push on your own initiative either.
2. **Log network functionality in `network.md`.** Add any network functionality you discover to `network.md` in the repository root (create it if it is missing), noting what it is, where it sits in the code, and whether it has already been fixed in the corporate build.
3. **Minimal changes.** When you do change code, make the smallest change that achieves the goal — for example, do not delete whole functions or imports.

## Main task: the corporate build

The main task in this repository is to produce a corporate build of Dataview with:

- **(A)** network functionality towards third-party external sources restricted;
- **(B)** the risk indicators that have already been found eliminated.

### Known risk indicators

1. **DataviewJS runs arbitrary JavaScript.** It executes arbitrary JavaScript from notes — `dataviewjs` blocks, inline queries with the `$=` prefix, and `.js` files from the vault loaded through `dv.view` — using `eval` inside the Obsidian process, with access to the Obsidian API and Node.js. It is disabled by default (`enableDataviewJs=false`, `enableInlineDataviewJs=false`). Risk: arbitrary code execution with the user's privileges when the feature is enabled and a note from an untrusted source is opened.
2. **CSV loading by URL.** The `csv("URL")` source in DQL queries (enabled by default) and `dv.io.csv()` send a GET request to any `http://`, `https://` or `file://` address written in the note. Risk: information about the user (IP address, the fact and the time of opening a note) reaches a third-party server when a note from an untrusted source is opened.

Where this lives in the code:

- **DataviewJS**: `evalInContext` in `src/api/inline-api.ts` calls `eval`; it backs the `dataviewjs` block and inline `$=` renderers (`DataviewJSRenderer`, `DataviewInlineJSRenderer` in `src/ui/views/js-view.ts`), and `src/ui/lp-render.ts` calls `eval` again for live preview. `dv.view` compiles vault `.js` files with `new Function` in `DataviewInlineApi.view` (`src/api/inline-api.ts`). Both features can be switched on in the settings tab (`GeneralSettingsTab` in `src/main.ts`).
- **CSV by URL**: `CsvCache.loadInternal` (`src/data-index/index.ts`) calls `fetch` for `http://`, `https://` and `file://` paths. It is reached from the DQL `csv(...)` source (parsed in `src/expression/parse.ts`, resolved by `resolveCsvData` in `src/data-index/resolver.ts`) and from `dv.io.csv()` (`DataviewIOApi.csv` in `src/api/plugin-api.ts`).

## What this project is

Dataview is an Obsidian plugin that treats a vault as a database. It indexes frontmatter, inline fields (`key:: value`), tags, links and list items/tasks from Markdown notes, then renders queries over that data in four modes: DQL code blocks (`dataview`), inline expressions (`= …`), DataviewJS code blocks (`dataviewjs`) and inline JS (`$= …`).

- TypeScript, bundled by Rollup into a single CommonJS file, `build/main.js`.
- The same source also builds an npm library (`src/index.ts` → `lib/`) that other plugins use for types and `getAPI()`.
- UI is **preact**, not React. Parsing uses **parsimmon**; dates and durations use **luxon**.
- Runs on desktop and mobile (`isDesktopOnly: false`) — no Node-only APIs.
- Fork of `blacksmithgu/obsidian-dataview`; the default branch is `master`.

## Commands

| Purpose | Command | Notes |
| --- | --- | --- |
| Install | `npm install` | CI uses Node 16; newer local versions work too |
| Dev build + watch | `npm run dev` | Outputs to `test-vault/.obsidian/plugins/dataview/`; open `test-vault` in Obsidian, the bundled hot-reload plugin reloads on rebuild |
| Production build | `npm run build` | Writes `build/main.js` and `lib/`; fails on type errors. The circular-dependency warnings come from luxon and are expected |
| Library only | `npm run lib` | Writes `lib/` |
| Tests | `npm test` | Jest, about 5 s, no Obsidian needed. Subset: `npx jest src/test/function` |
| Tests, watch | `npm run bdd` | Jest in watch mode |
| Format check / fix | `npm run check-format` / `npm run format` | Prettier on `src/` only. A Node `ExperimentalWarning` about localStorage comes from Prettier and is harmless |
| Type-check only | `npx tsc --noEmit -p tsconfig.json` | There is no npm script for this |
| Docs site | `cd docs && mkdocs serve` | Needs `pip install mkdocs-material mkdocs-redirects` |
| Install into a vault | `npm run build && ./scripts/install-built <vault-path>` | Writes into that vault — only when explicitly asked |

CI (`.github/workflows/test.yml`) runs `check-format`, `build` and `test`; all three must pass before a PR.

**Do not run** `scripts/release` or `scripts/beta-release`: they commit, push, publish to npm and create a GitHub release. The version lives in `package.json`, `manifest.json`, `manifest-beta.json` and `versions.json` and is bumped only by those scripts.

## Architecture

### Data flow

```
Obsidian vault
   │  metadataCache "resolve", vault "rename" / "delete"
   ▼
FullIndex (src/data-index/index.ts)             revision counter + sub-indices
   │  FileImporter → web workers
   ▼
parsePage (src/data-import/markdown-file.ts)    file text + Obsidian metadata → PageMetadata
   │  Transferable-encoded; links canonicalized back on the main thread
   ▼
index.pages: Map<path, PageMetadata>            plus tags, etags, links, prefix, csv, starred
   │  page.serialize(index) → SMarkdownPage rows { id, data }
   ▼
query engine (src/query/engine.ts)              executeCore: where → sort → limit → group → flatten
   │  expressions evaluated by Context (src/expression/context.ts)
   ▼
views (src/ui/)                                 preact components / renderers, refreshed on index change
```

1. **Startup.** `DataviewPlugin.onload()` (`src/main.ts`) creates `FullIndex`, the `DataviewApi` (also exposed as `window.DataviewAPI`), the markdown post-processors and the CodeMirror 6 editor extensions, then starts indexing.
2. **Indexing.** `FullIndex.reload(file)` handles `.md`/`.markdown` files only. On a file's first load it tries the IndexedDB cache (`src/data-import/persister.ts`); otherwise the file is read and sent to a web worker running `parsePage`. The result returns to the main thread, where `PageMetadata.canonicalize` resolves links (workers have no `metadataCache`), and lands in `index.pages` and the tag/link maps. CSV files are not indexed; they are read lazily through `CsvCache`.
3. **Querying.** `parseQuery` yields a `Query { header, source, operations }`. `executeList`, `executeTable`, `executeTask` and `executeCalendar` resolve the source to rows, apply the operations in the order written, then evaluate the header fields.
4. **Rendering.** Reading view: `DataviewApi.execute` / `executeJs` attach one `MarkdownRenderChild` per block (`src/ui/views/`); inline queries go through `DataviewInlineRenderer` / `DataviewInlineJSRenderer`, inline fields through `replaceInlineFields`. Live preview: CodeMirror 6 view plugins in `src/ui/lp-render.ts` (inline queries) and `src/ui/views/inline-field-live-preview.ts` (inline fields) replace source text with widgets.
5. **Refresh.** Every index change calls `index.touch()`, which increments `index.revision` and — debounced by `refreshInterval` — fires the `dataview:refresh-views` workspace event. A view re-renders when the revision it last saw differs.

Index state is observable through events on `app.metadataCache`: `dataview:index-ready` (initial indexing finished) and `dataview:metadata-change` with `"update"`, `"delete"` or `"rename"` as the first argument.

The only code that writes to the vault is `rewriteTask` (`src/ui/views/task-view.tsx`), triggered by checking a task in a task view.

### Directory map

File names on the right are relative to the directory on the left.

| Path | Responsibility |
| --- | --- |
| `src/main.ts` | Plugin entry: settings tab, post-processor registration, editor extensions, commands |
| `src/settings.ts` | `QuerySettings`, `ExportSettings`, `DataviewSettings` and their defaults |
| `src/data-model/value.ts` | `Literal`, `Link`, `Widget`, the `Values.*` helpers, `Grouping` |
| `src/data-model/markdown.ts` | `PageMetadata` and `ListItem` (indexed form) with `serialize()` |
| `src/data-model/serialized/markdown.ts` | `SMarkdownPage`, `SListItem`, `STask` — the shape queries and `dv` see |
| `src/data-model/transferable.ts` | Encoding for crossing the worker boundary and the cache |
| `src/data-import/` | File parsing: `markdown-file.ts`, `inline-field.ts`, `csv.ts`, `web-worker/`, `persister.ts` |
| `src/data-index/` | `FullIndex` and sub-indices; `source.ts` (source AST); `resolver.ts` (source → paths → rows) |
| `src/expression/` | Expression language: `field.ts` (AST), `parse.ts` (`EXPRESSION` parser), `context.ts` (evaluator), `binaryop.ts`, `functions.ts` |
| `src/query/` | DQL: `query.ts` (AST), `parse.ts` (`QUERY_LANGUAGE`), `engine.ts` (executor) |
| `src/api/` | `plugin-api.ts` (`DataviewApi`), `inline-api.ts` (`dv`), `data-array.ts` (`DataArray`), `result.ts` (`Result`) |
| `src/ui/` | `render.ts` (imperative value rendering), `markdown.tsx` (preact base), `refreshable-view.ts`, `views/`, `lp-render.ts`, `export/markdown.ts` |
| `src/util/` | `normalize.ts` (names, dates, durations), `locale.ts`, `media.ts`, `hash.ts` |
| `src/typings/` | Ambient typings augmenting `obsidian` (`dataview:*` events, `window.DataviewAPI`) and the `web-worker:*` import |
| `src/test/` | Jest tests, grouped by module |
| `docs/` | MkDocs site; pages are in `docs/docs/` |
| `test-vault/` | Vault for manual testing; `npm run dev` deploys into it |

## Core concepts

- **`Literal`** is the universal value type: boolean, number, string, `DateTime`, `Duration`, `Link`, array, `DataObject`, function, `null`, `HTMLElement`, `Widget`. Inspect it with `Values.*` (`isDate`, `isLink`, `wrapValue`, `typeOf`, `compareValue`, `toString`, `deepCopy`), never with `typeof`.
- **`Result<T, E>`** is the error channel for parsing and evaluation: `Result.success(x)` / `Result.failure(msg)`, checked through `.successful`. Evaluation errors are values, not exceptions.
- **`DataArray<T>`** is a `Proxy` over an array with a chainable API (`where`, `map`, `sort`, `groupBy`, …) and auto-flattening field access (`dv.pages("#x").file.name`).
- **ASTs are plain discriminated objects** built with helpers: `Fields.*` (expressions), `Sources.*` (`FROM` clauses), `QueryFields.*`. Parse with `parseField`, `parseQuery` or `EXPRESSION.<rule>.tryParse`.
- **`DataviewApi`** is the global API; **`DataviewInlineApi`** is the `dv` object inside DataviewJS and mostly forwards to it with the current file as origin.

## Conventions

- **Imports** use paths rooted at `src/` (`baseUrl`), without an alias prefix: `import { Result } from "api/result";`. Relative imports (`./field`) are also used; follow the file you are editing. `"index"` means `src/index.ts` (the library entry), `"data-index"` means `src/data-index/index.ts`.
- **Formatting** is Prettier, pinned to exactly `2.3.2`: 4 spaces, 120 columns, double quotes, `arrowParens: avoid`. Don't upgrade it or reformat with another version. Only `src/` is covered; root configs are hand-formatted.
- **TypeScript** is strict-ish, not `strict`: `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `noUnusedLocals` and `noImplicitReturns` are on, so unused locals and imports fail the build. JSX is preact (`jsxFactory: "h"`) and `.tsx` lives only under `src/ui/`.
- **Comments, identifiers and docs are in English**; exported symbols carry `/** */` doc comments.
- **User-facing errors are rendered, not thrown**: `renderErrorPre(container, "Dataview: ...")` or `<ErrorPre>`.
- **CSS** goes in the root `styles.css`, which ships with the plugin. Wrap markup in the `dataview` class.
- **Settings**: add the field to the interface and defaults in `src/settings.ts`, then the control in `GeneralSettingsTab` (`src/main.ts`). If it affects rendered output, call `plugin.index.touch()` in its `onChange`.
- **Public contracts.** The `dv` API, DQL syntax, `SMarkdownPage` / `STask` fields, the exports of `src/index.ts` and the `dataview:*` events are relied on by other plugins and by users' notes. Deprecate — keep it working and mark it `@deprecated` — instead of renaming or removing. Existing examples: `subtasks`, `real` and `header` on list items.
- **DQL is sandboxed; DataviewJS is `eval`** with full plugin privileges and is disabled by default (`enableDataviewJs`). Don't add file or network access to `src/expression/`. The block and inline query entry points check `isDataviewDisabled(path)`; keep that check in new ones.
- **Commit messages** are short English subjects that reference the upstream issue or PR (`Fix inline rendering in reading view (#2377)`). `CHANGELOG.md` (mirrored to `docs/docs/changelog.md`) is maintained at release time, not per PR. Commits and pushes happen only when explicitly requested (rule 1).
- `cspell.json` is the project spell-check dictionary (editor-only, not run in CI); add new identifiers or names there when they get flagged.

## Constraints that are easy to break

- **Worker boundary.** Everything reachable from `runImport` in `src/data-import/web-worker/import-impl.ts` runs in a Web Worker: no `window`, `document`, `app` or `metadataCache`. Keep parsing pure and do main-thread work in `PageMetadata.canonicalize` or later. `import-impl.ts` must stay separate from the worker entry `src/data-import/web-worker/import-entry.ts`, because Jest's mock runs the former on the main thread.
- **Transferable encoding.** Values crossing the worker boundary or stored in the IndexedDB cache pass through `Transferable`, which knows `Map`, `Set`, `DateTime`, `Duration` and `Link`. Other class instances are flattened to plain objects, functions and DOM nodes silently become `undefined`, and unrecognized values throw `Unrecognized transferable value`. Keep cached data to the supported types.
- **Cache invalidation is keyed on `manifest.version`.** If you change what gets cached (`PageMetadata`, `ListItem`), old entries survive until the version changes. During development run the command **"Dataview: Drop all cached file metadata"**, or you will debug stale data.
- **Two value renderers.** `renderValue` (`src/ui/render.ts`, imperative) and `Lit` (`src/ui/markdown.tsx`, preact) implement the same logic independently. A change to one usually needs the other, plus `Values.toString` and `src/ui/export/markdown.ts` for text output. Inline-field rendering is likewise duplicated between the reading view (`src/ui/views/inline-field.tsx`) and live preview (`src/ui/views/inline-field-live-preview.ts`).
- **`Array.isArray` is globally patched** at the bottom of `src/api/data-array.ts` to also return `true` for `DataArray`. Use `DataArray.isDataArray` for a strict check.
- **Argument order differs.** `executeTask(query, origin, index, settings)` takes `origin` before `index`; `executeList`, `executeTable` and `executeCalendar` take `(query, index, origin, settings)`.
- **Evaluation semantics.** An unknown variable evaluates to `null`, so a missing field is not an error. `KEYWORDS` (`FROM`, `WHERE`, `LIMIT`, `GROUP`, `FLATTEN`) are not valid variable names — queries use `row.<name>` to reach those. In `executeCore` an operation fails only if every row fails; otherwise failing rows are dropped.
- **Editor extensions** are registered through one array, `cmExtension`, which must be mutated in place — see `updateEditorExtensions()`.
- `src/ui/lp-render.ts` is adapted from `obsidian-latex-suite` (MIT); keep its license header.

## Where to make a change

| To add… | Touch |
| --- | --- |
| a DQL function | `src/expression/functions.ts` (`FunctionBuilder`: typed variants, null variants, `.vectorize()`), register in `DEFAULT_FUNCTIONS` in the order of `docs/docs/reference/functions.md`, tests in `src/test/function/`, docs in that same file |
| a query clause or query type | `src/query/query.ts` (AST) → `src/query/parse.ts` → `src/query/engine.ts` → a view in `src/ui/views/` → `docs/docs/queries/` |
| an operator | `src/expression/binaryop.ts` (`createBinaryOps`); a new token also needs `src/expression/parse.ts` |
| a source type | `src/data-index/source.ts` → source parsers in `src/expression/parse.ts` → `src/data-index/resolver.ts` → `docs/docs/reference/sources.md` |
| a literal type or widget | `src/data-model/value.ts`, `src/data-model/transferable.ts`, indexing in `src/expression/context.ts`, both renderers, `src/ui/export/markdown.ts` |
| extracted metadata | `src/data-import/markdown-file.ts` → `src/data-model/markdown.ts` and `src/data-model/serialized/markdown.ts` → mind the cache note above → tests in `src/test/markdown/` |
| a `dv` method | `src/api/plugin-api.ts` and the forwarding wrapper in `src/api/inline-api.ts` → `docs/docs/api/code-reference.md` |
| a setting | `src/settings.ts` and `GeneralSettingsTab` in `src/main.ts` |

## Testing

- Tests are `src/test/**/*.test.ts`, grouped into `parse/`, `function/`, `data/`, `util/`, `api/` and `markdown/` directories under `src/test/`, and excluded from the library build.
- Only pure logic is covered: parsers, expression evaluation, functions, inline-field extraction, `DataArray`, `IndexMap`, `Transferable`. There is no Obsidian runtime in tests, so index and view code is verified manually in `test-vault`.
- Helpers in `src/test/common.ts`: `parseEval("1 + 1")`, `simpleContext()`, `simpleLinkHandler()`.
- `obsidian` and the web-worker importer are replaced automatically by `__mocks__/obsidian.ts` and `__mocks__/data-import/web-worker/import-manager.ts` (a same-thread importer). Extend the `obsidian` mock if you need more of its API; no `jest.mock()` call is needed.

## Before finishing a change

1. Run `npm run check-format` (then `npm run format` if it complains), `npm test` and `npm run build` — the same checks as CI.
2. Update `docs/` for anything user-visible. DQL functions and `dv` methods are documented by hand in `docs/docs/reference/functions.md` and `docs/docs/api/code-reference.md`.
3. Rendering, live-preview and indexing behaviour have no automated tests. Check them in `test-vault` with `npm run dev`, and say so in the summary if you could not.
4. If you came across network functionality, make sure it is recorded in `network.md` (rule 2).
