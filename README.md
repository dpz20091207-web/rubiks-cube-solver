# Rubik's Cube Solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/dpz20091207-web/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver for [make.fun](https://make.fun)'s "Build the best Rubik's Cube solver, 29 November 2026" bounty.

## What it does

`main.ts` (Node 22, standard library only) reads each scrambled cube from `/input/<id>/cube.txt` (a 54-letter Kociemba facelet string) and writes a solving move string to `/output/<id>/solution.txt`.

It implements Herbert Kociemba's two-phase algorithm from scratch: phase 1 brings the cube into the subgroup where all edges and corners are oriented and the middle-layer edges sit in the middle layer, then phase 2 solves inside that subgroup. Unlike a first-solution solver, it keeps searching for the **shortest** solution within a fixed node budget (deterministic: the budget is counted in search nodes, never the wall clock, so two runs write identical bytes).

## Practice score

On the kit's practice set it scores **670,078 / 1,000,000** (average solution ≈ 19.3 moves), above the house baseline's 564,967.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
