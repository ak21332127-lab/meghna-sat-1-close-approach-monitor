# Showcase Landscape Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an opt-in Showcase Mode to the personal-repo live build containing a Verdict Landscape heatmap (miss × Pc colored by the real `decide()` logic) with a live marker, click/drag input control, and a play sweep — without changing any existing behavior when Showcase is OFF.

**Architecture:** One additive feature inside the existing single-file `index.html`: a topbar toggle button, a hidden-by-default panel in the Decision section with a 2D canvas, and an IIFE-scoped JS module (same app script) that (a) renders the grid by calling the existing pure logic `L.decide(values)` per cell, (b) maps canvas clicks back to `miss`/`pc` inputs, and (c) animates a miss-distance sweep reusing the existing analyze/render path. No logic.js changes, no new files, no dependencies.

**Tech Stack:** Vanilla HTML/CSS/JS in one file, Canvas 2D, existing `window.CDMLogic.decide()` + `tr()` i18n helpers. Tests: local `http.server` + in-browser evaluate assertions (repo has no test harness).

**Spec:** `docs/superpowers/specs/2026-12-30-showcase-landscape-design.md`

## Global Constraints

- Showcase toggle default **OFF** = today’s layout/behavior identical (submission-safe).
- No changes to decision logic, thresholds (Pc 1e-4 / extreme 1e-2 / 2 h radar margin), or verdict strings (`Monitor Only`, `Prep & Wait for Fresh Radar`, `Immediate Avoidance Burn`).
- Single self-contained `index.html`; fully offline; Canvas 2D only.
- Grid 48×36 (1,728 `decide()` calls/render); recompute debounced 150 ms on radar/deadline/fuel edits only.
- Axis ranges fixed: miss 0–2000 m (linear), Pc 1e-6–1e-1 (log). Marker clamps inside axes.
- Current HEAD may differ from the spec’s baseline (user’s pastel-cosmos redesign, `eb8e1f8`): Task 1 re-verifies live IDs/helpers before building; adapt selectors to what exists, never rename existing IDs.

## Review Focus

- **Pc = 0 typed by user:** log axis must never produce NaN — marker clamps to axis floor (1e-6), grid rendering unaffected. (Task 3 test)
- **Radar empty/invalid:** landscape must not crash or paint garbage — keep last good grid, show caption hint. (Task 3 test)
- **Toggle OFF mid-sweep:** animation stops immediately and original miss/Pc inputs are restored. (Task 4 test)
- **Miss > 2000 / Pc > 0.1 typed:** marker clamps to edge; readout still shows true typed values. (Task 3 test)
- **Language switch while Showcase ON:** canvas region labels + panel texts redraw in the new language without needing a page reload. (Task 5 test)

---

### Task 1: Baseline verification + failing checks

**Files:**
- Modify: none yet
- Test: browser evaluate script (run manually via devtools/Playwright-style evaluate against locally served page)

**Interfaces:**
- Consumes: current `index.html` at HEAD (pastel-cosmos redesign) — record exact names for: logic handle (`window.CDMLogic.decide` or current equivalent), input readers (`values()`/`num()` or current equivalent), i18n helper (`tr(en,bn)` or current equivalent), Decision section container id/class, topbar actions container.
- Produces: a written baseline list in the task transcript of the exact selectors/signatures Tasks 2–5 must use.

- [ ] **Step 1: Serve and probe current build**

Run: `python -m http.server 8767` in repo root; open `/index.html`.
Evaluate: verdict for common case, `typeof CDMLogic.decide`, presence of `#btn-flip-pc`, `#clock-caption`.
Expected: common = `Prep & Wait for Fresh Radar`; all probed hooks present (note any renames from the pastel redesign).

- [ ] **Step 2: Write failing landscape assertions**

Evaluate script asserting: `#btn-showcase` null, `#landscape` canvas null, `typeof renderLandscape === 'undefined'` (via `window.CDMApp` keys if exposed immediately — otherwise DOM absence is the failing check).
Expected: FAIL (elements absent) — this is the red state.

- [ ] **Step 3: Regression baseline snapshot**

Evaluate: the 3 preset verdicts + one sweep flip value (`sweepPc` first flip ≈ 1e-4).
Expected: PASS today; must still PASS after every later task.

### Task 2: Showcase toggle + panel scaffold (HTML/CSS only)

**Files:**
- Modify: `index.html` (topbar actions; Decision section after Next Checks card)

**Interfaces:**
- Consumes: Task 1 selector list.
- Produces: `#btn-showcase` (toggle button, `aria-pressed`), `#landscape-panel` (hidden by default via `[hidden]`), `<canvas id="landscape" width="720" height="440">`, `#landscape-readout`, `#btn-land-play`. Panel heading/labels carry `data-i18n` keys: `landHead`, `landPlay`, `landHint`.

- [ ] **Step 1: Failing check** — evaluate: `document.querySelector('#landscape-panel')` is null.
- [ ] **Step 2: Add markup** — toggle button beside existing topbar buttons; panel after the Next Checks container in Decision; canvas + readout + play button; all texts via existing i18n attributes with EN defaults (matches current pattern).
- [ ] **Step 3: Add CSS** — `.landscape-panel` glass/HUD frame (corner brackets via pseudo-elements), canvas `width:100%;height:auto`, toggle active state. No existing rule edits except additions.
- [ ] **Step 4: Verify** — reload: panel hidden, toggle visible; computed style of panel `display:none` while `[hidden]`; zero console errors; Task 1 regression snapshot still passes.
- [ ] **Step 5: Commit** — `git add index.html && git commit -m "feat(ui): showcase landscape panel scaffold (hidden by default)"`

### Task 3: Landscape renderer (grid + marker)

**Files:**
- Modify: `index.html` (app script only; add functions inside existing IIFE)

**Interfaces:**
- Consumes: `decide(v)` pure logic (Task 1 signatures), `values()` snapshot shape `{tca,miss,unc,pc,fuel,deadline,radar,mission}`.
- Produces: `renderLandscape()` (reads current inputs, paints grid+labels+marker), `scheduleLandscape()` (150 ms debounce, no-op when Showcase OFF or inputs invalid), `LAND` constants `{cols:48, rows:36, missMax:2000, pcMin:1e-6, pcMax:1e-1}`. Expose via existing app export object if one exists (`window.CDMApp.renderLandscape`).

- [ ] **Step 1: Failing checks**
Evaluate after enabling panel manually (`panel.hidden=false`):
`typeof renderLandscape` not a function yet; canvas all-transparent.
- [ ] **Step 2: Implement grid paint**
For each cell (col→miss linear, row→Pc log-interpolated), call `decide({...values(), miss, pc})`, fill by `level` color (green `#2fe0a5`, amber `#ffb545`, red `#fb7185` at ~0.8 alpha over panel bg). Draw region labels per band present, axis ticks (miss 0/500/1000/1500/2000; Pc 1e-6/1e-4/1e-2/1e-1), white marker dot + crosshair at clamped current (miss,Pc), readout text set from DOM (not canvas).
- [ ] **Step 3: Edge behaviors** — Pc=0 clamps to floor; miss>2000/Pc>0.1 clamp marker; invalid/empty radar → keep previous grid, set readout hint text, no throw.
- [ ] **Step 4: Verify with pixel probes**
Evaluate: enable showcase; sample canvas pixels: (miss≈1800, Pc≈1e-5) is green-dominant; (miss≈100, Pc≈5e-2) is red-dominant; common-case band (Pc 8.5e-4, timing OK) amber-dominant. Then set radar=20 (deadline 14) → middle band sample turns red-dominant (amber collapse).
Expected: all probes pass; zero console errors.
- [ ] **Step 5: Commit** — `git add index.html && git commit -m "feat(ui): verdict landscape renderer from decide()"`

### Task 4: Interactions — toggle, click/drag, play sweep

**Files:**
- Modify: `index.html` (app script wiring section)

**Interfaces:**
- Consumes: Task 3 `renderLandscape`, `scheduleLandscape`, existing input readers/writers and `analyze()` re-render entry point (Task 1 names).
- Produces: toggle behavior on `#btn-showcase` (aria-pressed, panel show/hide, first show triggers `renderLandscape()`), canvas pointer handlers `landFromEvent(e) -> {miss, pc}` (inverse log mapping, clamps), `playSweep()` / `stopSweep(restore=true)`; input-event hook: existing form `input` listeners also call `scheduleLandscape()`.

- [ ] **Step 1: Failing checks** — click canvas center: inputs unchanged; toggle does not exist yet (from Task 2 it exists but inert — assert panel stays hidden after click).
- [ ] **Step 2: Implement toggle + pointer mapping**
Pointerdown/move (with capture): set `miss`/`pc` input values (pc formatted ≤6 significant digits), dispatch existing analyze path, update marker readout live; pointerup finalizes. Log-inverse: `pc = 10^(logMin + (1 - y/H)*(logMax-logMin))`.
- [ ] **Step 3: Implement play sweep**
100 ms interval, 50 steps: miss = 0→2000 linear at current Pc; each step set input + analyze + `renderLandscape()` (marker only redraw if grid unchanged — reuse last grid image for perf: keep offscreen canvas bitmap from Task 3). Stop: second click, toggle-off, or completion → restore original miss/pc values + analyze.
- [ ] **Step 4: Verify**
Evaluate: toggle on → panel visible; simulate click at known coords → miss/pc inputs within tolerance of inverse mapping and verdict text matches `decide()` for them; start sweep → after ≥1.5 s verdict differs from start (crossed a boundary) OR marker readout changed monotonically; stop mid-sweep → inputs restored to pre-sweep values; toggle off mid-sweep → same restore.
Expected: all pass; zero console errors.
- [ ] **Step 5: Commit** — `git add index.html && git commit -m "feat(ui): landscape interactions + play sweep"`

### Task 5: Language, regression suite, submission-safety check

**Files:**
- Modify: `index.html` (BN dictionary entries for Task 2 keys; `tr()` calls in readout/play texts)

**Interfaces:**
- Consumes: existing i18n mechanism (Task 1 names). Produces: BN strings for `landHead`, `landPlay`, `landHint`, readout template; canvas region labels switch via `tr()` at paint time.

- [ ] **Step 1: Failing check** — switch language to Bangla: panel heading still English.
- [ ] **Step 2: Implement** — add BN entries; ensure `setLang` (or current equivalent) calls `renderLandscape()` after switching; play-button label swaps via existing static mechanism.
- [ ] **Step 3: Full regression evaluate script (single run, all asserts):**
  1. Showcase OFF (fresh load): panel hidden, Task 1 baseline verdicts/sweep/clock/BN-toggle all pass.
  2. Showcase ON: Task 3 pixel probes + Task 4 interaction asserts pass.
  3. BN mode: heading + readout Bangla, verdict strings still exact English.
  4. Offline sanity: no external requests beyond pre-existing ones (grep index for new `http` refs = 0 additions).
Expected: ALL PASS, zero console errors.
- [ ] **Step 4: Visual check** — screenshots ON vs OFF (topbar + Decision) confirm OFF layout unchanged.
- [ ] **Step 5: Commit + push** — `git add index.html && git commit -m "feat(ui): showcase landscape i18n + regression pass"` then `git push origin master`; verify Pages rebuild contains `#landscape` (fetch live HTML, grep).
