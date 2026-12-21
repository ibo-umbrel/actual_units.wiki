Everything is TypeScript, including the build scripts, which Node runs directly.

## Requirements

- Node.js 22.18 or newer
- pnpm (the version is pinned in `package.json`, currently `pnpm@10.33.0`)
- Chrome or Edge, only for `pnpm store-assets`

## Setup

```sh
pnpm install
```

## Scripts

```sh
pnpm dev            # rebuild Chrome build on change into dist/chrome/
pnpm dev:firefox    # same for Firefox into dist/firefox/
pnpm build          # production build of both browsers
pnpm build:chrome   # production build of Chrome only
pnpm build:firefox  # production build of Firefox only
pnpm typecheck      # tsc --noEmit
pnpm test           # unit tests
pnpm check          # typecheck + tests + production build
pnpm package        # build and zip each browser into release/
pnpm icons          # regenerate src/icons/*.png from scripts/icons.ts
pnpm store-assets   # render the store logo and promo tiles in docs/publication/ (needs Chrome or Edge)
pnpm publish:edge   # upload release/…-chrome.zip to Edge Add-ons and submit it (needs EDGE_* env vars)
```

`pnpm store-assets` and `pnpm publish:edge` are for publishing. See [Releasing](Releasing) and
[Store listings](Store-Listings).

## Dev builds

`pnpm dev` and `pnpm dev:firefox` build without minifying and with inline source maps, then watch
for changes. Static files (the manifest, icons and HTML pages) are only copied when the watch starts,
so restart it after changing them.

After a rebuild, reload the extension in the browser and refresh the tab you're testing on.

Every build first deletes the whole `dist/` folder.

## Project layout

```
src/
  background/   service worker (install handler)
  content/      content script: pass scheduling and popup messaging (index.ts), quality menu
    players/    one module per player type (youtube, embedded, patreon, crunchyroll, html) behind PlayerFeature
  inpage/       page-context scripts: YouTube player bridge, Patreon HLS filter, Crunchyroll DASH filter
  popup/        toolbar popup
  options/      settings page
  shared/       tiers & quality selection, HLS and DASH helpers, settings, saved picks, message constants
  styles/       design tokens (Windows 11 / Fluent), shared by ui.css and the quality menu
  ui.css        popup and settings page components
  manifest.json Chromium manifest; version is filled in from package.json at build time
tests/          unit tests (node:test)
scripts/        build & packaging; targets.ts derives the Firefox manifest from the Chromium one
docs/           store listing assets and store review notes
```

How the parts work together is on [Architecture](Architecture).

## Tests

The unit tests use Node's built-in test runner (`node:test` and `node:assert/strict`), with no extra
test library.

```sh
pnpm test
```

| File | Covers |
| --- | --- |
| `tests/tiers.test.ts` | Display limit, quality steps, the decision, settings normalizing |
| `tests/quality.test.ts` | Auto Choose limits and HLS targets for manual picks |
| `tests/hls.test.ts` | Playlist limiting, rendition heights, hls.js level capping |
| `tests/youtube-url.test.ts` | Which URLs are watch pages and which are embeds |
| `tests/targets.test.ts` | Chrome and Firefox manifests |

The tests cover the shared logic and the build targets. The content script, in-page scripts and UI
are tested by hand in the browser. `docs/store-review-notes.md` in the repository has a step-by-step
test on YouTube and Patreon.

## Before you push

```sh
pnpm check
```

This is what CI runs on every push to `main` and every pull request. See [Contributing](Contributing).

## Icons

The icons in `src/icons/` are generated. To change them, edit `scripts/icons.ts` and run:

```sh
pnpm icons
```

## Files that are not committed

`.gitignore` keeps these out of the repository: `node_modules/`, `dist/`, `release/`, every `*.zip`,
`*.crx` and `*.pem` (packaged builds and signing keys), `.env` files and editor folders.
