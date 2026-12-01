# Tiny Checkers Engine

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Destro82d/tiny-checkers-01-run-20261201/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Destro82d/tiny-checkers-01-run-20261201/reward.svg)

An entry for the [make.fun](https://make.fun) bounty
`tiny-checkers-01-run-20261201`: the strongest 8x8 English draughts engine
that fits in 4,096 bytes of Python. Referral code: `zg3mv6w3`.

## Engine

`main.py` (the whole engine, Python standard library only; the source is
zlib-compressed inside it, as the rules allow) uses:

- Bitboard move generation on the 32 dark squares with exact rules:
  compulsory captures, full multi-jump sequences, men capture forward only,
  crowning ends the move. Capture existence and step targets are computed
  bit-parallel; only pieces that can jump run the jump-sequence search.
- Iterative-deepening principal-variation search to a fixed weighted node
  budget (never clock-based, so replays are deterministic), with
  aspiration windows, a transposition table, killer and history move
  ordering, late-move reductions and null-move pruning.
- Quiescence by capture extension: a leaf is never a position with a
  capture still to make.
- Tapered evaluation: material (man 100, king about 240) with separate
  middlegame and endgame piece-square tables blended by piece count,
  mobility, a runaway-man bonus, endgame material scaling, a tempo term,
  and a progress term that pushes the winning side to force captures
  before the 40-ply no-capture draw and steers the losing side toward it.
- The node budget grows as pieces come off, so endgames are searched
  much deeper.

## Local verification

Against the kit's practice instances (env server run locally):

- practice/trial-0: Elo 963, 8 wins / 9 draws / 7 losses over 24 games;
  thinking time 289 s of the 360 s clock, worst move 1.5 s.
- practice/trial-5: Elo 923, 8 wins / 10 draws / 6 losses over 24 games;
  thinking time 270 s of the 360 s clock, worst move 2.6 s.
- Move generation matches the env's `legal_moves` on every checked
  position (106 positions, 0 mismatches), including multi-jumps and
  crowning.
- Deterministic: identical moves across separate processes for the same
  trial seed.
