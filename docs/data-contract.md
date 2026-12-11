# Data contract

What each source provides, what was verified, and the rules every table must follow.

## The as-of rule

Every feature in a row must be knowable before that game's kickoff. Rolling statistics use
games strictly earlier than the row's game. The closing line is allowed as a feature and as
the benchmark; the final score, the game's own play-by-play and anything published after
kickoff are not.

## Sources

### nflverse schedules (`nflverse/nfldata`, `data/games.csv`)

Backbone of the project. Verified on 2026-12-10:

| Check | Result |
|---|---|
| Rows | 7,548 (seasons 1999–2026) |
| Games with a final result | 7,469 |
| Closing spread and total | Present on every completed game |
| Moneylines, spread prices, total prices | Present from 2006 (933 of 1,335 games in 2005–2009, essentially complete from 2010) |
| Temperature and wind | About 75% of games (missing for indoor games) |
| Quarterbacks, coaches | Present on every completed game |
| Referee | Present except for part of the current season |

Column semantics that matter:

- `result` is home score minus away score.
- `spread_line` is the closing spread as the expected home margin: positive means the home
  team was favored. The home team covers when `result > spread_line`.
- `total_line` is the closing total; `total` is the points scored.
- `away_rest` and `home_rest` are days since each team's previous game.

First sanity check: against the closing spread, home teams went 3,559–3,708–202, a 48.97%
cover rate excluding pushes. Blindly betting away teams wins 51.03%, below the 52.4% needed
at −110.

### nflverse play-by-play

Used for rolling team strength (EPA per play on offense and defense, success rate, pace).
Not yet verified in this repo.

### ESPN API

Undocumented and subject to change, so it is not used for history. Use it for current-week
information: injuries, depth charts, the live scoreboard.

### Kalshi public API

Live game, spread-ladder and total-ladder markets for NFL (`KXNFLGAME`, `KXNFLSPREAD`,
`KXNFLTOTAL`) were read on 2026-12-10. The midpoint is close to vig-free. Historical
candles have been verified for other series in a sibling project (2026-11-26); re-verify
for the NFL series before relying on them.

## Not available for free

Historical prices for player props, halves, quarters and team totals. These markets can
only be tested forward, from stored prices, unless paid odds history is bought.
