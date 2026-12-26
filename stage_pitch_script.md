# Stage Pitch Script (3 min) + Judge Q&A Prep (2 min)

**For:** Part D · Live Stage Presentation — 30 marks
**Team:** Exactly 5–6 presenters · 3-minute pitch + 2-minute judge Q&A
**Focus:** Project only — do NOT present the research paper on stage
**Optional:** 4-slide deck (PDF/PPTX)

---

## SLIDE 1 — THE HOOK (Presenter 1, ~30 s)

> "At 7.5 kilometers per second, a 10-centimeter bolt can destroy a satellite. Tonight, **Meghna-Sat 1** received close-approach warning **CDM-2026-884** — and a junior operator has to decide in minutes whether to burn precious fuel or risk a collision. Our tool makes that decision **clear, fast, and defensible**."

---

## SLIDE 2 — HOW IT DECIDES (Presenter 2, ~45 s)

> "Our tool runs four tests in order:
> **One — the overlap test.** Is the predicted miss distance smaller than the position uncertainty? Here, 420 meters versus plus-or-minus 650 — the paths overlap.
> **Two — the threshold test.** Is Pc above 1 in 10,000, NASA's maneuver-planning line? Here, 8.5 times ten to the minus four — yes, 1 in 1,175.
> **Three — the timing test.** Does fresh radar arrive before the burn upload deadline with margin? Here, 5 hours versus 14 — a 9-hour margin.
> **Four — the tiered output:** Monitor Only, Prep and Wait, or Immediate Burn."

---

## SLIDE 3 — THE COMMON CASE (Presenter 3, ~40 s)

> "Running the official CDM-2026-884 numbers: overlap **yes**, Pc above threshold **yes**, but radar arrives with 9 hours to spare. So the recommendation is **Prep and Wait for Fresh Radar** — stage the maneuver, re-run on fresh data, burn only if risk persists. This saves fuel, protects the mission life, and still respects the upload deadline."

---

## SLIDE 4 — LIMITS & DISCLOSURE (Presenter 4, ~30 s)

> "Honest limits: we assume Gaussian uncertainty and that fresh radar shrinks the bubble as expected. We don't model thruster error or second-order perturbations. It's decision-support — final authority stays with the supervisor. Built in plain HTML/CSS/JavaScript, AI-assisted with full disclosure, public GitHub with continuous commits."

---

## CLOSING (Presenter 5, ~15 s)

> "Sharp orbital reasoning beats flashy code. **Meghna-Sat 1 Close-Approach Monitor** — clear decisions under pressure. Thank you — we're ready for your questions."

---

## JUDGE Q&A PREP (likely questions)

**Q: Why is 420 m miss distance not automatically safe?**
> "Because the uncertainty is ±650 m — wider than the miss distance itself. The predicted paths overlap, so a collision is statistically plausible even though the 'best guess' says 420 m apart."

**Q: Why not burn immediately? Pc is above threshold!**
> "Because burning isn't free — it costs ~2 months of mission life from 18% fuel, and fresh radar arrives 9 hours before the upload deadline. NASA's own practice is to watch whether fresh passes shrink uncertainty before committing the burn. We prep, wait, and re-decide with better data — while keeping the deadline in view."

**Q: What if the fresh radar doesn't shrink uncertainty?**
> "The tool handles that: if after the radar pass Pc stays ≥ 10⁻⁴ and overlap persists, it escalates to Immediate Avoidance Burn before the 14-hour upload window closes. That's stated in the next-checks and in our limits."

**Q: How is this different from a calculator?**
> "It's a decision-support readout: it applies a three-test logic chain (overlap → threshold → timing), returns one of three operational actions with exact next checks, and states its assumptions and limits — so a junior operator can defend the decision to a supervisor."

**Q: How did you use AI?**
> "AI helped draft the code structure and pseudocode. The team verified every threshold against the Starter Pack, approved the logic, and owns the final recommendation — full disclosure is in the README and project sheet."

**Q: What's one thing you'd add with more time?**
> "Live conjunction-data ingestion via API, a fuel-vs-risk trade-off curve, and a multi-object conjunction mode for simultaneous alerts."

**Q: Why Track A over Track B?**
> "A working prototype lets us demonstrate the actual decision logic live and let judges change inputs to test our reasoning — the GitHub commit history also proves real progress, not a last-minute build."
