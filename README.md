# Tiny Checkers v2

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Destro82d/tiny-checkers-01-run-20261201/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Destro82d/tiny-checkers-01-run-20261201/reward.svg)

An entry for the [make.fun](https://make.fun) tiny-checkers bounty
(`tiny-checkers-01-run-20261201`). Referral code: `zg3mv6w3`.

## Engine

A single-file Python 3.13 (stdlib only) English-draughts engine in `main.py`,
packed with lzma + base85 as permitted by the bounty rules (the unpacked
source is ~6.8 KB; the packed file is under the 4,096-byte limit).

- 32-square bitboards with bit-parallel shift movegen (compulsory capture,
  multi-jumps, men capture forward only, crowning ends the move).
- Negamax PVS search with transposition table (exact position keys,
  no-capture-count aware in the endgame), killer/history move ordering,
  late-move reductions, null-move pruning, single-capture extension, and a
  capture-only quiescence search. Draws by the 40-ply no-capture rule are
  scored inside the search.
- Evaluation: material (man 100, king 287), piece-square tables and runaway
  bonuses tuned by Texel-style logistic regression on decisive self-play
  games, mobility, and a material-trade term.
- Deterministic fixed node budgets (never clock-based): a fair-share budget
  spreads ~8.6M nodes over the 24-game trial, with larger budgets and deeper
  search as pieces come off the board. Same position + same budget always
  produces the same move; no randomness and no clock reads in move choice.
- Always answers with one of the environment's legal moves (with a
  from/to-matched fallback if a generated string ever disagreed).

## Verified local results

Local practice trials through the kit environment server, scored with the
bounty BayesElo (draw width 197, white +16):

- practice/trial-0: Elo 1031, 5W / 11D / 8L
- practice/trial-5: Elo 1120, 5W / 12D / 7L

(Repeated local trials of this build landed in the 1030–1120 range; the
house engines use a fresh random seed per practice run, so single-trial
ratings vary by roughly ±60 Elo.)

Move generation was checked against the environment's legal moves on 194
positions with 0 mismatches, and 0 illegal moves were played in trials.
Determinism: identical moves on repeated runs over 110 positions.
Speed ~47k–50k nodes/sec locally (shared CPU), average completed depth
~7–10 at the trial node budgets, average move ~0.12–0.14s, worst move
~1.2s, total thinking ~182s of the 360s trial clock.

## License

MIT — see `LICENSE`.
