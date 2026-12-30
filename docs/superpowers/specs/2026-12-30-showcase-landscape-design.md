# Showcase Mode — Verdict Landscape Lab (design)

Date: 2026-12-30 · Target: personal repo live build (`meghna-sat-monitor/index.html`, single file)
Status: awaiting approval

## Intent

A fun, jaw-dropping layer for the live build that shows the *entire*
verdict space at once — every miss distance × every Pc, colored by the
verdict our own `decide()` logic returns — with the current inputs as a
live marker. Built for the “wow” moment and for teaching; it must not
change, weaken, or obscure the competition-proven layout.

## Goals

- A **Showcase Mode** toggle (topbar, next to the language toggle).
  Default **OFF** = today’s layout, pixel-identical behavior.
- When ON, a **Verdict Landscape** panel appears in the Decision
  section (after Next Checks, before Flip Finder):
  - Canvas heatmap: X = miss distance 0–2000 m, Y = Pc (log scale
    1e-6 → 1e-1). Cell color = `decide()` level
    (green / amber / red) with the *current* radar/deadline/fuel/TCA
    values held fixed — so delaying the radar visibly collapses the
    amber band into red. That shift is the educational payoff.
  - Region labels drawn on canvas (MONITOR ONLY / PREP & WAIT /
    IMMEDIATE BURN zones), axis ticks, HUD frame styling.
  - Current-inputs marker (dot + crosshair + readout). Updates live
    as the user types anywhere in the form.
  - **Click/drag on the map** sets miss + Pc inputs and re-analyzes.
- A **▶ Sweep the map** play button: animates miss 0→2000 m over ~5 s
  at the current Pc (throttled analyze steps, like the Flip Finder),
  marker traveling across the landscape while the verdict card flips.
  Second click stops; inputs restore afterwards.
- Language: panel heading/labels/play button/caption translate EN/Bangla
  via the existing `tr()` system. Axis numbers stay numeric.

## Non-goals

- No changes to `decide()` logic, thresholds, verdict strings, or any
  existing section’s behavior when Showcase Mode is OFF.
- No new files/CDNs/libraries; everything stays in the single
  self-contained `index.html`, fully offline.
- Not for APHELION `main`/`UI-Asim` (Raid’s stack) unless separately asked.

## Constraints

- Single-file build; canvas 2D only (no Three.js involvement).
- Performance: grid 48×36 ≈ 1,728 pure-arithmetic `decide()` calls per
  render (measured target <50 ms); recompute debounced 150 ms after
  radar/deadline/fuel edits, not on every keystroke of miss/Pc (marker
  alone moves then).
- Must remain fully usable with Showcase OFF (default submission state).

## Approach (chosen)

Hybrid of the three sketched directions, weighted by build risk:

1. **Verdict Landscape Lab** (core) — spatial proof of the logic;
   unique, judges can *see* the flip boundaries.
2. **Hologram HUD styling** (skin) — corner-bracket frame, scanline
   sweep on toggle-on, glass panel — spectacle without touching layout.
3. **Storyboard sweep** (motion) — the play button is a 5-second
   “night shift in one gesture” for video/demo moments.

Rejected: full Hologram Cockpit rebuild (readability/projector risk,
high regression risk on the submission build) and scroll-driven
Storyboard as the main layout (scroll-jacking annoys judges using the
tool themselves).

## Components (all inside `index.html`)

- CSS: `.landscape-panel`, canvas frame, toggle active state.
- HTML: toggle button `#btn-showcase`; panel `#landscape-panel`
  (hidden unless Showcase ON) with `<canvas id="landscape">`,
  readout line, play button `#btn-land-play`.
- JS:
  - `renderLandscape()` — builds offscreen grid via `L.decide()`,
    draws cells, labels, marker, crosshair.
  - `landFromEvent(e)` — canvas → (miss, Pc) inverse mapping (log Y).
  - Pointer handlers (down/move/up) — drag sets inputs + `analyze()`.
  - `playSweep()` — interval-driven miss sweep, restore on stop/end.
  - Hooks: existing input listeners + `analyze()` call
    `scheduleLandscape()` (debounced) only when Showcase is ON.

## Verification

- Browser tests: toggle on/off (layout identical when off), marker
  tracks typed miss/Pc, radar delay to 20 h collapses amber band,
  click-map sets inputs and verdict follows, play sweep flips verdict
  at the unc boundary and restores inputs, BN labels switch,
  zero console errors, offline single-file still works.
- Regression: all existing scenario/sweep/clock tests still pass.
