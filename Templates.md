# Templates

Many sites run the same engine (Madara, MangaThemesia, LibGroup, ...). Instead of copying one `index.js` per site, put the shared code in `templates/<name>/` and keep only a small `source.json` per site. This is the same idea as Aidoku's template crates (`templates/madara` + a thin `src/lib.rs` per source).

At build time `scripts/lib/compose.mjs` expands a templated source into a normal, self-contained `.tamdok` package, so the app needs no template support.

## Layout

```
templates/libgroup/
  template.js     shared code
  template.json   manifest defaults
  filters.json    optional fallback filters
  icon.png        optional fallback icon
sources/ru.mangalib/
  source.json     info + "template" + "config"
  index.js        optional hooks
  filters.json    optional, overrides the template's
  icon.png        optional, overrides the template's
```

A source without a `"template"` key works exactly as before.

## source.json

```json
{
  "info": {
    "id": "ru.mangalib.tamdok",
    "name": "MangaLib",
    "version": 7,
    "url": "https://mangalib.me",
    "contentRating": 1
  },
  "template": "libgroup",
  "config": {
    "siteId": 1,
    "siteName": "MangaLib",
    "baseUrl": "https://mangalib.me"
  },
  "settingsOverrides": {
    "apiUrl": { "default": "https://api.cdnlibs.org" }
  }
}
```

| Key                 | Meaning                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `template`          | Folder name under `templates/`                                                                                                       |
| `config`            | Values handed to the template code as `CONFIG`; merged over `config` defaults from `template.json`                                   |
| `settingsOverrides` | `{ "<setting id>": { ...fields } }`, shallow-merged into the template's setting with that id (arrays such as `options` are replaced) |
| anything else       | `info`, `listings`, `settings`, ... are deep-merged over the template's `template.json` (objects merge, arrays replace)              |

## template.json

Same shape as `source.json` (without `template`), plus:

| Key              | Meaning                                                          |
| ---------------- | ---------------------------------------------------------------- |
| `config`         | Default config values                                            |
| `requiredConfig` | Config keys every source must provide; the build fails otherwise |

Strings may contain `{{config.baseUrl}}` or `{{info.url}}`. A string that is exactly one placeholder keeps the value's type. An unresolved placeholder fails the build.

## template.js

Plain script with two injected globals:

- `CONFIG`: the merged config object.
- `HOOKS`: whatever the source's own `index.js` exports via `module.exports` (an empty object if the source has no `index.js`).

Both are declared in `types/globals.d.ts`. Annotate the template's `source` with `/** @type {import("../../types/tamdok").TamdokSourceModule} */` to get the same autocomplete and checks as in a regular source.

It must define a top-level `const source = { ... }`. Do not write `module.exports`; the builder adds it. Start the file with `/* global CONFIG, HOOKS */`.

Per-site differences that config cannot express go into hooks:

```javascript
// sources/en.toonily/index.js
module.exports = {
  modifyRequest(init) {
    return {
      ...init,
      headers: { ...init.headers, Cookie: "toonily-mature=1" },
    };
  },
};
```

```javascript
// templates/madara/template.js (excerpt)
const headers = HOOKS.modifyRequest ? HOOKS.modifyRequest(init) : init;
```

The hook names are a contract between a template and its sources; document them at the top of `template.js`.

## Workflow

- Preview what will be published: `node scripts/emit.mjs ru.mangalib` writes `.build/ru.mangalib/{index.js,source.json}` (use it in `test.js`).
- Build everything: `node scripts/build.mjs`.
- **Changing a template changes every source that uses it.** Bump `info.version` in each dependent `source.json`, otherwise the app will not see an update.
