# 201flaviosilva.github.io — Wiki

This is the wiki of my portfolio website. Here I document every version the project had, and how the current one is built.

- 🔗 **Live site:** [201flaviosilva.github.io](https://201flaviosilva.github.io)
- 🎮 **Interactive CV (game):** [201flaviosilva.github.io/s/game](https://201flaviosilva.github.io/s/game)
- 💻 **Source code:** [github.com/201flaviosilva/201flaviosilva.github.io](https://github.com/201flaviosilva/201flaviosilva.github.io)

Use the sidebar to jump between pages.

## Versions

| Version | What it is | Status |
|---|---|---|
| [PDF CV](V-PDF) | A compact CV page, styled like an HTML document, in English and Portuguese. | Live, the site's home page |
| [V2 Phaser Game](V2-Phaser-Game) | An interactive CV built as a game, with a mini-game for each group of skills. | Live, at `/s/game` |
| [V1 Vanilla Site](V1-Vanilla-Site) | My first portfolio, from the end of 2020, built with HTML, CSS/SCSS and JavaScript. | Previous version |

## How the project is organised

| Path | Contents |
|---|---|
| `PDF/` | The PDF CV page (English and Portuguese), built with HTML, CSS/SCSS and a little JavaScript. |
| `game/` | The Phaser game, built with Vite. |
| `scripts/build-dist.js` | Gathers everything into `dist/`: the PDF CV files at the root and the game at `/s/game`. |
| `.github/` | GitHub Actions workflows (deploy and CodeQL) and the Dependabot configuration. |

The repository uses **npm workspaces**: the root `package.json` manages the root tools and the `game/` workspace, with a single `package-lock.json`.

## Tech stack

- **Game:** [Phaser 4](https://phaser.io/) and [Vite 8](https://vite.dev/).
- **PDF CV:** HTML, CSS/SCSS and plain JavaScript, with the browser's native `<dialog>` for the modal.
- **Local servers:** Vite for the game, and five-server for the PDF CV, with live reload.
- **Node.js:** 22 or later (the `.nvmrc` file pins version 24).
- **CI/CD:** GitHub Actions publishes the site to GitHub Pages on every push to `main`, CodeQL scans the code, and Dependabot opens weekly, grouped update pull requests.

## Run locally

```bash
git clone https://github.com/201flaviosilva/201flaviosilva.github.io.git
cd 201flaviosilva.github.io
nvm use
npm i
npm start
```

`npm start` runs the game and the PDF CV side by side; the PDF CV is served on port 8080.

| Script | What it does |
|---|---|
| `npm start` | Starts the game and the PDF CV together. |
| `npm run start:game` | Starts only the game (Vite dev server). |
| `npm run start:pdf` | Serves only the PDF CV on port 8080, with live reload. |
| `npm run build` | Builds the game and assembles `dist/`, ready to publish. |
| `npm run build:game` | Builds only the game into `game/dist/`. |
| `npm run preview` | Serves `dist/` on port 8090, to check the build before publishing. |

Tip: add `?debug=true` to the game's URL to turn on its debug mode, which is meant for development.

## Deploy

Every push to `main` runs the **Github Pages Deploy** workflow:

1. `npm ci` installs everything (root tools and the game).
2. `npm run build:game` builds the game.
3. `npm run build:dist` assembles `dist/` (steps 2 and 3 run together as `npm run build`).
4. `dist/` is published to the `gh-pages` branch, which GitHub Pages serves.