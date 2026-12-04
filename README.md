# tiny-draughts-pvs

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mrheed/tiny-draughts-pvs/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mrheed/tiny-draughts-pvs/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in under 4 KB of standard-library Python.

- 32-bit bitboards, bit-parallel move generation and capture detection
- PVS alpha-beta with iterative deepening, a transposition table, killer and history ordering,
  late-move reductions, single-reply extensions and forced-capture quiescence
- a mop-up term in won endgames draws the stronger side's kings to the weaker side's pieces
- the 40-ply no-capture draw rule is modelled in the search, and the evaluation fades
  towards a draw as the no-capture count rises
- a two-phase piece-square evaluation (men and kings, middlegame and endgame) fitted by
  logistic regression on self-play game results, packed as integers into the file
- a deterministic 10M-node bank for the whole trial (no clock in the search), so a replay
  plays the same moves

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
