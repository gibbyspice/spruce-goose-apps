# Spruce Goose Productions: App Store public documents

This repository is the one public home for every app's **App Store public documents**: privacy policy, terms of use and support page. It is served by GitHub Pages from `main` at https://gibbyspice.github.io/spruce-goose-apps/.

**What belongs here:** only those public pages (plain HTML, one shared `style.css`). The public contact on every page is sprucegooseproductions@gmail.com.

**What does not belong here:** app code, build files, scripts, keys or anything private. Each app's code lives in its own repository.

| App | Folder | Code repository |
|---|---|---|
| Chess Court: ELO Trainer (ChessRealm until 2026-12-05) | `chessrealm-elo-trainer/` | gibbyspice/chessrealm-trainer |
| Chess Court: Openings (ChessRealm until 2026-12-05) | `chessrealm-openings/` | gibbyspice/chessrealm-openings |
| Chess Court: Game Study (ChessRealm until 2026-12-05) | `chessrealm-game-study/` | gibbyspice/rork-chessrealm--game-study |
| Next Play Baseball | `next-play-baseball/` | gibbyspice/rork-next-play-baseball |
| Lost Coordinates: Mars (Lost on Mars until 2026-12-25) | `lost-coordinates-mars/` | gibbyspice/marsguesser |
| Lost Coordinates: Moon (Lost on the Moon until 2026-12-29) | `lost-coordinates-moon/` | local repo lost-on-the-moon (not on GitHub yet) |

## Rules

- Each app gets a folder with `index.html` (support), `privacy.html` and `terms.html`, and a link in the root `index.html`.
- Write each page from what the app really does (check its code), not from another app's page.
- When an app changes what data it handles, update its privacy page and the effective date in the same change.
- Never rename this repository or a folder (the Chess Court apps keep their `chessrealm-*` folders for this reason): App Store Connect listings and shipped apps link to these URLs, and GitHub Pages does not redirect after a rename.
- Merging to `main` publishes.
