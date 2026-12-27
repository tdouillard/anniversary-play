# Contributing

Thanks for helping with *Les mots surprises*.

## Workflow

1. Branch from `dev` (the default branch, also the one GitHub Pages publishes): `feat/<topic>`, `fix/<topic>` or `docs/<topic>`.
2. Make your change. Keep the site static: plain HTML, CSS and JavaScript, no build step, no new dependency without a reason in the PR.
3. Serve the site locally and check it by hand (see below).
4. Commit with [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, `style:`, `refactor:`.
5. Open a PR against `dev` with a short description and, for UI changes, a screenshot.

## Running locally

```sh
npx serve .      # http://localhost:3000
```

The page loads `puzzle.json` with `fetch`, so opening `index.html` straight from disk does not work.

## Manual checks

There are no automated tests. Before opening a PR, check that:

- the grid builds with no loading error and nothing in the browser console;
- typing a correct answer turns the word green, and finishing a theme reveals it;
- the check and restart buttons work;
- the FR / EN switch translates the interface and the clues;
- the layout still works on a narrow (mobile) viewport.

## Editing the puzzle

See *Edit the puzzle* in the [README](README.md). Every word needs an English clue under `translations.en.words`, keyed by the word `id`. Every theme needs an English entry under `translations.en.themes`.

## Changelog

A change players can notice adds a version at the top of [`CHANGELOG.md`](CHANGELOG.md): a feature bumps the minor version, a fix the patch version. Docs, CI and internal changes need none. CI checks the format and the order of the changelog.

## Screenshots

After a visible UI change, refresh the PNGs in `screenshots/` (1280x800, taken from the running site).

## README

Keep the Hub badge and the `<!-- hub: ... -->` comment at the top of the README: they list the repo on the Hub.
