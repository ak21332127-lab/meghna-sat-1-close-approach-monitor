# 1-PAGE PROJECT SHEET (Template)

**Submit as PDF into the Official Submission Google Form by December 31, 2026 — 11:59 PM (BDT)**

---

## TEAM & PROJECT OVERVIEW

| Field | Entry |
|---|---|
| **Team Name & Tool Name** | [Team Name] — Meghna-Sat 1 Close-Approach Monitor |
| **Build Track (tick one)** | ☑ **Track A: Working Prototype** ☐ Track B: Clickable Mockup |
| **GitHub Repo URL (Track A only)** | https://github.com/[org]/[repo] |
| **How your tool decides (3–4 lines)** | The tool runs three chained tests on every close-approach alert: (1) an **overlap test** — is the predicted miss distance smaller than the position uncertainty? (2) a **threshold test** — is the collision probability Pc above NASA's 1-in-10,000 maneuver-planning line? (3) a **timing test** — does the next fresh radar update arrive with adequate margin before the burn upload deadline? Combining the three results, it returns one of three operational actions — **Monitor Only / Prep & Wait for Fresh Radar / Immediate Avoidance Burn** — plus exact next checks, fuel and mission-task notes, and stated assumptions. |
| **Key assumptions & limits** | Assumes supplied Pc and uncertainty are current and Gaussian-distributed; assumes one avoidance burn costs ~2 months mission life; does not model thruster pointing error, second-order perturbations, or multi-object conjunctions; radar-shrink benefit is assumed, not guaranteed; recommendation is decision-support only — final authority rests with the flight-dynamics supervisor. |
| **AI, code & design tools used** | AI coding assistant used to draft initial HTML/CSS/JS structure and decision-logic pseudocode; team verified all thresholds against the BSCF Starter Pack and approved final logic. Built in plain HTML/CSS/vanilla JavaScript — no frameworks, no paid hosting, no external services. |
| **Stage presenters (5–6 names)** | [Name 1], [Name 2], [Name 3], [Name 4], [Name 5] |

---

### Tool summary (for judges)

**Problem:** Turn raw CDM alert numbers (miss distance, ±uncertainty, Pc, fuel, radar timing, burn deadline) into a clear risk readout + recommended action for a night-shift operator.

**Common case result (CDM-2026-884):** Miss 420 m vs uncertainty ±650 m → overlap; Pc 8.5×10⁻⁴ (1 in 1,175) → above 1-in-10,000 threshold; fresh radar in 5 h vs burn deadline in 14 h → 9 h margin → **PREP & WAIT FOR FRESH RADAR**, re-run on fresh data, escalate to Immediate Burn only if risk persists before the upload window.

**Honest limit:** Assumes fresh radar shrinks uncertainty as expected; if it doesn't, the tool escalates to Immediate Avoidance Burn before the deadline.

---

*3rd BSCF National Astronomy Camp-26 · Secondary Group · @bscf_24 · #3rdBSCFAstroCamp*
