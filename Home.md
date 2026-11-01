# Tamdok Sources Documentation

Guides for writing JavaScript sources for the Tamdok app.

## What is a Tamdok source?

A source is a `.tamdok` ZIP package with a manifest (`source.json`) and a script (`index.js`). The app loads the script and calls methods on the `source` module for search, home, manga details, and chapter pages.

The format is similar to [Aidoku](https://github.com/Aidoku-Community/sources), but code is written in JavaScript instead of Rust/WASM.

## Where to start

1. [Getting started](https://github.com/Tamdok-MangaReader/sources-community/wiki/getting-started) - folder layout, first source, debugging.
2. [API reference](https://github.com/Tamdok-MangaReader/sources-community/wiki/api-reference) - all methods, data types, `ctx` context.
3. [Home layout](https://github.com/Tamdok-MangaReader/sources-community/wiki/home-layout) - scroller, grid, big scroller, chapter lists.
4. [Filters and settings](https://github.com/Tamdok-MangaReader/sources-community/wiki/filters-and-settings) - search, `filters.json`, settings.
5. [Publishing](https://github.com/Tamdok-MangaReader/sources-community/wiki/publishing) - build, registry, versioning.

## Examples in this repo

| Folder                                                | Description                                                                        |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `sources/template/`                                   | Minimal scaffold (search, detail, reader)                                          |
| `sources/en.asurascans/`                              | Full example: home, listings, filters, settings, API fallback                      |
| `sources/multi.mangaplus/`                            | Binary data: protobuf API, XOR-decrypted images via `getBytes` + `files.saveImage` |
| `sources/multi.mangafire/`                            | Request signing (VRF) and `getHome`                                                |
| `sources/en.batcave/`, `sources/en.readcomicsonline/` | Western comics with `viewer: "rtl"` by default                                     |
| `sources/ru.senkuro/`, `sources/ru.mangalib/`         | Templated sources (see [Templates](Templates))                                     |

## Comparison with Aidoku

| Feature                           | Tamdok JS                                              | Aidoku WASM                                                      |
| --------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------- |
| Language                          | JavaScript                                             | Rust                                                             |
| HTTP                              | `ctx.request.get/post/fetch`                           | Full net API in WASM                                             |
| Settings                          | `switch`, `select`, `text`, `link`, `group`, `section` | Full Aidoku schema incl. `multi-select`, `editable-list`, `page` |
| Home                              | `getHome()` returns JSON layout                        | `get_home` + partial results                                     |
| Filters                           | `getFilters()` or `filters.json`                       | `filters.json` or dynamic                                        |
| Locked chapters                   | `locked: true` on chapter objects                      | Same                                                             |
| Binary responses / decoded images | `ctx.request.getBytes`, `ctx.files.saveImage`          | Full net + image API                                             |
| ZIP/CBZ pages                     | `{ zipUrl, zipEntry? }` in `getPageList`               | `PageContent::Zip`                                               |
| Canvas / WebView JS               | Not available                                          | Available in WASM host                                           |

Tamdok JS works well for sites you can parse with HTTP and HTML (or JSON APIs).

## Conventions

- `info.id` must be unique (use a `.tamdok` suffix, e.g. `en.asurascans.tamdok`).
- Manga and chapter `key` values must be stable across calls.
- Pages are numbered from **1** (`page: 1` is the first page).
- Fill in `status`, `contentRating`, `viewer`, authors, and tags in `getMangaUpdate` when the site provides them.
- If `getPageList` can get image pixel sizes from the API, return `width` and `height` on each page so the reader can lay out webtoon strips correctly.
- Pages that need decoding (encrypted or split images) return `file://` URLs from `ctx.files.saveImage`; plain pages stay as remote `url`s.
- Western comics: return `viewer: "rtl"` when the repository wants right-to-left as the default.
- Do not block the UI: return partial data and set `hasNextPage` correctly.
- Annotate `source` with `TamdokSourceModule` (`types/tamdok.d.ts`) and run `npm run verify` (manifest checks + type check) before opening a pull request. The same checks run in CI. See [API reference → Types](https://github.com/Tamdok-MangaReader/sources-community/wiki/API-reference#types).

## Help

Issues and pull requests: [sources-community](https://github.com/Tamdok-MangaReader/sources-community/issues).

Tamdok app: [Tamdok](https://github.com/Tamdok-MangaReader/Tamdok).
