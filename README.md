# Tiny Checkers 4K

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/radjahidayah-arch/tiny-checkers-4k-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/radjahidayah-arch/tiny-checkers-4k-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A deterministic English draughts engine for the make.fun 4 KB Python bounty.
It uses padded bitboards, iterative deepening, principal variation search,
capture extensions, a transposition table, history ordering and late move
reductions. Evaluation balances material, promotion, centre control, mobility,
back-rank defence and endgame pursuit. A deterministic node bank distributes
search across the trial's 24 games. The engine never reads a clock or calls a
model.

## Run

Python 3.13 and its standard library are sufficient. Point the engine at the
competition's checkers environment:

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 -P -s main.py
```

`main.py` contains the complete engine, packed with the official
`makefun compress` command. It imports no other repository file. The readable
build source accompanies the submitted agent transcripts through the kit's
compression record. MIT licensed.
