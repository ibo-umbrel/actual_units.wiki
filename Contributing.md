The repository has no `CONTRIBUTING` file. The rules on this page are the ones visible in the code,
the configuration and the history.

## License

The project is licensed under [GPL-3.0](https://github.com/IBO-Umbrel/actual_units/blob/main/LICENSE)
from 1.0.1 on. Versions up to and including 0.5.0 were released under MIT.

## Workflow

1. Work on a branch and open a pull request against `main`.
2. Run `pnpm check` before pushing. It runs the type check, the tests and a production build.
3. CI runs on every push to `main` and on every pull request. It installs with
   `pnpm install --frozen-lockfile`, runs `pnpm check`, packages both browsers and uploads the zips
   as a build artifact named `actual-units-build`.
4. Add your change to the `[Unreleased]` section of `CHANGELOG.md`.

The branch and pull request flow is an assumption based on CI running on pull requests. The history
itself is mostly direct commits to `main`.

## Changelog

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/):

- New changes go under `## [Unreleased]`.
- Use the sections `Added`, `Changed` and `Fixed`.
- Write what changed for the user first, then the technical detail if it helps.
- Name files and settings in backticks, and UI labels in italics, like *Apply now*.

The release workflow uses the version's section as the GitHub release notes and as the Edge
certification notes, so write it for people outside the project too.

## Versions

Versions follow [SemVer](https://semver.org/). The version lives only in `package.json`. Don't
change `"version"` in `src/manifest.json`, it stays `0.0.0` and is filled in at build time.

## Commit messages

There is no strict format. Release commits use:

```
Release v0.5.0: Patreon quality control, YouTube embeds, new description
```

Other commits are a short plain description of the change.

## Code style

There is no formatter or linter config in the repository. The existing code uses:

- TypeScript with ES modules (`"type": "module"`).
- 2-space indent, double quotes, semicolons and trailing commas in multi-line lists.
- Opening braces on the same line.
- Most lines stay under about 120 characters.
- `.ts` extensions in imports, like `import { ext } from "../shared/browser-api.ts"`.
- `import type` for type-only imports (`verbatimModuleSyntax` is on).
- LF line endings, set by `.gitattributes`.

Follow the style of the file you're in.

### TypeScript

`tsconfig.json` is strict and the code must pass `pnpm typecheck`:

- `strict`
- `noUncheckedIndexedAccess`, so indexed reads may be `undefined`
- `exactOptionalPropertyTypes`

Avoid `any`. Narrow `unknown` input, like messages from the page, before using it.

### Naming

- Files: kebab-case, like `quality-menu.ts`, `youtube-url.ts`.
- Functions and variables: camelCase, with names that say what they do (`usefulDisplayHeight`,
  `pickAvailableTier`).
- Constants: UPPER_SNAKE_CASE, like `QUALITY_TIERS`, `HIDE_DELAY_MS`. Put the unit in the name
  (`_MS`, `_PX`).
- Types and interfaces: PascalCase, like `PlayerFeature`, `PageStatus`.
- Message names and the console prefix use `svrm` / `SVRM`. Keep using it so they stay
  consistent. (It probably comes from the old name, *Smart Video Resolution*. That is an assumption.)

### Comments

- A short `/** … */` comment on exported functions, types and fields, saying what it is or does.
- Inline comments only where the reason isn't obvious, for example a browser or player quirk.
- Each script in `scripts/` starts with a comment saying what it does and how to run it.

### Where code goes

- Logic that doesn't need the DOM or the browser goes in `src/shared/`, so it can be unit tested.
- A new site or player type is a new `PlayerFeature` in `src/content/players/`, listed in
  `PLAYER_FEATURES`. See [Architecture](Architecture#player-features).
- Message names and payload types go in `src/shared/messages.ts`.
- Colors, spacing and type go in `src/styles/tokens.css`, not in the component CSS.

### Dependencies

The extension has no runtime dependencies, and the dev dependencies are only TypeScript, esbuild and
type packages. Scripts write zips, PNGs and store images without extra libraries. Keep it that way
unless there is a real reason.

## Tests

- Add or update tests in `tests/` for changes to shared logic.
- Tests use `node:test` and `node:assert/strict`. Test names are plain sentences, like
  `"source caps the result"`.

## Privacy

The extension makes no network requests of its own and stores nothing but settings. The store
privacy answers depend on that (see [Privacy and permissions](Privacy-and-Permissions) and
[Store listings](Store-Listings)). A change that adds a permission, a network request or new stored
data also needs those answers updated.

## Secrets

Never commit signing keys or packaged builds. `.gitignore` already excludes `*.pem`, `*.crx`, `*.zip`,
`release/` and `.env` files. Edge credentials go in GitHub Actions secrets, see [Releasing](Releasing).
