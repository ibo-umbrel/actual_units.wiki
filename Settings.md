Open the settings page from the popup (*Settings*), or from the browser's extension page.

Changes are saved as soon as you make them, and the page shows *Saved.* Open tabs pick up the new
settings right away, you don't need to reload them.

## All settings

| Group | Setting | Default | What it does |
| --- | --- | --- | --- |
| General | **Auto Choose** | On | Picks the best quality for your screen automatically. Off leaves quality to the player. Same switch as in the popup. |
| Sites | **Control YouTube quality** | On | Sets quality on YouTube watch pages and embedded YouTube videos. |
| Sites | **Control Patreon quality** | On | Limits Patreon streams and shows the quality button on Patreon videos. |
| Sites | **Control Crunchyroll quality** | On | Limits Crunchyroll streams and shows the quality button on Crunchyroll videos. |
| Sites | **Detect videos on other sites** | On | Finds videos on other sites and shows the sensible target in the popup. |
| Resolution limits | **Minimum resolution** | 240p | Auto Choose never goes below this. |
| Resolution limits | **Maximum resolution** | 2160p (4K) | Auto Choose never goes above this. |
| Advanced | **Debug logging (console)** | Off | Writes what the extension does to the page's console. |

The resolution lists go from 144p to 4320p (8K).

## Auto Choose versus the site switches

These do different things:

- **Auto Choose** off: the extension stops picking quality, but keeps running. The popup still shows
  the status, and the quality button on Patreon and Crunchyroll still works.
- A **site switch** off: the extension leaves that site alone. On Patreon the stream is no longer
  limited and the quality button goes away. On YouTube the extension hands quality back to the
  player.

When *Control YouTube quality* is off, the extension does nothing on YouTube watch pages and
embeds at all. It doesn't fall back to "other sites" mode there.

## Minimum and maximum

If you set the minimum higher than the maximum, the two are swapped when saved, so the minimum is
always the lower one.

The limits only apply to Auto Choose. A quality you pick with the quality button ignores
them.

## Debug logging

With debug logging on, the extension writes messages starting with `[svrm]` to the console of the
page (open the browser's developer tools on the page with the video). Warnings are always written,
even with debug logging off.

On Patreon you can see, for example, `[svrm] hls master playlist` with `changed: true` when the
stream's playlist was limited.

## Sync

Settings are saved with your browser's sync storage, so they are the same on every device where
you're signed in to the browser with sync on. The quality you pick with the quality button on Patreon
or Crunchyroll is not a setting: it is remembered in this browser only and is never synced.

## Settings from older versions

Versions before 1.0.1 had an *Enabled* switch instead of *Auto Choose*. If you turned that off, it
carries over as Auto Choose off.

## See also

- [How quality is chosen](How-Quality-Is-Chosen)
- [Privacy and permissions](Privacy-and-Permissions)
