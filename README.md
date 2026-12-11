# gh-pages: Kindling

This branch only hosts a small offline web game, served by GitHub Pages. It is separate from the Project Euler solutions on `main`, which this branch does not touch.

**Kindling** is a story roguelite card game. You and a small ember creature you name climb three regions to relight the sun, through turn-based card fights, strangers on the road and campfires. Your companion's bond, traits and memories carry over between runs.

- `index.html`: the whole game (no dependencies, no network)
- `sw.js`: service worker so it works offline
- `manifest.webmanifest`, `icons/`: home-screen install

Progress is saved in the browser's localStorage.
