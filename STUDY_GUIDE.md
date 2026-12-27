# 🎓 Team-16 Presenter Study Guide — Everything About This Project

> Read this end-to-end and you can explain every part of the tool to a judge.
> Built for the stage presentation (Part D) and project-sheet writing.

---

## MODULE 1: What the project actually is

**The story:** A satellite (Meghna-Sat 1) will pass near a piece of space junk
(dead rocket fragment). Someone must decide: *ignore it, wait for better data,
or move the satellite right now?* Our app is the **calculator that helps a
junior night-shift operator make that call.**

It is **not** a game, not an orbit simulator, not connected to NASA.
It is a **decision-support tool**: numbers in → reasoned advice out.

---

## MODULE 2: The 9 inputs (the numbers the app reads)

| Input | Common-case value | What it means (say it like this) |
|---|---|---|
| Alert ID | CDM-2026-884 | The name of the warning report |
| Protected satellite | Meghna-Sat 1 (LEO 540 km) | *Our* satellite — 540 km up, Low Earth Orbit |
| Intruder | SL-16 DEB (~0.4 m) | The junk — a dead rocket fragment, uncontrolled |
| Time to TCA | 26 h | TCA = Time of Closest Approach; the moment of truth is 26 h away |
| Predicted miss | 420 m | How far apart they are predicted to pass |
| Position uncertainty | ±650 m | The prediction's margin of error — the "fog" around the position |
| Collision probability (Pc) | 8.5 × 10⁻⁴ | Chance of collision ≈ **1 in 1,175 ≈ 0.085%** |
| Fuel remaining | 18% | One burn costs ~2 months of mission life |
| Burn upload deadline | 14 h | Last moment to send the "move!" command (12 h before TCA) |
| Next fresh radar | 5 h | Better data arrives in 5 h — will shrink the uncertainty |
| Scheduled mission | 18 h | Coastal flood-mapping pass — a burn may disrupt it |

**The key tension in one line:**
*420 m sounds safe, but the error bar (±650 m) is BIGGER than the gap —
so "420 m" is not a guarantee of anything.*
**"A prediction is not the same thing as certainty."**

---

## MODULE 3: The 3 tests (the whole brain of the app)

The app asks three questions, in this order:

### Test ① — Overlap test
> **Is the miss distance smaller than the uncertainty?**
> `420 < 650` → **YES → OVERLAP**

The "fog" around the predicted positions is wider than the gap, so the paths
*might* intersect. (Miss 2,000 m vs ±650 m → CLEAR instead.)

### Test ② — Threshold test
> **Is Pc at or above 1 in 10,000 (1 × 10⁻⁴)?**
> `8.5 × 10⁻⁴ ≥ 1 × 10⁻⁴` → **YES → maneuver planning required**

Source: NASA-style reference threshold stated in the Starter Pack.
Our tool also has a second, stricter line: **Pc ≥ 1 in 100 (1%) = EXTREME →
burn immediately, do not wait** — our team's escalation rule (so even an
absurd input like Pc = 0.5 gets a sensible answer).

### Test ③ — Timing test
> **Will fresh radar arrive before the upload deadline with enough spare time?**
> Radar at 5 h vs deadline at 14 h → **9.0 h spare**
> (minimum wanted: 2 h; deadline itself must be > 6 h to not be "critical")
> → **timing OK — waiting is possible**

---

## MODULE 4: The decision table (3 tests → 1 verdict)

Checked **top to bottom, first match wins**:

| # | Condition | Verdict | Why |
|---|---|---|---|
| 1 | **Pc ≥ 1%** (extreme) | 🔴 IMMEDIATE AVOIDANCE BURN | Risk so high, waiting is unacceptable |
| 2 | **Pc above threshold** AND **timing bad** (radar too late / thin margin / deadline critical) | 🔴 IMMEDIATE AVOIDANCE BURN | Risk is real + no time to get better data |
| 3 | **Pc below threshold** | 🟢 MONITOR ONLY | Risk too low to act — even if overlap exists |
| 4 | **Pc above threshold** AND **radar arrives in time** | 🟡 PREP & WAIT FOR FRESH RADAR | Risk real, but better data is coming — don't burn fuel on bad information |

**Why the order matters:** extreme risk overrides everything (checked first);
below-threshold always monitors; "wait" only happens when waiting is *safe*.

---

## MODULE 5: Walk-through of the common case (this is rubric item A3)

Card 04 shows exactly this, in 5 steps:

```
Step 1 · INPUT      → the 9 numbers above
Step 2 · OVERLAP    → 420 < 650 → paths OVERLAP
Step 3 · THRESHOLD  → 8.5×10⁻⁴ ≥ 1×10⁻⁴ → planning REQUIRED (not extreme)
Step 4 · TIMING     → radar 5h vs deadline 14h → 9.0 h spare → ADEQUATE
Step 5 · RESULT     → not extreme + has time → 🟡 PREP & WAIT FOR FRESH RADAR
```

**The one-paragraph story for judges:**

> "The risk is real — the paths overlap and Pc is 8.5 times above the maneuver
> threshold — so we can't ignore it. But fresh radar arrives in 5 hours with
> 9 hours to spare before the upload deadline. Waiting costs nothing, and the
> new data will shrink the ±650 m fog and likely drop Pc below threshold —
> saving ~2 months of mission life and protecting the 18-hour flood-mapping
> pass. So: stage the maneuver now, reassess at T+5, decide before T+14."

**Why NOT the other two verdicts:**
- *Why not Monitor Only?* → Pc is **above** threshold **and** paths overlap.
  Ignoring risks a satellite over one burn's worth of fuel.
- *Why not Immediate Burn?* → 9 hours of margin exist. Burning now spends
  18% fuel and 2 months of life on numbers that will be **replaced in 5 hours**
  by better data. Premature.

---

## MODULE 6: The safety nets (added for live demos)

| Situation a judge might type | The tool's response |
|---|---|
| Negative uncertainty (−500), Pc = 5, fuel = 500%, empty field | ❌ INVALID INPUT card — lists what's wrong, refuses to decide on nonsense |
| Pc = 0.5 (50%) | 🔴 IMMEDIATE BURN — extreme (1-in-100 escalation line) |
| Radar arrives after the deadline | 🔴 IMMEDIATE BURN — timing ("radar too late" in the trace) |
| Pc = 0 | 🟢 Monitor Only, shows "no risk" (not "1 in ∞") |
| Overlap but low Pc | 🟢 Monitor Only — text explains overlap alone isn't enough |

Every input combination gives a coherent answer — 11 tested scenarios, all passing.

---

## MODULE 7: The tech (30-second version)

- **One file** (`index.html`), three languages inlined: **HTML** = structure,
  **CSS** (`<style>` block) = looks, **JavaScript** (`<script>` blocks:
  logic, scenarios, app) = the thinking. Downloading this one file is enough.
- **No backend, no server, no NASA connection** — everything runs in the
  browser. Type → click → results instantly. Nothing can crash on stage.
- The logic lives in `CDMLogic.decide()` (the inlined logic section):
  validate → read inputs → 3 tests → pick verdict; the inlined app section
  renders cards 02–06 plus the live encounter-plane visual in card 03.
- **GitHub Pages** hosts it free; the repo carries continuous milestone
  commits (rubric A5), all before the Dec 31 deadline.
- **AI assisted with code; humans decided everything** — disclosed in README.

---

## MODULE 8: Terms to say correctly on stage

| Term | One-liner |
|---|---|
| CDM | Conjunction Data Message — the official alert report |
| TCA | Time of Closest Approach — countdown to closest pass |
| Pc | Collision probability ("8.5 times 10 to the minus 4, about 1 in 1,175") |
| Uncertainty | Margin of error around the predicted position |
| Overlap | Miss distance smaller than uncertainty → paths might intersect |
| Burn / ΔV | Firing thrusters to change speed; ΔV = the fuel cost |
| Threshold | 1 in 10,000 — where maneuver planning begins |
| LEO | Low Earth Orbit (~540 km here), objects travel ~7.5 km/s |
| Assumption | What the model takes as true (simplified, educational) |

---

## MODULE 9: Where every mark comes from (Part A rubric)

| Criterion | Marks | Where it shows in our project |
|---|---|---|
| A1 Fit to user & problem | 10 | Plain-language odds, Next Checks card, fast readout |
| A2 Scientific & technical reasoning | 15 | Interpretation of all 6 parameters + Card 06 assumptions/limits |
| A3 Evidence from common case | 10 | Card 04 decision trace (Input → Logic → Result) |
| A4 Usability + demo video | 10 | Numbered-card UX + 60–90s video (states ≥1 limit) |
| A5 Delivery, GitHub, disclosure | 5 | Public repo, continuous commits, README disclosure |

---

## MODULE 10: Self-test — if you answer these, you're ready

1. Why is 420 m not safe by itself? → *(uncertainty ±650 is bigger than the gap)*
2. What are the 3 tests? → *(overlap / threshold / timing)*
3. Why Prep & Wait instead of Burn for the common case? → *(9 h margin, radar in 5 h, burn costs fuel + mission life)*
4. What does Pc ≥ 1% do? → *(forces immediate burn, no waiting)*
5. Where do the thresholds come from? → *(1-in-10,000: NASA reference from Starter Pack; 1-in-100: our team escalation rule)*
6. What happens if a judge types fuel = 500? → *(rejected with a clear error card)*
7. What are the 3 biggest limitations? → *(simplified educational model, no live tracking data, decision-support only — not an authority for real commands)*
8. What can't the tool do? → *(issue real commands, verify the actual trajectory, model thruster error / other objects)*
9. Which rubric item is worth most? → *(A2 reasoning & assumptions = 15 marks)*
10. What must be done before Dec 31, 11:59 PM BDT? → *(final commit, demo video, project sheet, paper, all Google Form uploads)*

---

*Judge Q&A answers: rehearse with your team's pitch script (kept off-repo).
Video run-through: see the team's demo video script (kept off-repo).
For the submission sheet fields see `project_sheet_template.md`.*
