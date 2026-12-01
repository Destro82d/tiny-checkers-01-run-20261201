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
  aspiration windows, a transposition table keyed on the board, side to
  move and the no-capture draw counter once it nears the 40-ply draw
  threshold, ply-normalized mate scores, killer and history move
  ordering, late-move reductions and null-move pruning.
- Quiescence by capture extension: a leaf is never a position with a
  capture still to make.
- Tapered evaluation: material (man 100, king about 240) with separate
  middlegame and endgame piece-square tables blended by piece count via
  per-piece-count numerator tables (32 table lookups per evaluation
  instead of 64, with identical results), mobility, a runaway-man bonus,
  endgame material scaling, a tempo term, and a progress term that pushes
  the winning side to force captures before the 40-ply no-capture draw
  and steers the losing side toward it.
- The node budget grows as pieces come off, so endgames are searched
  much deeper. Positions are resigned only when the search score is
  hopeless, so drawable endgames are played out.

## Local verification

Against the kit's practice instances (env server run locally), with the
kit scorer's Elo:

- practice/trial-0: Elo 905, 5 wins / 12 draws / 7 losses over 24 games;
  thinking time 221 s of the 360 s clock, worst move 1.7 s.
- practice/trial-5: Elo 869, 5 wins / 12 draws / 7 losses over 24 games;
  thinking time 174 s of the 360 s clock, worst move 1.5 s.
- practice/trial-1: Elo 834, 5 wins / 11 draws / 8 losses over 24 games;
  thinking time 247 s of the 360 s clock, worst move 1.7 s.
- The previous version scored Elo 763 / 889 / 843 on the same three
  practice instances in the same session, and 780 on the server.
- Move generation matches the env's `legal_moves` on every checked
  position, including multi-jumps and crowning.
- Evaluation is byte-identical to the previous version's evaluation on
  sampled positions; only the table layout changed.
- Deterministic: identical moves across separate processes for the same
  trial seed.
