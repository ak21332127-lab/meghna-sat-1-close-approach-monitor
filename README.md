# Meghna-Sat 1 — Close-Approach Monitor

**Team-16** · Decision-support tool for the night-shift junior operator monitoring Meghna-Sat 1
3rd BSCF National Astronomy Camp-26 · Secondary Group (Classes 9–10) · **Track A: Working Prototype**

![Track A](https://img.shields.io/badge/Track-A%20Working%20Prototype-4fd1ff)

## The problem

Low Earth Orbit is crowded with debris traveling at ~7.5 km/s. Tonight, a junior operator received **Close-Approach Warning CDM-2026-884** for Meghna-Sat 1. Raw orbital numbers (miss distance, position uncertainty, collision probability, fuel, radar timing, burn deadline) are hard to read under time pressure — and dodging every alert burns precious fuel.

This tool turns the raw alert into a **clear risk readout + recommended action**: *Monitor Only* / *Prep & Wait for Fresh Radar* / *Immediate Avoidance Burn*, plus exact next checks.

## How to run

The tool is built from plain HTML/CSS/JS files (see file map below) — no build step, no dependencies, works offline.

1. Clone or download this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. The common case **CDM-2026-884** loads automatically with the official Starter Pack numbers.
4. Click **▶ Analyze Alert** (or edit inputs and re-run) to see the risk readout, decision trace and next checks.
5. Click **↺** to restore the official CDM-2026-884 defaults at any time.

> Works fully offline — open `index.html` directly from disk (keep `styles.css` and `js/` beside it), no server required.

## File map

| File | Role |
|---|---|
| `index.html` | Page structure (numbered cards 01–06) |
| `styles.css` | Astronomy night-sky theme and layout |
| `js/logic.js` | Decision engine: validation + 3 tests + verdict table (pure logic, no DOM) |
| `js/scenarios.js` | Preset data (official CDM-2026-884 case + 2 labeled examples) |
| `js/app.js` | Screen code: rendering cards 02–06 + live encounter-plane visual |
| `STUDY_GUIDE.md` | Presenter study guide (logic walk-through, glossary, self-test) |

## Decision logic (Input → Decision Logic → Recommendation)

```
1. OVERLAP TEST     miss distance < position uncertainty?  → paths overlap
2. THRESHOLD TEST   Pc ≥ 1 in 10,000 (NASA maneuver threshold)?
3. TIMING TEST      fresh radar arrives before burn upload deadline (≥ 2 h margin)?
4. TIERED OUTPUT    ┌ Monitor Only        : Pc below threshold
                    ├ Prep & Wait for Radar: Pc above threshold BUT fresh radar arrives with margin
                    └ Immediate Burn      : Pc extreme (≥ 1 in 100) OR risk present AND radar too late / time critical
```

### Common case CDM-2026-884 (every team runs this)

| Parameter | Value |
|---|---|
| Protected satellite | Meghna-Sat 1 (active Earth-observation, 540 km altitude) |
| Intruder | Dead rocket fragment SL-16 DEB (~0.4 m, uncontrollable) |
| Time to TCA | 26 hours |
| Predicted miss distance | 420 meters |
| Position uncertainty | ±650 meters (wider than the miss distance → paths overlap) |
| Collision probability (Pc) | 8.5 × 10⁻⁴ ≈ 1 in 1,175 — above NASA's 1-in-10,000 threshold |
| Next fresh radar update | 5 hours |
| Burn upload deadline | 14 hours from now (12 h before TCA) |
| Fuel remaining | 18% (one burn ≈ −2 months mission life) |
| Scheduled mission task | Coastal flood-mapping pass in 18 hours |

**Result: PREP & WAIT FOR FRESH RADAR** — Pc is above threshold and uncertainty overlaps, but fresh radar arrives with 9 hours to spare before the burn upload deadline. Stage the maneuver, re-run the tool on the fresh radar data, and burn only if risk persists.

## Assumptions & limits

- Assumes the supplied Pc and ±650 m uncertainty are current and Gaussian-distributed around the predicted trajectory.
- Assumes fuel cost of one avoidance burn ≈ 2 months of mission life (Starter Pack value).
- Does **not** model thruster pointing error, second-order gravitational perturbations, or conjunctions with other tracked objects.
- Radar-update benefit is assumed, not guaranteed — if the fresh pass fails to shrink uncertainty, escalate to Immediate Avoidance Burn before the deadline.
- Recommendation is **decision-support only**; final authority rests with the flight-dynamics supervisor.

## AI / Tool Disclosure

- **AI coding assistant:** Used to draft the initial HTML/CSS/JS structure and decision-logic pseudocode.
- **Human review:** All decision thresholds (NASA 1-in-10,000 Pc rule, overlap test, radar-margin timing), the CDM-2026-884 input values, and the final recommendation logic were verified and approved by the team against the BSCF Starter Pack fact sheet.
- **Tools:** Plain HTML, CSS and vanilla JavaScript — no frameworks, no paid hosting, no external services.

## Repository rules (Track A)

- Public repository created at the start of development.
- Continuous milestone commits showing real progress (no single bulk upload).
- Final commit pushed **before December 31, 2026 — 11:59 PM (BDT)**.

## Team

**Team-16** — 3rd BSCF National Astronomy Camp-26, Secondary Group

| Role | Name |
|---|---|
| Team | Team-16 |
| Author (Primary) | [Name 1] |
| Co-Author | [Name 2] |
| Co-Author | [Name 3] |
| Stage presenters (5–6) | [Names] |

---
*Submitted for the 3rd BSCF National Astronomy Camp-26 · @bscf_24 · #3rdBSCFAstroCamp #AstroCamp26*
