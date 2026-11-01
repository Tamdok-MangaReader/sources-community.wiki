How a source goes from your machine to users: local build, testing, versioning, the registry and the pull request process.

**Contents**

- [Check and build locally](#check-and-build-locally)
- [Testing in Tamdok](#testing-in-tamdok)
- [Versioning and release](#versioning)
- [Registry format](#indexminjson-format)
- [App version compatibility](#app-version-compatibility)
- [Pull request checklist](#pull-request-checklist)
- [Content rules](#nsfw)

# Build

## Check and build locally

```bash
npm install
npm run verify          # manifest, syntax and type checks
node scripts/build.mjs  # or: npm run build
```

See [Types and checks](Types-and-checks) for what `verify` covers.

The script:

1. Scans `sources/*` (except `template/`)
2. Writes `public/sources/<id>-v<version>.tamdok`
3. Copies icons to `public/icons/`
4. Writes `public/index.min.json` with registry metadata from `static/registry.json`

### Registry metadata

Create `static/registry.json`:

```json
{
  "name": "Tamdok Community"
}
```

Optional registry icon: place `static/registry-icon.png` (or set `"icon": "my-icon.png"` in `registry.json`). The build copies it to `public/icons/registry.png` and sets `iconURL` in `index.min.json`.

### Package contents

| ZIP path                | Source file                     |
| ----------------------- | ------------------------------- |
| `Payload/source.json`   | `source.json`                   |
| `Payload/index.js`      | `index.js`                      |
| `Payload/icon.png`      | `icon.png` (if present)         |
| `Payload/filters.json`  | `filters.json` (if present)     |
| `Payload/settings.json` | `settings` array in source.json |

# Test

## Testing in Tamdok

### Import a file

1. Settings > Sources > Import
2. Pick `.tamdok` from `public/sources/`

### Registry URL

Add this URL in Tamdok settings (after GitHub Pages deploy):

```
https://tamdok-mangareader.github.io/sources-community/index.min.json
```

Or open the one-click page (redirects into Tamdok → Settings → Sources):

```
https://tamdok-mangareader.github.io/sources-community/open.html
```

Deep link format used by `open.html`:

```
tamdok://settings/sources?registry=<url-encoded-registry-url>
```

### Sync from the Tamdok app repo

If you have both repos cloned:

```bash
# in the Tamdok repo
pnpm run sync:sources
```

# Release

## Versioning

- `info.version` in `source.json` is an integer.
- Bump it whenever parsing changes so users get an update.
- Filename pattern: `{id}-v{version}.tamdok`

For breaking changes (e.g. manga `key` format), document in the PR and migrate keys in `getMangaUpdate` when possible.

In pull requests `npm run check -- --base origin/main` (run by CI) warns when a changed source keeps its previous `info.version`.

## GitHub Pages

Two workflows run in `.github/workflows/`:

- `check.yaml` runs the checks, the type check and a trial build on every pull request and push.
- `build.yaml` repeats the checks on push to `main`, builds the packages and publishes `public/`. A failing check stops the deploy.

After merge:

1. Check Actions
2. Open the Pages URL
3. Confirm `index.min.json` lists your source

## Pull request checklist

- [ ] `npm run verify` passes (CI runs it too)
- [ ] Unique `info.id`
- [ ] `version` bumped if the source was already in the registry
- [ ] 128x128 PNG icon when possible
- [ ] Search, detail, chapters, and reader tested on the live site
- [ ] No hardcoded personal tokens
- [ ] `contentRating` matches site content
- [ ] Short PR description: site name and what you tested

# Registry

## index.min.json format

```json
{
  "name": "Tamdok Community",
  "iconURL": "icons/registry.png",
  "sources": [
    {
      "id": "en.asurascans.tamdok",
      "name": "Asura Scans",
      "version": 3,
      "iconURL": "icons/en.asurascans.tamdok-v3.png",
      "downloadURL": "sources/en.asurascans.tamdok-v3.tamdok",
      "languages": ["en"],
      "contentRating": 0,
      "baseURL": "https://asurascans.com",
      "minAppVersion": "1.3",
      "maxAppVersion": "1.0.0"
    }
  ]
}
```

`baseURL` comes from `info.url` in `source.json`. Registry `name` and `iconURL` come from `static/registry.json` and `static/registry-icon.png` at build time.

## App version compatibility

`info.minAppVersion` and `info.maxAppVersion` are copied into the registry (`index.min.json`) and enforced by Tamdok:

- A source whose `minAppVersion` is newer than the installed app is shown in **Available** with a "Needs app X+" note and cannot be installed; updates to it are not offered.
- `maxAppVersion` blocks installation on newer apps in the same way.
- Versions are compared numerically part by part (`1.10` is newer than `1.9`).
- Only Tamdok (`.tamdok`) entries are checked. Aidoku `.aix` entries use Aidoku's own version numbers and are never blocked.
- Sideloaded `.tamdok` files are not checked.

Set `minAppVersion` to the first app release that has every feature the source uses, for example the release that added `ctx.request.getBytes` and `ctx.files.saveImage` for `multi.mangaplus`.

## minAppVersion

If the source relies on newer app APIs (e.g. home `filters`), set the minimum Tamdok version that supports them.

# Rules

## NSFW

Set `"contentRating": 1` or `2` in `source.json`. Users can hide NSFW sources in Tamdok settings.

## Ethics

- Respect robots.txt and site terms of service.
- Do not bypass paywalls without permission.
- Respect rate limits; avoid hundreds of parallel requests from a single method.
