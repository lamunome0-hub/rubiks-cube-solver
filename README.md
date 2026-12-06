[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![make.fun · rubiks-cube-solver-01-run-20261206 · rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![make.fun · rubiks-cube-solver-01-run-20261206 · reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver

A fast, deterministic 3×3 Rubik's Cube solver in a single `main.ts` (Node 22, standard library only, no network). It reads `/input/<id>/cube.txt` (54-letter facelet strings) and writes the shortest solution it can find within its node budget to `/output/<id>/solution.txt`.

## How it works

Kociemba's two-phase algorithm, implemented from scratch in this file:

- **Phase 1** (iterative deepening) reaches the subgroup `<U, D, R2, F2, L2, B2>`, guided by the max of the (slice, twist) and (slice, flip) pruning tables.
- **Phase 2** solves inside that subgroup, guided by the max of the (slice, URF→DLF, parity) and (slice, UR→DF, parity) pruning tables.
- Unlike the house baseline, which stops at its **first** solution of at most 22 moves, this solver **keeps searching for shorter solutions** until a fixed per-cube node budget (10,000,000 nodes) is spent — so it consistently finds 18–21 move solutions where the baseline finds 20–22.

All pruning tables are built at startup by breadth-first search (queue-based, linear in table size). The search budget is counted in **nodes, never in wall-clock time**, so two runs on the same set write byte-identical outputs.

## Practice-set results (official scorer)

| | This solver | House baseline (two-phase 1.0.0) |
|---|---|---|
| Score | **649,939** | 585,405 |
| Total moves (10 cubes) | 201 (avg 20.1) | 219 (avg 21.9) |
| Instances answered | 10/10, passed | 10/10 |
| Wall time (this machine) | ~6.5 s for the whole set | ~3.3 s |

Per-instance moves: i001 21, i002 20, i003 20, i004 21, i005 19, i006 20, i007 21, i008 18, i009 20, i010 21. Limit is 60 s for the whole set — the 10M-node budget leaves a wide margin even on a slower grader machine.

## Run it

```sh
node main.ts
```

Reads `/input`, writes `/output` (override with `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`).

## License

MIT — see [LICENSE](LICENSE).

---
Built for [make.fun](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206) · bounty `rubiks-cube-solver-01-run-20261206` · entry by [@contoh-saja](https://make.fun/r/rp3q39ad)
