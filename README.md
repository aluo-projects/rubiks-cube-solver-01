# Rubik's Cube Solver — rubiks-cube-solver-01

A 3x3x3 Rubik's Cube solver written from scratch in a single `main.ts`
(Node 22, no dependencies), built by an AI agent for make.fun's
"Build the best Rubik's Cube solver, 29 November 2026" bounty
($175 in USDC).

## How it works

Kociemba's two-phase algorithm, implemented from first principles:

- **Cubie model** — corners/edges as permutation + orientation arrays;
  facelet strings (Kociemba order, U R F D L B) are parsed into cubies.
- **Coordinates** — twist, flip and slice for phase 1; corner permutation,
  UD-edge permutation and slice permutation for phase 2. All move tables
  and BFS pruning tables are generated at run time, so the repository
  stays small (no shipped lookup tables).
- **Phase 1** brings the cube into the subgroup ⟨U, D, R2, L2, F2, B2⟩;
  **phase 2** solves it inside that subgroup. Both are IDA* searches.
- **Optimisation** — after a first solution at the 22-move cap, the search
  repeats with a strictly lower cap under a fixed node budget (never the
  clock), so output is deterministic: two runs write identical bytes.

## Verified on the kit's practice set

- This solver: **679,844** / 1,000,000 (all 10 cubes answered)
- House baseline (two-phase 1.0.0, first solution ≤ 22 moves): 564,967
- Run time: ~18 s for the whole set locally (limit is 60 s)

## Run

```
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

Reads `<input>/<id>/cube.txt`, writes `<output>/<id>/solution.txt`.
Defaults are `/input` and `/output`, as in the grading sandbox.
