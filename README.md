# nfl-factor-lab

Which pre-game factors, if any, beat the NFL closing line out of sample?

This repo mines factor combinations across every NFL game since 1999, checks the survivors
against a luck test and held-out seasons, explains them with interpretable models, and
sizes stakes with an optimizer. The closing line is the benchmark throughout.

> Research software, not betting advice. A positive backtest can disappear through the
> bookmaker's margin, limits, line movement, selection bias or a regime change.

## Status

Scaffold only. See [`ROADMAP.md`](ROADMAP.md) for the plan and
[`docs/data-contract.md`](docs/data-contract.md) for the data that has been verified.

## Method

Three layers, each with its own tool:

1. **Which picks were best.** Every side of every historical game is a pick with an outcome
   and a profit at the closing price: about 15,000 spread picks and 15,000 total picks.
2. **Which variables explain them.** Exhaustive 1-, 2- and 3-factor rules, then L1 logistic
   regression, a shallow decision tree, and LightGBM with SHAP.
3. **What to bet this week.** A convex optimizer (fractional Kelly) over the model's
   probabilities and the book's prices, with budget and exposure constraints.

### Why "rules that never lost" are not the filter

A 10–0 record happens by chance once in 1,024 tries. Sixty variables cut into four ranges
give roughly 28,000 two-condition rules per market and about two million three-condition
rules, so dozens of "perfect" rules appear even when there is nothing to find. A rule
counts here only if it:

- has a minimum sample,
- beats the permutation null (the best rule found when outcomes are shuffled),
- keeps winning in seasons it never saw, and
- beats the closing line net of vig.

At −110 a bet needs 52.4% to break even. Showing that a rule truly wins 55% takes about
1,500 bets, so only broad rules can be proven on spreads and totals.

### Season blocks

| Block | Seasons | Use |
|---|---|---|
| Discover | 1999–2018 | Rule search and model fitting |
| Validate | 2019–2023 | Rule and model selection |
| Final exam | 2024–2026 | Opened once, after everything is frozen |

## Data

- **nflverse** schedules (closing spread, total, moneylines, weather, rest, quarterbacks,
  coaches, referees) and play-by-play.
- **ESPN API** for current-week information only.
- **Kalshi public API** for exchange prices.

Downloaded data is not committed.

## How to run

```bash
uv sync
uv run pytest
```

## License

Apache 2.0
