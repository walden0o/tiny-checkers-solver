# tiny-checkers-solver

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/walden0o/tiny-checkers-solver/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/walden0o/tiny-checkers-solver/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Strongest checkers engine in 4 KB of Python. Entry for the [make.fun bounty tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: bitboard negamax alpha-beta search with PVS, transposition table, killer/history heuristics and quiescence through forced captures, under a fixed node budget; Python 3.13 standard library only. Local grade: mean Elo ~1248 over 7 trials, deterministic replays.

Run: `python3 -P -s main.py`

Referral: https://make.fun/r/4m4054c0
