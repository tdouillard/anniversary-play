# Les mots surprises

[![Hub](https://img.shields.io/badge/listed%20on-Hub-5b6cff)](https://tdouillard.github.io/hub/)

<!-- hub: kind=game icon=heart en="Anniversary game" fr="Jeu d’anniversaire" de="Jubiläumsspiel" -->

A small crossword game in French and English, made as an anniversary present. Finding all the words of a theme reveals part of the surprise. It is a static site that runs on GitHub Pages.

**Live:** https://tdouillard.github.io/anniversary-play/

## Screenshots

| Home | Playing |
|---|---|
| ![Home](screenshots/home.png) | ![Playing](screenshots/play.png) |

## Features

- The browser builds a connected crossword grid from `puzzle.json`. There is no build step and no server code.
- Themed word families: completing every word of a theme reveals that theme. A picture appears once everything is found.
- Correct words and their shared letters turn green. A check button and a restart button sit above the grid.
- A FR / EN switch. The browser remembers the language choice in `localStorage`.
- Keyboard navigation (arrow keys, Backspace, Enter) and a clue banner on mobile.

## Getting started

### Prerequisites

- Node 22+ (only to serve the files locally; any static HTTP server works)

### Setup

```sh
git clone https://github.com/tdouillard/anniversary-play.git
cd anniversary-play
```

### Run

Serve the folder over HTTP: the page loads `puzzle.json` with `fetch`, which does not work from `file://`.

```sh
npx serve .      # http://localhost:3000
```

If port 3000 is already in use, `serve` picks another port and prints it.

## Project structure

```
index.html         page markup (French by default, translated at runtime)
script.js          grid generation, input handling, reveals, FR/EN interface text
styles.css         layout and theme, including the mobile layout
puzzle.json        puzzle content: themes, words, clues, English translations
CHANGELOG.md       versions of the game, newest first
result-asset.png   picture shown when the puzzle is complete
screenshots/       README screenshots
```

## Edit the puzzle

Update `puzzle.json`:

- `themes` defines each reveal. Every theme needs a unique `id` and a `reveal` string.
- `words` defines the answer, clue, and owning theme for each entry. Each word's `theme` must match a theme `id`.
- `answer` values may contain spaces or accents; the grid removes them when placing letters.
- `translations.en` holds the English title, credit, completion message, theme names/reveals and clues (keyed by word `id`).
- Answers are placed as a connected crossword. If the generator cannot place every word, the page shows a loading error and the browser console lists the unplaced answers (`Impossible de croiser ces mots : …`). Try changing the word list.

The theme is revealed after all its answers have been completed. Correctly completed words and their shared letters are highlighted in green.

## Publish with GitHub Pages

The site is published from the `dev` branch, repository root (`/`). To set it up on a fork: in **Settings > Pages**, choose **Deploy from a branch**, select the branch and `/`, then save. The page uses `index.html` and loads `puzzle.json` from the same directory.

## Contributing

1. Branch from `dev` (the default branch): `feat/<topic>` or `fix/<topic>`.
2. There are no automated tests. Serve the site and check that the grid builds (no loading error, nothing in the console), that words can be solved, and that the FR / EN switch works.
3. Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
4. Open a PR against `dev` with a short description, and a screenshot for UI changes.

Details in [CONTRIBUTING.md](CONTRIBUTING.md). Coding agents: see [AGENTS.md](AGENTS.md).

## License

This repository has no license file.
