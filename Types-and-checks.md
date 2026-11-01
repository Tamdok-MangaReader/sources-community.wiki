Tools that catch mistakes before a source reaches users: type definitions for the editor, local checks and the CI that runs them.

**Contents**

- [Type definitions](#type-definitions)
- [Local checks](#local-checks)
- [Continuous integration](#continuous-integration)

## Type definitions

`types/tamdok.d.ts` describes the whole source API. It exists in both `sources-community` and `sources`. Use it through a JSDoc comment, without any build step:

```javascript
/** @type {import("../../types/tamdok").TamdokSourceModule} */
const source = {
  async getSearchMangaList({ query, page }, ctx) {
    // `ctx.request.` suggests get / post / fetch / getBytes
    return { entries: [], hasNextPage: false };
  },
};
module.exports = { source };
```

The editor then suggests the methods of `ctx`, the parameters of every source method and the fields of the objects you return. The comment is ignored at runtime and the types are not included in the `.tamdok` package.

### Available types

| Type | Describes |
| ---- | --------- |
| `TamdokSourceModule` | The object in `module.exports = { source }`: every method and its signature |
| `TamdokSourceContext` | The `ctx` argument: `request`, `defaults`, `cookies`, `files`, `sourceId` |
| `TamdokRequest`, `TamdokResponse` | `ctx.request.*` and what it returns (`text`, `json`, `html`, `bytes`) |
| `Manga`, `Chapter`, `Page`, `MangaPageResult` | Data returned to the app |
| `Listing`, `FilterDefinition`, `FilterValue`, `SourceListParams` | Listings and filters |
| `HomeLayout`, `HomeComponent` | `getHome` result (see [Home layout](Home-layout)) |
| `TamdokSourceManifest`, `SourceInfo`, `TamdokSettingDefinition` | Shape of `source.json` |

### Good to know

- **Lenient by design.** `tsconfig.json` uses `strict: false`. `status`, `contentRating`, `viewer` and `kind` suggest the documented values but accept any string, and filters built dynamically are accepted too. The app validates them at runtime.
- **HTML is not a browser DOM.** `response.html()` is a node-html-parser element: use `querySelector`, `querySelectorAll`, `getAttribute` and `.text`. Without `node-html-parser` installed it is typed as `any`.
- **Loosely typed helpers.** `ctx.defaults.get` and `ctx.cookies` return `any`.
- **Fatal errors.** Set `error.fatal = true` to stop the app from retrying a failed request (declared in `types/globals.d.ts`).
- **Templates.** `CONFIG` and `HOOKS` are declared in `types/globals.d.ts` (`sources-community` only). See [Templates](Templates).
- **Keep in sync.** The file mirrors `parsers/shared/types.ts` in the Tamdok app repository. Update both when the API changes.

## Local checks

```bash
npm install
npm run verify      # check + typecheck
npm run check       # manifests and scripts
npm run typecheck   # tsc -p .
```

`npm run check` runs `scripts/check.mjs` on every source without building it:

| Check | Level |
| ----- | ----- |
| `source.json` exists and is valid; `info.id`, `info.name` present | error |
| `info.version` is a positive integer | error |
| `info.id` is unique across the repository | error |
| `info.contentRating` is `0`, `1` or `2`; `info.url` / `info.urls` are valid URLs | error |
| Setting ids are unique (groups included) | error |
| `index.js` parses and assigns `module.exports` (templated sources are expanded first) | error |
| `filters.json` is valid JSON | error |
| `info.id` ends with `.tamdok` | warning |
| `icon.png` is present | warning |
| Files changed since the base branch but `info.version` is unchanged (`--base <ref>`, used in pull requests) | warning |

Errors exit with code 1. A warning about the version also appears when only a comment changed; ignore it in that case.

## Continuous integration

| Workflow | Runs on | Steps |
| -------- | ------- | ----- |
| `check.yaml` | pull requests and pushes | `check` (with `--base` in pull requests), `typecheck`, a trial `build` |
| `build.yaml` | push to `main` | `check`, `typecheck`, `build`, deploy to GitHub Pages |

A failing check blocks the deploy, so a broken source never reaches the registry. See [Publishing](Publishing).
