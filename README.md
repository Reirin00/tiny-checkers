# Tiny Checkers Engine

A checkers engine in a single `main.py` (4,045 bytes), written for the
make.fun "strongest checkers engine in 4 KB of Python" bounty.

## What it is

`main.py` is a small unpacker: it decompresses an lzma payload (base85,
`FORMAT_ALONE`) and executes it. The payload is a complete English
draughts engine plus the env-protocol driver. Standard library only;
it reads nothing but the `MAKEFUN_ENV_URL` environment variable.

## How it plays

- Bitboard move generation for the exact house variant: men step and
  capture forward only, kings move one square in any diagonal (no
  flying kings), captures are compulsory but any capture may be chosen
  (no majority rule), multi-jumps continue with the same piece, jumped
  pieces are removed immediately, and crowning ends the move.
- Negamax search with alpha-beta pruning, principal-variation search,
  late-move reductions, a crowning-move extension, capture quiescence,
  killer moves, and a persistent transposition table keyed by a Zobrist
  hash that also mixes in the quiet-ply count (so the 40-ply no-capture
  draw is valued correctly).
- Evaluation: material (man 100, king 130) plus piece-square tables for
  advancement, centre and home-rank squares, and a trade bonus that
  rewards exchanges when ahead.
- Fully deterministic: search is sized by a fixed node budget that
  depends only on the game ply and the number of pieces left (never on
  the clock), roughly 2,000–15,000 nodes per move with a per-game pool,
  so replays reproduce identical moves.

## Running

The grader supplies `MAKEFUN_ENV_URL`; the program then plays games
until the env reports the trial is done:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3 main.py
```
