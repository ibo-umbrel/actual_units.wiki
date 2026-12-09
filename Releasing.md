Releases are built and published by the *Release* GitHub Actions workflow when a version tag is
pushed.

## Steps

1. Bump `version` in `package.json` and add a `CHANGELOG.md` entry for it.
2. Commit, then tag and push:

   ```sh
   git tag v0.5.0 && git push --follow-tags
   ```

3. The *Release* workflow builds, tests and publishes a GitHub release with the Chrome and Firefox
   zips attached, then uploads the Chrome zip to Microsoft Edge Add-ons and submits it for
   certification (skipped when the Edge secrets are not set).
4. Upload `release/actual-units-vX.Y.Z-firefox.zip` to addons.mozilla.org. Keep the add-on ID in
   `scripts/targets.ts` unchanged, or AMO treats it as a different add-on.

The Chrome Web Store upload isn't automated. The project has no script or workflow step for it.

## What the workflow does

The workflow (`.github/workflows/release.yml`) runs on tags matching `v*.*.*`:

1. Installs with `pnpm install --frozen-lockfile` on Node 24.
2. Checks that the tag matches the version in `package.json`. `v1.0.1` must go with
   `"version": "1.0.1"`, otherwise the release fails.
3. Runs `pnpm typecheck`, `pnpm test` and `pnpm package`.
4. Takes the version's section out of `CHANGELOG.md` as the release notes. If there is none, the
   notes are just `Release vX.Y.Z`.
5. Creates the GitHub release *Actual Units vX.Y.Z* with `release/*.zip` attached.
6. If all three Edge secrets are set, runs `scripts/publish-edge.ts` with the same notes. If not, it
   leaves a notice that the release wasn't published to Edge.

## Package files

`pnpm package` builds both browsers and writes:

```
release/actual-units-vX.Y.Z-chrome.zip
release/actual-units-vX.Y.Z-firefox.zip
```

The zips have a fixed timestamp, so the same build gives the same zip.

## Microsoft Edge Add-ons setup (once)

The API can only update an existing listing, so the first version has to be published by hand in
Partner Center.

1. In Partner Center open Microsoft Edge → **Publish API**, turn on the new experience if asked,
   and select **Create API credentials**. Copy the **Client ID** and the **API key** (it has an
   expiry date: create a new one and update the secret before it runs out).
2. Copy the extension's **Product ID** from Microsoft Edge → Overview → the extension → Extension
   identity.
3. In the GitHub repository, add them under Settings → Secrets and variables → Actions as
   `EDGE_CLIENT_ID`, `EDGE_API_KEY` and `EDGE_PRODUCT_ID`.

The certification notes sent to Microsoft are the release's `CHANGELOG.md` section, cut to 2,000
characters.

## Publishing to Edge by hand

You can also run the upload yourself:

```sh
pnpm package
EDGE_CLIENT_ID=… EDGE_API_KEY=… EDGE_PRODUCT_ID=… pnpm publish:edge
```

`scripts/publish-edge.ts` takes two optional flags:

| Flag | Default |
| --- | --- |
| `--zip <path>` | `release/actual-units-v<version>-chrome.zip` |
| `--notes-file <path>` | none, the notes are then `Release v<version>` |

It uploads the zip, waits for the upload to finish, then submits it and waits for that too. Each step
gives up after 10 minutes.

## addons.mozilla.org

The Firefox zip is uploaded by hand. The add-on ID is `actual-units@ibo-umbrel`, set as `GECKO_ID`
in `scripts/targets.ts`. Never change it after the first AMO upload.

## See also

- [Store listings](Store-Listings)
- [Contributing](Contributing#changelog)
