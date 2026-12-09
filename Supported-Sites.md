| Site | What it does |
| --- | --- |
| **YouTube** | Sets the player's quality and keeps it there. Watch pages and embedded videos. |
| **Patreon** | Limits the stream to what your screen can show and adds a quality button. |
| **Crunchyroll** | On the way. |
| **Other sites** | Detects the video and shows the sensible target in the popup. |

## YouTube

On YouTube watch pages (`youtube.com/watch`) the extension sets the player's quality to the best your
screen can show, and keeps it there when you move to the next video.

It also works on YouTube videos embedded in other sites, such as Patreon posts or blogs. Those
players run in `youtube.com/embed/` or `youtube-nocookie.com/embed/` frames, and the extension runs
inside the frame itself, so it works the same whatever page holds it. The popup shows these as
*Embedded YouTube*.

Other YouTube pages (the home page, channel pages and so on) are left alone.

When Auto Choose is turned off, the extension hands quality back to the player's own *Auto*.

The switch for this is *Control YouTube quality* in [Settings](Settings). It covers both watch pages
and embeds.

## Patreon

Patreon's player has no quality API, so the extension can't simply set a quality. Instead it limits
the HLS stream the player uses, so the player can't pick a quality above the limit. It also adds a
[quality button](Using-Actual-Units#the-patreon-quality-button) to the video.

- Changing the limit (or pressing *Apply now*) takes effect on the video that is already playing,
  both up and down.
- The limit is a ceiling. Patreon's player still switches quality on its own based on your
  connection, so it can pick a lower quality than the limit.
- A quality picked with the quality button wins over the limit.

How this works is explained on [Design decisions](Design-Decisions#patreon-limiting-the-stream).

The switch for this is *Control Patreon quality* in [Settings](Settings).

## Other sites

On any other site the extension finds the page's main video, reads its size and shows the sensible
target in the popup. Generic HTML5 players have no standard quality API, so nothing is forced.

The switch for this is *Detect videos on other sites* in [Settings](Settings).

## Crunchyroll

Crunchyroll support is planned. It isn't in the extension yet.

## See also

- [How quality is chosen](How-Quality-Is-Chosen)
- [Using Actual Units](Using-Actual-Units)
