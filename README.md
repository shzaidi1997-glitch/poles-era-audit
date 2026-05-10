# The Poles Era: A Process-Based Audit of Bears Drafting, 2022-2026

A companion to my [Bears Draft Audit, 2000-2020](https://github.com/shzaidi1997-glitch/bears-draft-analysis). Where that project measured *outcomes* across two decades, this one focuses on *process* — the expected value of every Poles-era trade and draft pick at the moment it was made, using the same modern value curve.

**Why process, not outcomes:** Career value takes 4-5 NFL seasons to accumulate meaningfully. The 2024 class has played one year, the 2025 class has played zero, and the 2026 class hasn't played a snap. We can't measure whether Caleb Williams, Colston Loveland, or Luther Burden "panned out" yet. We *can* evaluate whether the picks and trades were defensible at the moment they were made — and that's the question front offices actually use to assess themselves in real time.

## Three Findings

1. **The 2023 Carolina trade was worth +27.8 expected value to the Bears at the moment Poles made it.** The conventional narrative — "Poles got lucky when Carolina collapsed and the pick became #1 overall" — understates what actually happened. The Carolina collapse added another +4.4 to the realized value, but the trade was already one of the most lopsided deals in modern NFL history before any of Carolina's bad luck. Poles essentially arbitraged the gap between the Jimmy Johnson chart (which Carolina paid the price of) and modern draft value.

2. **Poles has reallocated draft capital toward the franchise's historical pain points.** Compared to the 2000-2020 Bears, the Poles era has invested significantly more capital at TE (+5.1 percentage points), OL (+5.6pp), WR (+3.6pp), and QB (+3.5pp), and less at LB (-10.6pp), RB (-6.0pp), and DL (-6.0pp). The historical Bears wasted premium picks on the wrong positions; Poles has shifted toward where the franchise needed help.

3. **The 2025-2026 drafts look like a different GM than the 2022-2024 drafts.** TE allocation went from 0% in the rebuild years to 27% in the contender years. QB went from 15% (one #1 overall pick) to 0%. The contender-era drafts are clearly a deliberate building of Ben Johnson's scheme around an established franchise QB — different job than the foundational rebuild that preceded it.

## Part 1: The Carolina Trade, Quantified

In March 2023, Poles traded the #1 overall pick to Carolina. The trade was finalized over three drafts.

**Bears sent:** 2023 #1 overall.

**Bears received:** DJ Moore, 2023 #9, 2023 #61, 2024 first-round pick (became #1 overall after Carolina's collapse — Caleb Williams), 2025 second-round pick (became #39 — Luther Burden III).

![Carolina Trade](carolina_trade.png)

Two views: what Poles could foresee at trade time (using projected slots based on Vegas win totals), and what actually happened.

| | Process (March 2023) | Outcome (realized) |
|---|---|---|
| Bears sent | 13.9 | 13.9 |
| Bears received | 41.7 | 46.2 |
| **Net for Bears** | **+27.8** | **+32.3** |

The +27.8 process number is the one that should weigh in evaluating Poles as a GM — it represents what was foreseeable at trade time. The realized +32.3 includes the unexpected upside from Carolina's 2-15 collapse, which moved the 2024 pick from a projected ~#15 to #1 overall.

**Methodological note on DJ Moore valuation:** Moore is valued at pick-#20 equivalent (~9.5 expected value) based on his contract and production at trade time. Even at zero, the process net is +18.3 — still one of the most lopsided trades in modern NFL history.

## Part 2: Allocation vs Historical Bears Patterns

The historical Bears (per [my Project 1 analysis](https://github.com/shzaidi1997-glitch/bears-draft-analysis)) underperformed expected pick value at QB, WR, and high-round DL while overperforming at LB and DB. Has Poles allocated capital toward the historical weaknesses?

![Poles vs Historical](poles_vs_historical.png)

Yes, sharply. The biggest shifts:

- **OL +5.6pp, TE +5.1pp, WR +3.6pp, QB +3.5pp** — every offensive position group got more capital
- **LB -10.6pp, RB -6.0pp, DL -6.0pp** — historical strengths and historically-disappointing-DL got de-prioritized

The pattern is consistent with a GM who has done the historical analysis on his own franchise and is consciously addressing what's broken.

## Part 3: Rebuild Years vs Contender Years

The Poles era is really two distinct periods: rebuild (2022-2024, when Chicago went 15-36) and contender (2025-2026, with Ben Johnson as HC and an 11-6 NFC North title in his first year). Drafting for each is a different job.

![Rebuild vs Contender](rebuild_vs_contender.png)

| Position | Rebuild % | Contender % | Shift |
|---|---|---|---|
| TE | 0.0% | 27.4% | +27.4 |
| QB | 15.3% | 0.0% | -15.3 |
| DL | 14.2% | 9.5% | -4.7 |
| WR | 18.9% | 16.7% | -2.2 |
| LB | 1.6% | 5.1% | +3.5 |
| OL | 21.4% | 18.9% | -2.5 |
| DB | 22.1% | 20.6% | -1.5 |

The TE shift is the headline — Loveland (#10 in 2025) and Roush (#69 in 2026) reflect Ben Johnson's tight-end-heavy scheme, the same one that made Sam LaPorta an All-Pro in Detroit. Poles selected Loveland with Johnson's offense in mind and Roush specifically to enable 13-personnel sets (three tight ends), per his post-draft comments.

Total expected value dropped from 90.7 (3 rebuild drafts, 26 picks, earliest pick #1) to 56.2 (2 contender drafts, 15 picks, earliest pick #10). Winning costs draft capital; this is the cost of having won the NFC North in year one under Johnson.

## Open Questions and Tensions

- **The 2026 EDGE non-investment.** Every major outlet listed EDGE as a top-3 Bears need entering the 2026 draft. Poles spent his first-round pick on a safety (Dillon Thieneman) instead, and his only DL pick was Jordan van den Berg at #213. Either Poles trusts the existing edge group plus FA depth, or his draft board valued the available DL prospects below where they were going off the board. Worth watching whether this becomes a tension in 2026.
- **Caleb Williams vs Jayden Daniels (2024 #1).** Our chart can't speak to "right pick vs alternative" at the same slot. The honest analytical answer is we won't know for 3-4 more seasons.
- **DJ Moore was traded after this analysis was built (to Buffalo).** The valuation in Part 1 reflects his role at the time of the Carolina trade.

## Methodology

Same value curve as [Project 1](https://github.com/shzaidi1997-glitch/bears-draft-analysis): exponential decay `value = 13.30 · exp(-0.0219 · pick) + 0.90` fit to 21 years of league-wide career outcomes.

Trade values use the chart's expected career value at the relevant pick numbers. Expected slots for future picks at trade time were estimated using contemporaneous Vegas win totals; realized slots reflect actual draft order.

## Repository Contents

- `poles_era_audit.ipynb` — full analysis notebook (self-contained: re-pulls the historical data and refits the value curve)
- `carolina_trade.png`, `poles_vs_historical.png`, `rebuild_vs_contender.png` — output charts

## Author

S. Z. — built as a portfolio project for football analytics roles. Companion to [bears-draft-analysis](https://github.com/shzaidi1997-glitch/bears-draft-analysis).
