# AGENTS.md

## Commands
- Install: nothing to install (no `package.json`, no build step).
- Run: `npx serve .` (port 3000, or the free port `serve` prints). Serve over HTTP: `puzzle.json` is loaded with `fetch` and fails from `file://`.
- Test: no automated tests. Check the page by hand (see Verification).
- Lint / format: none configured. Follow the existing style (2-space indent, double quotes, semicolons).

## Stack and layout
- Plain HTML, CSS and JavaScript, no framework and no dependencies (Google Fonts loaded from `index.html`).
- `index.html`: markup, French by default. Elements with `data-i18n*` attributes are translated at runtime.
- `script.js`: loads `puzzle.json`, builds the crossword (`placePuzzle`), handles input and reveals. The FR / EN interface text is in `interfaceText`.
- `styles.css`: layout and theme, mobile included.
- `puzzle.json`: themes, words, clues, English translations under `translations.en`.
- `result-asset.png`: picture shown when every theme is revealed.
- Deployed by GitHub Pages from the `dev` branch, root `/`. Whatever lands on `dev` goes live.

## Conventions
- Default branch is `dev`: branch from `dev`, open PRs into `dev` (there is no `main`).
- Conventional Commits, one topic per PR.
- Every change players can notice adds a version at the top of `CHANGELOG.md` in the same commit or PR (feature = minor, fix = patch; docs, CI and internal changes need none). This repo has no `package.json`, so the changelog alone holds the version.
- No new dependency without a reason in the PR. Keep the site static: no build step.
- Every user-facing string exists in French and English: `interfaceText` in `script.js`, and `translations.en` in `puzzle.json` for puzzle content.
- Word `id`s in `puzzle.json` are the keys of the English clues. Change both together.

## Don't
- Don't remove the Hub badge from the README: it lists the repo on the Hub.
- Don't remove the `<!-- hub: ... -->` comment from the README.
- Don't commit secrets.
- Don't commit temporary scripts (screenshot scripts and the like).

## Verification
- Serve the site, then check that the grid builds with no error in the console, that a word turns green once solved, that a theme is revealed when all of its words are done, and that the FR / EN switch works.
- After editing `puzzle.json`, check that every word is placed (otherwise the page shows a loading error and the console lists the unplaced answers).
- After a UI change: refresh `screenshots/` (PNG, 1280x800).
