# Tiny Checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mannn7/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mannn7/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine (English draughts, OpenSpiel dialect) in 4 KB of Python,
written from scratch for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## How it works

- 32-square board, move generation straight from the rules: compulsory
  captures, full multi-jump chains, crowning ends the move, kings move one
  square in all four diagonal directions.
- Search: alpha-beta with iterative deepening and a **fixed node budget of
  30,000 nodes per move** (never a clock), quiescence through every forced
  capture, transposition table, killer moves and a history heuristic,
  late-move reduction (reduce 1 ply) and futility pruning (margin 150).
- Evaluation: material (man 100, king 160), piece-square tables for men
  (advance, guard the back rank) and kings (centralise), plus an endgame
  term that makes the side ahead in material more ahead as pieces leave.
- Fully deterministic: every move is a pure function of the position, the
  game history and `MAKEFUN_TRIAL_SEED`. No wall clock, no unseeded
  randomness; all tie-breaks are sorted explicitly.
- Protocol: HTTP JSON to `$MAKEFUN_ENV_URL` (`POST /game`, `/move`,
  `/resign`). Python 3.13 standard library only; `main.py` reads no other
  file.

## Results

- `main.py` is 3,896 bytes (limit 4,096); the whole repo is under 8,192 bytes.
- Local grade-local: mean Elo **1,280** (6 trials finished; the 7th trial
  was cut short by a runtime restart), 0 timeouts, 0 crashes.

## License

MIT — see `LICENSE`.
