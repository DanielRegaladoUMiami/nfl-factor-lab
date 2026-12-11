# Roadmap — nfl-factor-lab

Issues are the source of truth for the plan; this file is the summary. Effort figures are
rough estimates.

## Current milestone: v0.1 — Data and market baseline (~23 h)
- [x] Repo scaffold
- [ ] Data contract reviewed (`docs/data-contract.md`)
- [ ] Ingest nflverse schedules and play-by-play into local parquet
- [ ] Leakage-free feature table: one row per team-game, everything as of kickoff
- [ ] Market baseline by season (ATS, totals, moneyline vs the closing line) with sanity
      checks

## Next up

### v0.2 — Combination engine and luck test (~20 h)
- All 1-, 2- and 3-factor rules with a minimum sample
- Permutation null: how good does the best rule look when outcomes are shuffled?
- Discover on 1999–2018, validate on 2019–2023
- Ends in **GO/NO-GO #1**

### v0.3 — Interpretable models (~12 h)
- L1 logistic regression and a shallow decision tree (leaves of 200+ games)
- LightGBM with walk-forward validation by season
- SHAP and SHAP interaction values, only for models that beat the market baseline

### v0.4 — Prices for markets without free history (runs in parallel from v0.1)
- Player props, halves, quarters and team totals have no free historical prices
- Start storing Kalshi prices; decide later whether paid odds history is worth it

### v0.5 — Forward test
- Frozen rules, paper picks logged with timestamp and price
- CLV ledger

### v0.6 — Stake optimizer (~10–12 h)
- cvxpy, fractional Kelly, constraints on budget, legs and exposure per game
- Second mode: minimum expected cost for a target payout
- Only switched on after the model layer passes validation

## Gates
- **GO/NO-GO #1** (after v0.2): does any rule survive validation and the permutation null?
  If none does, the answer for main markets is "priced in" and the work moves to v0.4.
- **GO/NO-GO #2** (before any real money): final exam (2024–2026) passed, and mean CLV
  above zero on 100+ paper picks.

## Done
- 2026-12-10: repo created; nflverse schedule coverage verified (see data contract)
