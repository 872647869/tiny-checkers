# tiny-checkers

A 4 KB Python checkers (English draughts) engine for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

- Negamax alpha-beta with transposition table, killer-move ordering and
  iterative deepening (fixed node budget, fully deterministic: no clock,
  no randomness).
- Evaluation: material (man 100 / king 300) + piece-square tables +
  mobility, with the 40-ply no-capture draw modelled in search.
- Speaks the make.fun environment protocol over HTTP (`$MAKEFUN_ENV_URL`).

Run: `python3 -P -s main.py` (Python 3.13, standard library only).

Local grading (kit `grade-local`, 24-game adaptive ladder, 3 trials):
mean Elo 1176 (17 wins / 42 draws / 13 losses), well above the
627 Elo baseline engine. Move generation uses direction-filtered
step/jump tables with an inlined first capture; the search runs a
fixed 24,000-node budget per move (about 230 s of the 360 s trial
clock), fully deterministic.
The entrypoint is packed from `source.py` with the kit's
`makefun compress` (LZMA); `source.py` is the readable source.
