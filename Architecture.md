Actual Units is a Manifest V3 extension written in TypeScript and bundled with esbuild. It has no
runtime dependencies. This page shows the parts and how they talk to each other. The reasons
behind the choices are on [Design decisions](Design-Decisions).

## The parts

| Part | Source | Runs in | Job |
| --- | --- | --- | --- |
| Background | `src/background/` | Service worker (Chromium), event page (Firefox) | Opens the support page on first install, reloads a Crunchyroll tab when asked. |
| Content script | `src/content/` | Isolated world of every page and frame it matches | Finds the player, decides the quality, answers the popup. |
| YouTube bridge | `src/inpage/youtube-bridge.ts` | YouTube's page context | Calls the YouTube player's quality API. |
| HLS filter | `src/inpage/hls-filter.ts`, `hls-instances.ts` | Patreon's page context, at `document_start` | Limits the HLS stream and reports the qualities it offers. |
| DASH filter | `src/inpage/dash-filter.ts` | Crunchyroll's player frame, page context, at `document_start` | Limits the DASH manifest and reports the qualities it offers. |
| Popup | `src/popup/` | Toolbar popup | Auto Choose switch, tab status, *Apply now*. |
| Settings page | `src/options/` | Extension page | All settings. |
| Shared code | `src/shared/` | Bundled into each part | Quality steps and decision, HLS and DASH helpers, settings, saved quality picks, message names. |
| Styles | `src/styles/tokens.css`, `src/ui.css` | Popup, settings page, quality menu | Windows 11 (Fluent) design tokens and components. |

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
```

## Where each script runs

From `src/manifest.json`:

| Pages | Scripts | When |
| --- | --- | --- |
| All sites, except Patreon, `www.crunchyroll.com` and YouTube embed pages | `content.js` | `document_idle` |
| `*.patreon.com` | `inpage/hls-filter.js` in the page's `MAIN` world | `document_start` |
| `*.patreon.com` | `content.js` | `document_start` |
| `static.crunchyroll.com/vilos-v2/*` (all frames) | `inpage/dash-filter.js` in the page's `MAIN` world | `document_start` |
| `static.crunchyroll.com/vilos-v2/*` (all frames) | `content.js` | `document_start` |
| `youtube.com/embed/*`, `youtube-nocookie.com/embed/*` (all frames) | `content.js` | `document_idle` |

`inpage/youtube-bridge.js` is not a content script. It is listed under `web_accessible_resources`
for YouTube hosts and the content script adds it to the page as a `<script>` tag when needed.

The Crunchyroll watch page itself gets no content script: the video is in the player frame, and a
top frame with no player would answer the popup first and hide the frame's status.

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
| Crunchyroll | `crunchyroll.ts` | The `static.crunchyroll.com/vilos-v2/` player frame | `crunchyrollEnabled` | No |
| YouTube | `youtube.ts` | `youtube.com/watch` | `youtubeEnabled` | Yes |
| Embedded YouTube | `embedded.ts` | `/embed/` frames on YouTube hosts | `youtubeEnabled` | Yes |
| Other HTML5 | `html.ts` | Any page with a `<video>` | `universalEnabled` | No |

YouTube and embedded YouTube share one implementation, `createYoutubeFeature` in
`youtube-player.ts`. Patreon and Crunchyroll share `createStreamFeature` in `stream-player.ts`,
which draws the quality button and sends the stream target; `stream-client.ts` holds the page
checks and the `window.postMessage` calls. Adding a player type means writing one more feature and listing it in
`PLAYER_FEATURES` in `players/index.ts`.

## Messages

| From → to | Channel | Names |
| --- | --- | --- |
| Popup → content script | `tabs.sendMessage` | `SVRM_STATUS`, `SVRM_APPLY_NOW` |
| Content script → background | `runtime.sendMessage` | `SVRM_RELOAD_TAB` (Crunchyroll pick made mid-episode) |
| Content script → YouTube bridge | `window.postMessage` | source `svrm-content`, types `GET_STATE`, `APPLY_TIER`, `RESET_QUALITY` |
| YouTube bridge → content script | `window.postMessage` | source `svrm-bridge` |
| Content script → HLS or DASH filter | `window.postMessage` | source `svrm-hls-cap` (`STREAM_TARGET_SOURCE`), with `{ cap, lock, debug }` |
| HLS or DASH filter → content script | `window.postMessage` | source `svrm-hls-levels` (`STREAM_LEVELS_SOURCE`), with `{ heights }` |

All names live in `src/shared/messages.ts`. Bridge requests have an id and a 1 second timeout. On a
timeout the bridge is added again and the request is retried once.

The content script answers the popup with a `PageStatus`: the player mode, how the quality was
chosen (`auto`, `manual` or `off`), the display tier, the applied tier and the source height.

## Settings

`src/shared/settings.ts` keeps one object under the `settings` key in `storage.sync`.
`normalizeSettings()` fills in defaults, drops invalid values, swaps min and max when they are in
the wrong order, and reads the old `enabled` key as `autoChoose`. The content script loads settings
once and then follows `storage.onChanged`.

The quality picked with the quality button is not a setting. `src/shared/quality-choices.ts` keeps
it per site (`patreon`, `crunchyroll`) under the `qualityChoices` key in `storage.local`, so it stays
in this browser.

## Quality decision

`src/shared/tiers.ts` has the quality steps, the YouTube label for each step, and `decideTier()`,
which runs the four steps from [How quality is chosen](How-Quality-Is-Chosen).
`src/shared/quality.ts` wraps it as `autoDecision()` and turns a choice into a stream target with
`streamTarget()`.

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

Both filters wrap `fetch` and `XMLHttpRequest` through `src/inpage/response-rewriter.ts`.

## Crunchyroll in more detail

1. The DASH filter is in the player frame before the player loads.
2. When a DASH manifest (`.mpd` or `application/dash+xml`) comes through, it reports the video
   heights and removes the video `Representation`s the target rules out (`src/shared/dash.ts`). A
   video `AdaptationSet` left empty is removed whole; at least one height always stays.
3. The content script sends a target, as on Patreon. It applies to the next manifest the player
   loads.
4. A pick made with the quality button while an episode plays is saved first, then the content
   script asks the background to reload the tab, so the episode loads a manifest with the pick.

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
  inpage/dash-filter.js
  popup/index.html, popup/popup.js
  options/index.html, options/options.js
  ui.css
  icons/
```

The Firefox manifest is made from the Chromium one by `manifestFor()` in `scripts/targets.ts`.
