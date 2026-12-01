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

Local grading (kit `grade-local`, 24-game adaptive ladder): Elo 1150
(6 wins / 13 draws / 5 losses), well above the 627 Elo baseline engine.
The entrypoint is packed from `source.py` with the kit's
`makefun compress` (LZMA); `source.py` is the readable source.
