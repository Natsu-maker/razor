# Razor

An endless wave game for the browser. Hold to go up, release to go down.

Single file, no assets, no build step. Everything (graphics, music, sound effects) is generated in code.

## Play

Open `index.html`, or use the GitHub Pages build of this repo.

- **Hold** mouse, touch, `Space`, `W` or `Up` to climb. Release to fall.
- `Esc` or `P` pauses. `M` toggles music.
- Difficulty (Easy, Normal, Hard) is picked on the start screen.

## What is in it

- Procedural corridors: diagonals, zigzags, straights, squeezes and open arenas.
- Hazards: wall spikes, floating blocks, moving pistons.
- Portals: **mini** wave (smaller, steeper, tighter gaps) and **flip** zones (the screen flips and your controls feel inverted).
- Zones every 4200 units: the palette changes and the tempo and speed step up.
- Procedural synth music tied to the speed.
- Stats: best per difficulty, total distance, runs, deaths, average run, longest flip streak.
- One rewarded-ad revive per run, plus CrazyGames SDK hooks for midgame ads, gameplay start/stop, and cloud save.
- Works in portrait and landscape.

## Tuning

Everything that decides how the game feels is in the `Tuning` block near the top of the script in `index.html`: speed, tempo steps, zone length, wave size and slope, difficulty multipliers and palettes.

## Testing

Open `index.html#debug` to expose `window.__razor` (world generator, simulator and an autopilot used for testing).

## CrazyGames checklist

- [x] CrazyGames SDK v3 loaded and initialised, with safe fallbacks when it is absent.
- [x] `gameplayStart` / `gameplayStop` around runs, audio muted during ads.
- [x] Rewarded ad for the revive, midgame ad between runs (rate limited).
- [x] Pauses on blur and when the tab is hidden.
- [ ] Cover images and description, per the current CrazyGames developer docs.
- [ ] Test inside the CrazyGames QA tool before submitting.
