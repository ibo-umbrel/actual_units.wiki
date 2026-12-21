The main technical choices in Actual Units and why they were made. The reasons come from the code
comments, the changelog and the project docs. Where a reason isn't written down anywhere, this page
says so.

## Quality

### Why the 16:9 fit

Most videos are 16:9. On a portrait, narrow or ultrawide screen, the screen height alone gives the
wrong answer: a 1080 × 1920 portrait screen is 1920 lines tall, but a 16:9 video on it is only 607
lines tall. So the display limit is `min(height, width × 9 / 16) × devicePixelRatio`. This came in
0.3.0, so these screens "get a sensible tier".

### Why the device pixel ratio

With scaling, the browser reports a smaller screen than the panel really is. A 4K panel at 150%
reports 2560 × 1440. Multiplying by the device pixel ratio gets back to the real 2160 lines, so a 4K
panel gets 4K.

### Never ask for a quality the player doesn't have

`pickAvailableTier()` picks the best available quality at or below the target, and the lowest one
when all are above it. Before 0.3.0 an unavailable quality could be requested when every quality
was above the target.

### Only touch the player when it needs to change

The YouTube feature only calls the player when the current quality differs from the picked one.
Since 0.3.0 the extension also stopped using a full-page `MutationObserver` that fired on every DOM
change. Passes are now driven by specific events, debounced, and never run at the same time.

### Retry after YouTube navigation

YouTube's player API can be ready only some time after its navigation events fire. So after
start-up and after each YouTube navigation, extra passes run at 400 ms, 1.2 s and 3 s.

## Structure

### One `PlayerFeature` per player type

Since 1.0.1 each player type is its own module behind one interface, and the shared quality logic
is in `src/shared/quality.ts`. Adding a site means writing one feature and listing it, without
touching the others.

The `ownsPage` flag exists for sites where the feature *is* the quality control. When YouTube
control is off, the generic HTML5 feature must not take over YouTube pages. Patreon doesn't own
the page, so with Patreon control off the generic feature can still report the video.

### Frames only answer the popup when they control a player

A YouTube embed inside a Patreon post shares the tab with the Patreon page. Both content scripts get
the popup's message. A frame only answers when it is the top frame or controls a player, so an empty
frame never hides the page's real answer.

### One shared module set, bundled per entry point

In 0.3.0 the project was reorganized into one set of shared modules bundled with esbuild, replacing
duplicate modules. Each entry point (background, content script, in-page scripts, popup, settings) is
its own bundle.

## Talking to the page

### Why the YouTube bridge runs in the page

Content scripts run in an isolated world and can't call functions the page adds to its elements,
such as the YouTube player's `setPlaybackQuality`. So a small script that ships with the extension
is added to YouTube's page and called through `window.postMessage`. It is loaded from the
extension's own files through `web_accessible_resources`, so no remote code is involved.

Both the bridge and the HLS filter set a marker on `window`, so adding them a second time doesn't
stack listeners. Before 0.3.0, re-injecting the bridge did stack them.

### Running embedded YouTube inside the frame

Since 0.5.0 the content script also runs inside `youtube.com/embed/` and
`youtube-nocookie.com/embed/` frames. That way embeds work the same whatever site holds them. The
top-level `youtube.com/embed/` page is excluded from the general content script entry, so it isn't
matched twice.

## Patreon: limiting the stream

### Why not just set a quality

Patreon's player has no quality API. What it does use is an HLS stream, played by hls.js. So the
extension limits what the stream offers instead of telling the player what to pick.

### Running at `document_start` in the page

`inpage/hls-filter.js` is a content script in the page's `MAIN` world, run at `document_start`. It
has to be in the page before Patreon's player loads, so it can wrap `fetch` and `XMLHttpRequest`
and see the first playlist.

### Catching hls.js players

Removing qualities from the playlist only affects playlists loaded afterwards. To change a video
that is already playing, the extension needs the page's hls.js instance.

hls.js assigns `this._autoLevelCapping = -1` in its constructor. The filter puts a temporary
accessor for `_autoLevelCapping` on `Object.prototype`. When the constructor makes that
assignment, the accessor sees the new instance, records it, and turns the property back into a
normal own property, so hls.js behaves exactly as before.

### Keeping every quality for a caught player

When an hls.js player is caught, the playlist is left whole and the limit goes through the player's
API (`autoLevelCapping`) instead. Raising the limit or picking a quality then needs no reload. In
1.0.1 this replaced reloading the stream, which blanked the video for seconds.

For players that aren't caught, qualities are still removed from the playlist. A raised limit then
reloads the playlist from the current position.

### `nextLevel` and back to adaptive

To reach a new limit at once, the filter sets hls.js's `nextLevel`, which flushes the buffer ahead
and switches on the next fragment. `currentLevel` would switch faster, but stalled playback in
testing with hls.js 1.7.

`nextLevel` also puts hls.js into manual mode, where it ignores `autoLevelCapping`. So once the
switch is done, the filter sets `loadLevel = -1` to give control back to adaptive switching. In
1.0.1 this fixed a bug where raising the limit had no effect until the page was refreshed, because
the player stayed locked on the lower level.

### A picked quality wins

A quality picked with the quality button is sent as `lock`, and Auto Choose's limit as `cap`. The
lock wins, and ignores the minimum and maximum. Since 1.1.0 it is saved per site in
`storage.local`, so later videos and reloads start with it. It is not synced, because the right
pick depends on the screen, and screens differ between devices.

### The quality button

The button is a custom `<actual-units-quality>` element with a closed shadow root and `all: initial`,
so the page's CSS doesn't reach it. It stops click, pointer and key events from reaching the page,
so clicking the menu doesn't also pause the video or trigger the site's keyboard shortcuts.

## Crunchyroll: limiting the manifest

### The player frame

Crunchyroll's watch page only holds a frame (`static.crunchyroll.com/vilos-v2/web/vilos/player.html`);
the video and its player are inside it. The DASH filter and the content script run in that frame,
and the watch page gets no content script, so the frame's status is the one the popup sees.

### Limiting the manifest instead of the player

The player plays a DASH manifest. Removing the `Representation`s above the limit from the manifest
works whatever player library reads it, the same way the HLS filter works for players it can't
catch. The manifest is changed as text (`src/shared/dash.ts`), so it runs in unit tests without a
DOM. The player's own code couldn't be checked, so the extension doesn't reach into it.

### Reloading for a new pick

The player doesn't fetch the manifest again once an episode is loaded, so a new limit can only
apply to the next manifest. A pick from the quality button is saved, and the tab is reloaded so the
pick applies at once. Changes from Auto Choose or the settings don't reload: they apply from the
next episode, so the video is never interrupted without the user asking.

## Browsers

### One manifest, Firefox derived from it

`src/manifest.json` is the Chromium manifest. `manifestFor()` in `scripts/targets.ts` makes the
Firefox one from it:

- Firefox MV3 has no background service worker, so the same module runs as an event page.
- Firefox supports `options_ui`, not `options_page`.
- A fixed gecko ID, `actual-units@ibo-umbrel`. It must never change after the first upload to
  addons.mozilla.org, or AMO treats it as a different add-on.
- `data_collection_permissions: { required: ["none"] }`, which AMO requires for new add-ons.

### Firefox 140 as the minimum

140 is the first Firefox ESR with `data_collection_permissions`.

### The `browser` / `chrome` shim

`src/shared/browser-api.ts` uses Firefox's promise-based `browser` namespace when it exists and
`chrome` otherwise. It reads both off `globalThis`, so modules that import it still load under Node
in the unit tests, where neither exists.

## Settings

- **`storage.sync`**, so settings are the same on all the user's devices.
- **Cached and followed through `storage.onChanged`** instead of read on every pass (since 0.3.0).
- **Normalized on every read and write**, so bad or old values never reach the rest of the code.
- **Old names carry over.** The *Enabled* switch became *Auto Choose* in 1.0.1, and a stored `enabled`
  value is still read. (The code comment says "before 0.6.0", which was probably the planned version
  number before the release became 1.0.1. That last part is an assumption.)
- **Debug logging off by default**, so the console stays quiet (since 0.3.0).

## Build and tooling

### No runtime dependencies, few dev dependencies

The only dev dependencies are TypeScript, esbuild and the Chrome and Node type packages. Scripts
that could have pulled in a library do the work themselves:

- `scripts/package.ts` writes the zip files with `node:zlib`, with a fixed timestamp so the zips are
  reproducible.
- `scripts/icons.ts` draws the icons from signed distance functions and writes the PNGs by hand.
- `scripts/store-assets.ts` renders the store images with an installed Chrome or Edge in headless
  mode.

### TypeScript everywhere, run directly by Node

Since 0.4.0 the build scripts are TypeScript too, run directly by Node and type checked with the
rest of the project. `package.json` asks for Node 22.18 or newer. That this is because of Node
running `.ts` files without a flag is an assumption, the project doesn't say.

### Strict TypeScript

`tsconfig.json` turns on `strict`, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.

### `package.json` holds the version

`src/manifest.json` has `"version": "0.0.0"`. The real version is filled in from `package.json` at
build time, so there is one place to change it.

## Design

### Windows 11 (Fluent) look

In 1.0.1 the popup, settings page and Patreon quality button were redesigned in the Windows 11
style. The design tokens in `src/styles/tokens.css` are modelled on the Windows 11 theme resources and
shared by all three: bundled into `ui.css` for the pages, and inlined as text into the quality menu's
shadow root. The look follows the system's light or dark theme, and supports high contrast and
reduced motion.

Why Windows 11 in particular isn't written down anywhere in the project.

## See also

- [Architecture](Architecture)
- [Contributing](Contributing)
