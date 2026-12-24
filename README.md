# Wave Interference Simulator

An interactive ripple-tank simulator that runs in your browser.

**🔗 Try it live:** <https://blaze157.github.io/wave-interference-simulator/>

## About

This repository hosts the Wave Interference Simulator on GitHub Pages. The app is a single `index.html` — open the live link above, or open `index.html` locally. Drive one to four point sources and watch the 2-D wave equation produce interference fringes, wall reflections, and beats between sources.

Features:

- **Per-source controls** — right-click a source (long-press on touch) for its menu: phase shift φ and a frequency multiplier (×1 follows the toolbar frequency, ×2 drives an octave up, ×0 mutes).
- **Per-wall reflections** — four toolbar buttons toggle each wall between reflecting and absorbing (open). Absorbing walls use a first-order Sommerfeld condition, so waves leave the tank instead of bouncing.
- **Adjustable resolution** — a cells-per-metre slider rebuilds the grid (10–40) and resamples the field in place; the physics time step shrinks with the cell size to stay stable.
- **Accessibility** — a photosensitivity warning is shown on every load, before the simulation starts.
- Touch parity: drag sources, double-tap to remove, two-finger pan, pinch zoom; keyboard shortcuts (Space/R/C/D).

The physics is a leapfrog finite-difference scheme on a padded grid with a uniform-substep accumulator (exact-Δt substeps only — jittered substep sizes parametrically amplify the marginally-stable scheme).

## Ideas & requests

Want a different tool? Share an idea on the [tool-ideas board](https://github.com/blaze157/tool-ideas).