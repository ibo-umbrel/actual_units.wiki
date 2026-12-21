No account, no tracking, no data collection. Your settings are stored by your browser and nothing
is sent anywhere.

## What is stored

Only your [settings](Settings): whether Auto Choose is on, whether it's on for YouTube, for Patreon
and for other sites, the minimum and maximum quality, and debug logging. They are saved with
`storage.sync`, so they stay the same on all your devices.

The quality you pick with the quality button on Patreon or Crunchyroll is saved with
`storage.local`, one per site. It stays in this browser and isn't synced.

No browsing history, video data or personal information is saved.

## Permissions

| Permission | Why |
| --- | --- |
| `storage` | Saves your settings and the quality you pick with the quality button. |
| Access to all sites | Videos can be embedded on any page, so the content script runs on all sites to find them. |

The extension has no other permissions. The `tabs` permission was removed in 0.3.0 because it
wasn't used.

## What runs on a page

- **Every site:** the content script finds the main `<video>` element and works out the right
  quality when the video loads, the window is resized, fullscreen is toggled or the window moves to
  another display.
- **YouTube:** the extension adds a small script that ships with it (`inpage/youtube-bridge.js`) to
  read the qualities the player offers and set the chosen one through the player's own API.
- **Patreon:** a script that also ships with the extension (`inpage/hls-filter.js`) runs in the page
  and removes qualities your screen can't show from the video's HLS playlist before the player
  reads it. It handles the playlist locally and doesn't send it anywhere.
- **Crunchyroll:** a script that ships with the extension (`inpage/dash-filter.js`) runs in the
  player's frame and removes qualities your screen can't show from the video's DASH manifest before
  the player reads it. It handles the manifest locally and doesn't send it anywhere.
- **Other sites:** the extension only reads the video's size to show a recommendation in the popup.

The extension doesn't read, collect or send page content. It makes no network requests of its own.

## No remote code

All JavaScript is bundled in the extension package. The code has no `eval`, no `new Function` and
no remote `<script>` tags. On Patreon the page's `fetch` and `XMLHttpRequest` are wrapped, but only
to edit the video playlist the page itself requests.

The only page the extension opens on its own is the support page, once, when it is first installed.

## See also

- [Store listings](Store-Listings) for the exact answers given to the Chrome Web Store
- [Architecture](Architecture)
