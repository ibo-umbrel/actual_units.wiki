Each release on the [Releases](https://github.com/IBO-Umbrel/actual_units/releases) page has one
zip per browser:

- `actual-units-vX.Y.Z-chrome.zip` for Chrome, Edge and other Chromium browsers
- `actual-units-vX.Y.Z-firefox.zip` for Firefox 140 and newer

When the extension is installed for the first time, it opens the support page in a new tab. That
happens once, on install only.

## Chrome, Edge and other Chromium browsers

1. Download `actual-units-vX.Y.Z-chrome.zip` and unzip it.
2. Open `chrome://extensions` (in Edge, `edge://extensions`).
3. Turn on *Developer mode*.
4. Click *Load unpacked* and pick the unzipped folder.

## Firefox (140+)

1. Download `actual-units-vX.Y.Z-firefox.zip`.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click *Load Temporary Add-on…* and pick the zip (or the `manifest.json` inside it).

Temporary add-ons are removed when Firefox restarts. A permanent install needs the signed build
from addons.mozilla.org.

If videos aren't detected, open `about:addons`, select Actual Units and allow it access to all sites
under *Permissions*.

## From source

You need Node.js 22.18 or newer and pnpm.

```sh
pnpm install
pnpm build
```

This writes `dist/chrome/` and `dist/firefox/`. Load `dist/chrome/` with *Load unpacked* as above,
or pick `dist/firefox/manifest.json` with *Load Temporary Add-on…* in Firefox.

More on the build is on the [Development](Development) page.

## After updating

If the extension is reloaded or updated while a tab is open, refresh that tab once. The old content
script in the tab stops working until then.

## Next

- [Using Actual Units](Using-Actual-Units)
- [Settings](Settings)
