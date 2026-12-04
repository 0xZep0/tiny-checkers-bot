# tiny-checkers-bot

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/0xZep0/tiny-checkers-bot/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/0xZep0/tiny-checkers-bot/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

v7: a checkers engine in 3,852 bytes of packed Python (stdlib only) — 64-square bitboards with bit-parallel move generation and DFS multi-jumps, principal variation search with a transposition table, late move reductions, capture quiescence, single-move extensions and path-repetition contempt. Evaluation is a 96-feature MLP trained by two rounds of self-play expert iteration (24 hidden units, 4-bit quantized with incremental dual accumulators; 7 zero-output units pruned losslessly to 17 active units). Deterministic fixed node budgets scaled by opponent rating and piece count, with a trial-wide node-cap taper.

## Run it

```sh
MAKEFUN_ENV_URL=http://store:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=97vd661v&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
