# nfl-factor-lab

## Goal
Find out which pre-game factors, if any, beat the NFL closing line out of sample, and turn
the survivors into a weekly pick sheet with stake sizing. Research first: paper picks until
the gates in `ROADMAP.md` pass.

## Stack
- Python 3.11+, uv (build/dep management), ruff (lint + format, pre-commit), pytest
- Data: nflverse (schedules with closing lines, play-by-play). ESPN API only for
  current-week information. Kalshi public API for exchange prices.
- Models (added as each phase starts): scikit-learn (L1 logistic regression, shallow trees),
  LightGBM + SHAP, cvxpy (stake sizing)

## Current milestone
v0.1 — data contract, leakage-free feature table, market baseline

## Method rules
Do not relax any of these without a `type:decision` issue.

- The KPI is CLV and ROI net of vig against the closing line. Win rate alone is never
  reported as evidence.
- Every feature is computed as of kickoff. Nothing from the game itself or later may enter
  a row. A leakage test in `tests/` enforces this.
- Season blocks: discover on 1999–2018, validate on 2019–2023, final exam on 2024–2026.
  The final exam is opened once, after the rules are frozen. Record the date it was opened
  in `docs/experiments/`.
- A perfect or near-perfect record on a small sample is treated as luck. A rule needs a
  minimum sample and must beat the permutation null (the best rule found when outcomes are
  shuffled).
- SHAP values and tree splits are only interpreted for models that beat the market baseline
  out of sample.
- The optimizer only runs on probabilities from a validated model, shrunk toward the market
  probability. "No bet" is a valid output.
- Exchanges (Kalshi, Polymarket): the midpoint is close to vig-free, so do not de-vig it
  like a sportsbook price. Net the quadratic fee (`rate * p * (1 - p)`) in every ROI.

## Local rules
- Conventional Commits (feat:, fix:, docs:, refactor:, chore:, test:)
- No `Co-Authored-By` in commits — sole author is Daniel
- Use `uv` not pip; `uv add <pkg>` to add deps
- Pre-commit hooks (ruff) run on every commit
- Push needs Daniel's OK
- README/docs in English; conversation can be Spanish
- Downloaded data (`data/`, `*.parquet`, caches) is gitignored. Never commit it.
- Notebook policy: not decided yet. Ask Daniel before committing any notebook or notebook
  outputs.
- This is research, not betting advice. Keep that disclaimer in the README.
- iCloud breaks venvs under `~/Desktop`: `.venv` is a symlink to `.venv.nosync/`. If a
  phantom `ModuleNotFoundError` appears, run with `PYTHONPATH=src`.

## How to run
```bash
uv sync
uv run pytest
```

## Where things live
- Source: `src/nfl_factor_lab/`
- Tests: `tests/`
- Data contract: `docs/data-contract.md`
- Experiments log: `docs/experiments/`
- Roadmap: `ROADMAP.md`
