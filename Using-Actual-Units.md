Once installed, Actual Units works on its own. Open a video and it picks the quality. You only need
the controls below when you want to check what it did or change it.

## The popup

Click the Actual Units icon in the toolbar to open the popup.

| Control | What it does |
| --- | --- |
| **Auto Choose** | Turns automatic quality on or off. The line under it tells you what happened on the current tab. |
| **Apply now** | Re-checks the current tab right away and updates the status line. |
| **Settings** | Opens the [settings page](Settings). |
| **Support me** | Opens the support page. |

### What the status line means

| Status | Meaning |
| --- | --- |
| `YouTube: set to 1440p (your screen fits up to 1440p).` | The player was set to that quality. |
| `Embedded YouTube: …` | Same, for a YouTube video embedded in another site. |
| `Patreon: streams capped at 1080p (…).` | The Patreon stream can't go above that quality. |
| `Patreon: set to 720p in the player's quality menu (…).` | You picked a quality with the quality button. |
| `… Auto Choose is off, so the player picks the quality …` | Auto Choose is off and the player is in charge. |
| `Video detected (1080p source). Sensible target: 1440p — this site has no quality API to control.` | A video on another site. The extension can only tell you the target. |
| `No video player detected on this tab.` | No video was found. |
| `This page can't be controlled (try reloading it).` | The extension can't run on this page, or the page was open before the extension was loaded. See [Troubleshooting](Troubleshooting). |

## Auto Choose

Auto Choose is on by default. It picks the quality as described in
[How quality is chosen](How-Quality-Is-Chosen).

Turning it off only stops automatic quality selection:

- YouTube players get their own *Auto* back.
- Patreon and Crunchyroll streams are no longer limited.
- The quality button on Patreon and Crunchyroll, the popup status and the other features keep working.

You can turn it on or off from the popup or the settings page. Both change the same setting.

## When it re-checks

The extension re-checks the quality when:

- you navigate to another video
- the window is resized or goes fullscreen
- the window moves to another monitor (or the pixel density changes)
- a new video loads or starts playing
- the tab becomes visible again
- you change a setting or press *Apply now*

It only touches the player when the quality actually needs to change.

## The quality button

Patreon's and Crunchyroll's players have no quality menu the extension can use, so it adds one.
Move the pointer over a Patreon or Crunchyroll video and a button shows up in the top right corner of the video. It shows the current choice, for
example `Auto Choose · 1080p`, where the second part is the quality that is playing.

Click it to open the list:

- **Auto Choose** (or **Auto** when Auto Choose is off) lets the extension or the player decide.
- Every quality the video offers, highest first.

A quality you pick here:

- applies to the playing video at once (on Crunchyroll the page reloads to apply it)
- wins over Auto Choose and the minimum and maximum limits
- is remembered for that site, so later videos and reloads start with it, until you pick
  *Auto Choose* again
- is kept for each site on its own (Patreon and Crunchyroll can have different picks)
- is saved in this browser only and is not synced

The button hides itself about 2.5 seconds after the pointer stops moving, unless the list is open or
the button has keyboard focus. It also works with the keyboard: arrow keys move through the list and
Escape closes it.

The button only appears once the extension knows which qualities the video offers. If you turn off
*Control Patreon quality* or *Control Crunchyroll quality* in Settings, the button goes away on that
site.

## See also

- [Supported sites](Supported-Sites)
- [Settings](Settings)
- [Troubleshooting](Troubleshooting)
