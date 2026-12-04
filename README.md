# Undervisited Radar — calibrated breakout forecaster

[![make.fun bounty](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/vivivexa/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/vivivexa/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Given a snapshot of games that are still under-visited (fewer than 25,000
visits), predict which ones will break out past 100,000 visits in the next 30
days — and, just as importantly, how many names to put on the list. On a
quiet week a short list scores best; on a week with no breakouts at all, only
an empty list passes.

## How it works

1. **Features (50 per game).** Robust trend estimates from the 14-day daily
   series (Theil–Sen slope, OLS slope excluding the peak day, recent-window
   slopes), decaying-growth projections over 7/10/21-day horizons divided by
   the visits still needed to reach 100k, spike diagnostics that separate
   one-day spikes from sustained step-ups (peak ratio, isolated-spike flag,
   post-peak slope), launch diagnostics (active days, first-day level,
   last/first ratio, fading-launch flag), staying-power proxies (favorites
   share, session length), and the week's platform drift — the median
   log-slope of established games — with drift interactions.
2. **Calibrated probability model.** The average of gradient-boosted trees
   and a small MLP, Platt-calibrated, fitted offline on the 12 labelled
   public snapshots plus synthetic snapshots generated from the same
   week-kind structure. Model parameters are embedded in `main.py` as data
   constants; inference is pure Python.
3. **List-length policy.** Candidates are ranked by probability, then the
   list length L ∈ 0..10 is chosen to maximise expected points under the
   DCG-style scoring rule. The expectation integrates over pick outcomes
   (subset enumeration) and the total breakout count (Poisson-binomial over
   the remaining candidates), with a week-kind posterior — quiet / normal /
   viral / empty — inferred from platform drift and the known breakout-count
   ranges per kind. Empty weeks therefore return an empty list; viral weeks
   return ten names.

## Validation

- Leave-one-snapshot-out on the 12 public practice snapshots: **61/69
  points** (mean AUC 0.931), vs 24/69 for the best simple baseline
  (decaying-growth projection ranking).
- Held-out synthetic snapshots (40): **194/230 points** vs 134/230 for the
  projection baseline.
- Final model on the public set: ex1 exact (`["g114"]`), practice 59/69,
  empty weeks all return `[]`.
- Runtime ≈ 0.1 s per case; output byte-identical across repeated runs.

## Run it

`main.py` is standard-library only. It reads every `*.in` snapshot from
`MAKEFUN_INPUT_DIR` (default `/input`) and writes `<name>.out` containing
`{"ranked": [...]}` to `MAKEFUN_OUTPUT_DIR` (default `/output`).

## License

MIT — see [LICENSE](LICENSE).
