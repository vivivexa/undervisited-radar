# Undervisited Radar — which quiet games are about to break out?

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/vivivexa/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/vivivexa/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Every snapshot lists games still under 25,000 visits. A few of them will
cross 100,000 visits within 30 days; most will not. This entry scores each
eligible game with a calibrated breakout probability, sorts by that score,
and then decides — separately for every snapshot — how long the shortlist
should be, including the option of submitting an empty list in a week when
nothing looks likely to break out.

## How it works

**Features (50 per game).** From the 14-day daily-visits series the entry
derives robust trend estimates (Theil–Sen slope, OLS slope with the peak day
removed, slopes over the last 4/5/7 days), momentum (last-3-days average vs
the four days before), a robust current level, and decayed-growth
projections of the next 30 days at three decay horizons, each divided by the
visits still needed to reach 100k. Spike shape matters: an isolated one-day
spike is discounted, while a sustained step-up is not. Engagement signals
(favorites share, average session length, a combined staying-power term),
launch behaviour for very new games, and head-start visits round out the
vector. One snapshot-level feature — the platform drift, the median log-slope
of established games (≥25,000 visits) — captures whether the whole platform
is having a hot or a cold week, and several interaction terms let the model
use it.

**Probability model.** A gradient-boosted tree ensemble and a small
single-hidden-layer MLP (50 → 24 → 1) are averaged, then recalibrated with a
Platt scaling. Both were fitted offline on public practice snapshots plus
synthetic snapshots from a calibrated generative model; the fitted
parameters ship as constants in `main.py`.

**List-length policy.** Ranking well is only half the game: the score is a
discounted gain normalized by list length, so padding the list with weak
picks dilutes a good week and a non-empty list scores zero in an empty week.
The entry therefore picks the length L ∈ 0..10 that maximizes expected
points under the exact scoring rule. It enumerates every subset of the top-L
picks, combines it with a Poisson-binomial distribution over the remaining
candidates, and reweights the total-breakout distribution by a posterior
over week kinds (viral / normal / quiet / nothing) inferred from the
platform drift. Ties go to the shorter list.

## Validation

- Leave-one-snapshot-out on the 12 public practice snapshots (model refit
  without the tested snapshot): **61/69 points**, mean AUC 0.931.
- Held-out synthetic snapshots (40): **194/230 points**, against 134/230 for
  the strongest simple projection baseline.
- Final entry on the public practice set: **59/69 points**; the example case
  returns exactly `["g114"]`.
- Runtime ≈ 0.1 s per case; output is fully deterministic (repeated runs
  are byte-identical).

## Running it

```
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

Each `*.in` file in the input directory is a JSON snapshot
(`{"games": [...]}`); for each one the entry writes `<stem>.out` containing
`{"ranked": [...]}` with at most 10 eligible game ids. Python 3.13 standard
library only — no network, no randomness, no clock reads. Missing or
malformed fields are handled defensively instead of crashing the case.

## License

MIT — see [LICENSE](LICENSE).
