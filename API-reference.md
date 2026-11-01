The source module is exported as `module.exports = { source }`. All methods are async. The second argument is always `ctx` (Tamdok context).

## Types

`types/tamdok.d.ts` (in both `sources-community` and `sources`) describes the whole API. Use it through a JSDoc annotation, no build step needed:

```javascript
/** @type {import("../../types/tamdok").TamdokSourceModule} */
const source = {/* ... */};
```

| Type                                                             | Describes                                                                                                      |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `TamdokSourceModule`                                             | The object in `module.exports = { source }`: every method and its signature                                    |
| `TamdokSourceContext`                                            | The `ctx` argument: `request`, `defaults`, `cookies`, `files`, `sourceId`                                      |
| `TamdokRequest`, `TamdokResponse`                                | `ctx.request.*` and what it returns (`text`, `json`, `html`, `bytes`)                                          |
| `Manga`, `Chapter`, `Page`, `MangaPageResult`                    | Data returned to the app                                                                                       |
| `Listing`, `FilterDefinition`, `FilterValue`, `SourceListParams` | Listings and filters                                                                                           |
| `HomeLayout`, `HomeComponent`                                    | `getHome` result (see [Home layout](https://github.com/Tamdok-MangaReader/sources-community/wiki/Home-layout)) |
| `TamdokSourceManifest`, `SourceInfo`, `TamdokSettingDefinition`  | Shape of `source.json`                                                                                         |

Run `npm run typecheck` from the repository root (`tsconfig.json` is included). `npm run check` validates manifests and scripts, and `npm run verify` runs both; the same checks run in CI on every pull request.

Things to know:

- The check is lenient (`strict: false`). `status`, `contentRating`, `viewer` and `kind` suggest the documented values but accept any string, and filters built dynamically are accepted too. The app validates them at runtime.
- `response.html()` is a node-html-parser element, not a browser DOM: use `querySelector`, `querySelectorAll`, `getAttribute`, `.text`. If `node-html-parser` is not installed in the repository, `html()` is typed as `any`.
- `ctx.defaults.get` and `ctx.cookies` are typed as `any`.
- Set `error.fatal = true` to stop the app from retrying a failed request (declared in `types/globals.d.ts`).
- In templates, `CONFIG` and `HOOKS` are declared in `types/globals.d.ts` (`sources-community` only).
- The file mirrors `parsers/shared/types.ts` in the Tamdok app repository. Update both when the API changes.

## Context (ctx)

```javascript
{
  sourceId: "en.example.tamdok",
  request: { get, post, fetch, getBytes },
  defaults: { get, set },
  cookies: Promise<object | null>,   // cookies saved by the source's web login
  files: { saveImage }
}
```

### ctx.defaults

```javascript
const value = ctx.defaults.get("apiDomain", "https://api.example.com");
await ctx.defaults.set("sessionToken", "abc");
```

- `get(key, fallback?)` reads user settings from the app, merged with defaults from `source.json`.
- `set(key, value)` updates the in-memory value for the current app session only. It does **not** write back to Tamdok settings storage. Use it for temporary tokens or cached values during a request chain.

See [filters-and-settings](https://github.com/Tamdok-MangaReader/sources-community/wiki/filters-and-settings) for the settings schema.

### ctx.request

All three methods accept optional `RequestInit` (`method`, `headers`, `body`, …).

```javascript
const response = await ctx.request.post(url, {
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ q: query }),
});
```

`get`, `post` and `fetch` resolve to a buffered response: `status`, `url`, `text()`, `json()` and `html()` (a [node-html-parser](https://github.com/taoqf/node-html-parser) element: `querySelector`, `querySelectorAll`, `getAttribute`, `.text`, `.rawText`, `.innerHTML`). They can be called repeatedly on the same response. Avoid `:has()` / `:contains()` in selectors; loop over elements and check `.text` instead.

Always use `ctx.request`, never `fetch()` directly: requests go through the shared layer (per-host throttling, retries, Cloudflare clearance, short GET cache).

The runtime merges your headers with defaults (User-Agent, Referer, Accept). See [getting-started](https://github.com/Tamdok-MangaReader/sources-community/wiki/getting-started#4-http-and-html).

### ctx.request.getBytes

Binary GET for protobuf APIs and encrypted images. It skips the GET cache and request sharing, and the body is read with `await response.bytes()` (a `Uint8Array`). `text()` / `json()` still work on text bodies; `bytes()` throws on responses that did not come from `getBytes`.

```javascript
const response = await ctx.request.getBytes(url, {
  headers: { Referer: base },
});
const bytes = await response.bytes();
```

### ctx.files.saveImage

`await ctx.files.saveImage(bytes, "jpg")` stores a `Uint8Array` in the app cache and returns a `file://` URI. Return it as the `url` of a page when the image must be decoded or decrypted first. Files older than two days are pruned automatically; downloading a chapter copies them into the download folder, so offline reading keeps working. Extension defaults to `jpg`.

```javascript
const plain = bytes.map((b, i) => b ^ key[i % key.length]);
return { url: await ctx.files.saveImage(plain, "jpg") };
```

### ctx.cookies

A **promise** (not a plain object) that resolves to the cookies captured by the source's web login, or `null`. Always `await` it and tolerate `null`/`undefined`:

```javascript
const cookies = (await ctx.cookies) ?? {};
```

---

## Core methods (minimal source)

A usable source needs these three methods.

### getSearchMangaList(params, ctx)

Search and browse.

**params:**

```javascript
{
  query: "naruto",     // string, may be empty
  page: 1,             // page number, starts at 1
  filters: [ ... ]     // FilterValue array, see filters-and-settings
}
```

**returns:**

```javascript
{
  entries: [ { key, title, cover?, url? }, ... ],
  hasNextPage: true
}
```

### getMangaUpdate(manga, needsDetails, needsChapters, ctx)

Series details and chapter list.

| Flag            | Fill in                                                                          |
| --------------- | -------------------------------------------------------------------------------- |
| `needsDetails`  | title, cover, description, authors, artists, tags, status, contentRating, viewer |
| `needsChapters` | `manga.chapters`                                                                 |

**manga.chapters[]:**

```javascript
{
  key: "42",              // stable chapter id
  title: "Chapter 42",
  chapterNumber: 42,
  volumeNumber: 1,
  dateUploaded: 1700000000,  // unix seconds
  scanlators: ["Group"],
  url: "https://...",
  language: "en",
  thumbnail: "https://...",
  locked: false
}
```

**status:** `ongoing` | `completed` | `hiatus` | `cancelled` | `unknown`

**contentRating:** `safe` | `suggestive` | `nsfw`

**viewer:** `default` | `ltr` | `rtl` | `webtoon` | `vertical`

Descriptions may use `\n\n`-separated blocks. The app parses libgroup-style text:

- A block with star characters and a numeric score → star rating on the detail screen
- A block starting with `Альтернативные названия:` or `Alt titles:` → alternative titles
- The first other block → synopsis (supports `<br>` line breaks)

Example:

```javascript
description: [
  "Story summary with <br> line breaks.",
  "★★★★✮ 4.5",
  "Alt titles:<br>Alt Title 1<br>Alt Title 2",
].join("\n\n");
```

Mark chapters that require login with `locked: true`. Filter them in `getMangaUpdate` when a setting like `showLocked` is off.

### getPageList(manga, chapter, ctx)

Pages for the reader.

**returns:** array of `Page`:

```javascript
// Image URL
{ url: "https://cdn.example/page.jpg", thumbnail?: "...", width?: 720, height?: 4000 }

// Text page
{ text: "..." }

// ZIP/CBZ (app downloads and unpacks image entries)
{ zipUrl: "https://.../chapter.zip", zipEntry?: "optional/path/filter", thumbnail?: "..." }
```

`width` and `height` are optional pixel sizes of the image. If the site or API already knows them, return both. The reader uses them to reserve the correct page height **before** the image downloads. That avoids cropped webtoon strips and “skipped” pages while the file is still loading.

- Values are CSS pixels of the **full** image (`720` × `4000`, not a display size).
- Send **both** or neither. A single dimension is ignored.
- Omit them when the size is unknown; the reader will measure the image on load.
- ZIP pages do not need `width`/`height` — the archive is unpacked first.

Example (JSON API that includes dimensions):

```javascript
return pages.map((page) => ({
  url: page.url,
  ...(page.width > 0 ? { width: page.width } : {}),
  ...(page.height > 0 ? { height: page.height } : {}),
}));
```

See [en.asurascans](https://github.com/Tamdok-MangaReader/sources-community/tree/main/sources/en.asurascans) for a live source that does this.

ZIP pages are expanded automatically: the app downloads the archive, extracts image files (sorted naturally), and converts them to data URLs for the reader. Use `zipEntry` to filter paths inside the archive.

---

## Optional methods

### getHome(ctx)

Custom home screen. Returns `{ components: HomeComponent[] }`. See [home-layout](https://github.com/Tamdok-MangaReader/sources-community/wiki/home-layout).

### getListings(ctx)

Dynamic browse tabs. If omitted, `listings` from `source.json` is used.

```javascript
[
  { id: "popular", name: "Popular", kind: "grid" },
  { id: "latest", name: "Latest", kind: "list" },
];
```

`kind`: `grid` or `list`.

### getMangaList(listing, page, ctx)

Paginated listing for a browse tab. Same return shape as `getSearchMangaList`.

### getFilters(ctx)

Dynamic search filters. Alternative to `filters.json`. See [filters-and-settings](https://github.com/Tamdok-MangaReader/sources-community/wiki/filters-and-settings).

---

## Manga type (minimal vs full)

Minimum for lists:

```javascript
{ key: "series-slug", title: "Title", cover: "https://..." }
```

Full object after `getMangaUpdate`:

```javascript
{
  key: "series-slug",
  title: "Title",
  altTitles: ["Title1", "Title2", ...],
  cover: "https://...",
  url: "https://...",
  description: "Synopsis...",
  authors: ["Author"],
  artists: ["Artist"],
  tags: ["Action", "Fantasy"],
  status: "unknown" | "ongoing" | "completed" | "hiatus" | "cancelled",
  contentRating: "safe" | "suggestive" | "nsfw",
  rating: "4.6",
  viewer: "default" | "rtl" | "ltr" | "webtoon" | "vertical",
  chapters: [ ... ]
}
```

`key` must be consistent across search, home, listings, and detail.

---

## Normalization

The app expects camelCase (`chapterNumber`). If you return snake_case (`chapter_number`), the Tamdok runtime normalizes chapter fields.

---

## Call order in the app

1. **Sources / Home** - `getListings`, `getHome`, sometimes `getMangaList` for empty sections
2. **Search** - `getFilters`, `getSearchMangaList`
3. **Listing tab** - `getMangaList`
4. **Manga detail** - `getMangaUpdate(manga, true, true)`
5. **Reader** - `getPageList`

Home may also call `getMangaUpdate(manga, true, false)` to enrich big scroller cards (authors, tags, description).

---

## Errors

Throw `Error` with a clear message; it is shown to the user. For empty results, return `{ entries: [], hasNextPage: false }` instead of throwing.

---

## Example flow (Asura Scans)

See [sources/en.asurascans/index.js](../sources/en.asurascans/index.js):

- `getHome` parses Trending and Latest Updates HTML sections
- `getFilters` + `getSearchMangaList` build browse URLs
- `getMangaUpdate` uses the chapters API with HTML fallback
- `getPageList` tries the pages REST API, then Astro props. When the payload includes image sizes, each page also returns `width` and `height`.
