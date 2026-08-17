# Carom

Carom is a neon top-down paddle duel built with Canvas 2D. Curve shots with paddle motion, bank the ball around the amber obstacles, and win by reaching 11 points with a two-point lead.

## Run

```bash
npm install
npm run dev
```

Create a static production build with `npm run build`; the deployable site is written to `dist/`.

## Controls

Solo: `W/S` or `↑/↓` move Player One. Versus adds `↑/↓` for Player Two. `P` or `Esc` pauses, `M` toggles sound, and backtick toggles the diagnostics overlay. Menus use `W/S` or arrow keys plus `Enter`/`Space`.

The browser exposes a deterministic `window.__carom` API for stepping, posing, and inspecting the simulation; see `specs/instrumentation.md`.
