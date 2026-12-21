## The popup says "This page can't be controlled (try reloading it)"

The popup couldn't reach the extension on this tab. Usually one of these:

- The page is a browser page, such as `chrome://extensions` or the store. Extensions can't run there.
- The tab was open before the extension was installed, reloaded or updated. Refresh the tab once.

## The popup says "No video player detected on this tab"

- The page has no `<video>` element yet. Start the video and press *Apply now*.
- On YouTube, only watch pages and embedded players are handled. The home page and channel pages
  aren't.
- *Detect videos on other sites* is off in [Settings](Settings), and the site isn't YouTube or Patreon.

## The quality didn't change on YouTube

- Check that *Auto Choose* and *Control YouTube quality* are on.
- Press *Apply now* in the popup. YouTube's player can take a moment to get ready after you open a
  video.
- The video may not offer a higher quality. The extension never goes above what the video has.
- Your maximum may be lower than your screen. See [Settings](Settings).
- If the extension was just updated, refresh the tab.

## The quality is lower than I expected

- The default maximum is 2160p. On an 8K screen, raise it to 4320p.
- The extension goes by the screen size and scaling the browser reports, rounded down to the
  nearest quality step. A 1200-line screen gets 1080p. See
  [How quality is chosen](How-Quality-Is-Chosen).
- On portrait screens the width is the limit, because videos are 16:9.
- On Crunchyroll a new limit applies from the next episode, or after a reload.
- On Patreon and Crunchyroll the limit is a ceiling. The player still switches down on its own when your
  connection is slow.

## The quality button doesn't show up

- Move the pointer over the video. The button hides itself after about 2.5 seconds without
  movement.
- The button appears only once the video's qualities are known. Start the video first.
- *Control Patreon quality* or *Control Crunchyroll quality* must be on in [Settings](Settings).

## A quality I picked keeps coming back

That's on purpose since 1.1.0. A quality picked with the quality button is remembered for that site
in this browser, until you pick *Auto Choose* again. On Crunchyroll, picking a quality while an
episode plays reloads the page to apply it.

## Videos on other sites don't change quality

Generic HTML5 players have no standard quality API, so the extension can only show the sensible
target in the popup. It can't set the quality there.

## Firefox: videos aren't detected

Open `about:addons`, select Actual Units, and allow access to all sites under *Permissions*.

## Firefox: the extension is gone after a restart

Add-ons loaded with *Load Temporary Add-on…* are removed when Firefox restarts. A permanent install
needs the signed build from addons.mozilla.org. See [Installation](Installation).

## Seeing what the extension does

Turn on *Debug logging (console)* in [Settings](Settings), open the developer tools on the page with
the video and look for messages starting with `[svrm]`.

On Patreon, `[svrm] hls master playlist` with `changed: true` means the playlist was limited.
