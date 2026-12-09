Actual Units is a Manifest V3 extension written in TypeScript and bundled with esbuild. It has no
runtime dependencies. This page shows the parts and how they talk to each other. The reasons
behind the choices are on [Design decisions](Design-Decisions).

## The parts

| Part | Source | Runs in | Job |
| --- | --- | --- | --- |
| Background | `src/background/` | Service worker (Chromium), event page (Firefox) | Opens the support page on first install. |
| Content script | `src/content/` | Isolated world of every page and frame it matches | Finds the player, decides the quality, answers the popup. |
| YouTube bridge | `src/inpage/youtube-bridge.ts` | YouTube's page context | Calls the YouTube player's quality API. |
| HLS filter | `src/inpage/hls-filter.ts`, `hls-instances.ts` | Patreon's page context, at `document_start` | Limits the HLS stream and reports the qualities it offers. |
| Popup | `src/popup/` | Toolbar popup | Auto Choose switch, tab status, *Apply now*. |
| Settings page | `src/options/` | Extension page | All settings. |
| Shared code | `src/shared/` | Bundled into each part | Quality steps and decision, HLS helpers, settings, message names. |
| Styles | `src/styles/tokens.css`, `src/ui.css` | Popup, settings page, quality menu | Windows 11 (Fluent) design tokens and components. |

```
src/
  background/   service worker (install handler)
  content/      content script: pass scheduling and popup messaging (index.ts), quality menu
    players/    one module per player type (youtube, embedded, patreon, html) behind PlayerFeature
  inpage/       page-context scripts: YouTube player bridge, Patreon HLS playlist filter
  popup/        toolbar popup
  options/      settings page
  shared/       tiers & quality selection, HLS playlist helpers, settings, message constants
  styles/       design tokens (Windows 11 / Fluent), shared by ui.css and the quality menu
  ui.css        popup and settings page components
  manifest.json Chromium manifest; version is filled in from package.json at build time
```

## Where each script runs

From `src/manifest.json`:

| Pages | Scripts | When |
| --- | --- | --- |
| All sites, except Patreon and YouTube embed pages | `content.js` | `document_idle` |
| `*.patreon.com` | `inpage/hls-filter.js` in the page's `MAIN` world | `document_start` |
| `*.patreon.com` | `content.js` | `document_start` |
| `youtube.com/embed/*`, `youtube-nocookie.com/embed/*` (all frames) | `content.js` | `document_idle` |

`inpage/youtube-bridge.js` is not a content script. It is listed under `web_accessible_resources`
for YouTube hosts and the content script adds it to the page as a `<script>` tag when needed.

## The quality pass

Everything in the content script happens in a **quality pass** (`src/content/index.ts`):

1. Go through the player features in order: Patreon, YouTube, embedded YouTube, other HTML5.
2. Skip a feature whose `matches()` is false for this frame.
3. If its site switch is on, run its `apply()` and use the returned status.
4. If its switch is off, call its `release()` to hand quality back. If the feature `ownsPage`, stop
   there. Otherwise try the next feature.

Passes are scheduled with a 200 ms debounce and never run two at once. A request that comes in while
a pass is running starts one more pass after it.

Passes are triggered by YouTube navigation events, `resize`, `popstate`, `fullscreenchange`, the
tab becoming visible, a video's `loadedmetadata` or `playing`, device pixel ratio changes, setting
changes and *Apply now*. After start-up and YouTube navigation, extra passes run at 400 ms, 1.2 s
and 3 s.

## Player features

Each player type implements `PlayerFeature` (`src/content/players/types.ts`):

```ts
interface PlayerFeature {
  readonly mode: PlayerMode;
  matches(): boolean;
  enabled(settings: ExtensionSettings): boolean;
  readonly ownsPage: boolean;
  apply(context: PassContext): PageStatus | null | Promise<PageStatus | null>;
  release?(context: PassContext): void;
}
```

| Feature | File | Matches | Setting | Owns page |
| --- | --- | --- | --- | --- |
| Patreon | `patreon.ts` | Top frame on `patreon.com` | `patreonEnabled` | No |
| YouTube | `youtube.ts` | `youtube.com/watch` | `youtubeEnabled` | Yes |
| Embedded YouTube | `embedded.ts` | `/embed/` frames on YouTube hosts | `youtubeEnabled` | Yes |
| Other HTML5 | `html.ts` | Any page with a `<video>` | `universalEnabled` | No |

YouTube and embedded YouTube share one implementation, `createYoutubeFeature` in
`youtube-player.ts`. Adding a player type means writing one more feature and listing it in
`PLAYER_FEATURES` in `players/index.ts`.

## Messages

| From → to | Channel | Names |
| --- | --- | --- |
| Popup → content script | `tabs.sendMessage` | `SVRM_STATUS`, `SVRM_APPLY_NOW` |
| Content script → YouTube bridge | `window.postMessage` | source `svrm-content`, types `GET_STATE`, `APPLY_TIER`, `RESET_QUALITY` |
| YouTube bridge → content script | `window.postMessage` | source `svrm-bridge` |
| Content script → HLS filter | `window.postMessage` | source `svrm-hls-cap`, with `{ cap, lock, debug }` |
| HLS filter → content script | `window.postMessage` | source `svrm-hls-levels`, with `{ heights }` |

All names live in `src/shared/messages.ts`. Bridge requests have an id and a 1 second timeout. On a
timeout the bridge is added again and the request is retried once.

The content script answers the popup with a `PageStatus`: the player mode, how the quality was
chosen (`auto`, `manual` or `off`), the display tier, the applied tier and the source height.

## Settings

`src/shared/settings.ts` keeps one object under the `settings` key in `storage.sync`.
`normalizeSettings()` fills in defaults, drops invalid values, swaps min and max when they are in
the wrong order, and reads the old `enabled` key as `autoChoose`. The content script loads settings
once and then follows `storage.onChanged`.

## Quality decision

`src/shared/tiers.ts` has the quality steps, the YouTube label for each step, and `decideTier()`,
which runs the four steps from [How quality is chosen](How-Quality-Is-Chosen).
`src/shared/quality.ts` wraps it as `autoDecision()` and turns a choice into an HLS target with
`hlsTarget()`.

## Patreon in more detail

1. The HLS filter is in the page before Patreon's player loads.
2. It wraps `fetch` and `XMLHttpRequest`. When an HLS master playlist comes through, it reports the
   heights it offers to the content script.
3. It also catches every hls.js player the page creates (see
   [Design decisions](Design-Decisions#catching-hlsjs-players)).
4. The content script sends a target: `cap` from Auto Choose, or `lock` from the quality button.
5. For a caught hls.js player, the target is applied through its API (`autoLevelCapping`,
   `nextLevel`, `loadLevel`). For any other player, qualities above the limit are removed from the
   master playlist instead.

The quality button (`src/content/quality-menu.ts`) is a custom `<actual-units-quality>` element with
a closed shadow root, placed next to the video.

## Build output

`scripts/build.ts` writes one folder per browser:

```
dist/<browser>/
  manifest.json          from src/manifest.json, version from package.json
  background.js          ESM
  content.js             IIFE, design tokens inlined as text
  inpage/youtube-bridge.js
  inpage/hls-filter.js
  popup/index.html, popup/popup.js
  options/index.html, options/options.js
  ui.css
  icons/
```

The Firefox manifest is made from the Chromium one by `manifestFor()` in `scripts/targets.ts`.
