The repository has the assets and texts for the Chrome Web Store, Microsoft Edge Add-ons and
addons.mozilla.org listings. This page collects what goes into them.

## Where things are

| What | Where in the repository |
| --- | --- |
| Logo, promo tiles, title, summary, description | [`docs/publication/`](https://github.com/IBO-Umbrel/actual_units/tree/main/docs/publication) |
| Image sources | `docs/publication/source/` |
| Notes and test steps for store reviewers | [`docs/store-review-notes.md`](https://github.com/IBO-Umbrel/actual_units/blob/main/docs/store-review-notes.md) |
| Chrome Web Store privacy answers | This page, below |

## Store images

| File | Size | Use |
| --- | --- | --- |
| `logo-300x300.png` | 300 × 300, transparent | Store logo (Edge Add-ons) |
| `promo-small-440x280.png` | 440 × 280 | Small promotional tile |
| `promo-large-1400x560.png` | 1400 × 560 | Large promotional tile (marquee) |

The 128 × 128 store icon is the extension icon itself, `src/icons/icon128x128.png`.

The images are rendered from `docs/publication/source/`. The logo is the same mark as
`scripts/icons.ts`, and the tiles use the extension's design tokens and the Fluent popup and quality
menu. After editing a source file, run:

```sh
pnpm store-assets   # needs Chrome or Edge installed; set BROWSER_PATH to choose one
```

## Title and texts

The title is **Actual Units - True-to-Screen Video Quality**, the same as the name in
`src/manifest.json`. The summary and the full description are in `docs/publication/README.md`.

## Chrome Web Store privacy answers

Texts for the *Privacy practices* tab of the developer dashboard.

**Single purpose**

Actual Units automatically sets online video to the highest quality your screen can actually
display. It reads your screen resolution and pixel density, compares them with the quality levels
the video offers, and picks the best match. That way you don't waste bandwidth on resolutions your
display can't show, and you don't get stuck on low quality either. On YouTube it applies the
quality automatically. On Patreon it limits the video stream to the renditions the screen can show.
On other sites it only shows the recommended quality in the popup.

**Storage justification**

The `storage` permission (chrome.storage.sync) saves the user's settings: whether Auto Choose is
on, whether it's on for YouTube, for Patreon and for other sites, the minimum and maximum quality,
and debug logging. Syncing keeps these settings the same on all of the user's devices. Nothing else
is stored. No browsing history, video data or personal information is saved.

**Host permission justification**

The content script runs on all sites because videos can be embedded on any page. On each page it
finds the main `<video>` element and recalculates the right quality when the video loads, the
window is resized, fullscreen is toggled or the window moves to another display. On YouTube it
injects a small script that ships with the extension (`inpage/youtube-bridge.js`) to read the
available quality levels and set the chosen one through the player's own API. On patreon.com a
script that also ships with the extension (`inpage/hls-filter.js`) runs in the page and removes
video renditions the screen can't show from the video's HLS playlist before the player reads it;
it handles the playlist locally and does not send it anywhere. In Crunchyroll's player frame
another bundled script (`inpage/dash-filter.js`) does the same for the video's DASH manifest. On
other sites the extension only
reads the video's dimensions to show a recommendation in the popup. The extension doesn't read,
collect or send page content. It makes no network requests of its own and sends nothing to any
server.

**Remote code**

No, I am not using remote code. All JavaScript is bundled in the package, including the YouTube
bridge, which is loaded from the extension's own files through `web_accessible_resources`, and the
Patreon HLS filter, which is a content script from the package. The code has no `eval`, no
`new Function`, no remote `<script>` tags and makes no network requests of its own: the page's
`fetch` and `XMLHttpRequest` are wrapped only to edit the video playlist the page itself requests.

## Keeping the answers true

If a change adds a permission, a network request or new stored data, update these answers and
[Privacy and permissions](Privacy-and-Permissions) in the same change.

## See also

- [Releasing](Releasing)
- [Privacy and permissions](Privacy-and-Permissions)
