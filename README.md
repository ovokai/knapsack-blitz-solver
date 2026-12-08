# 0/1 Knapsack Blitz: Fastest Solver Wins

[![Competition](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![Rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/ovokai/knapsack-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![Reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/ovokai/knapsack-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

An exact 0/1 knapsack solver in pure Python 3.13 (standard library only),
built for the
[0/1 Knapsack Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
competition on make.fun. It reads a batch from `/input/<id>.in` and writes
one exact optimal total value per line to `/output/<id>.out`.

## How it works

Every case is guaranteed to meet at least one of four bounds, and the
solver dispatches per case to the fastest exact method for the bound it
meets (n = usable items, i.e. weight ≤ W and value > 0):

- **All items fit** (total usable weight ≤ W): answer is the sum of values.
- **n ≤ 30**: meet in the middle — enumerate both halves, prune the right
  half to non-dominated pairs, binary-search the best complement.
- **n·W ≤ 2,000,000**: Pareto-frontier solver (usually ~2× faster than a
  plain capacity DP), falling back to the capacity DP when the item count
  is huge and the capacity tiny.
- **n·total value ≤ 2,000,000**: DP over values (minimum weight per value).

The DPs use `map(max, ...)` / `map(min, ...)` so the inner loop runs in C
instead of a Python index loop. Input is parsed in bulk
(`map(int, data.split())`), and overweight / zero-value items are filtered
out before any method runs.

## Measured performance (local, Python 3.12)

Four strategies were benchmarked against each other on the public practice
set and on synthetic cases shaped like the hidden tests; the dispatch above
keeps the winner in each regime:

| case | best method | time |
| --- | --- | --- |
| practice set, 20 cases (N 80–120, W 500–800) | Pareto frontier | 0.070 s total (capacity DP: 0.157 s) |
| N=150, W=8000, value ≈ weight+800 | Pareto frontier | 88 ms (capacity DP: 138 ms) |
| N=20,000, W=60 | capacity DP | 122 ms (Pareto: 534 ms) |
| N=500, values 1–4, huge weights | value DP | 100 ms |
| N=30, weights 10¹¹–10¹² | meet in the middle | 59 ms |
| N=20,000, W=4000, 250 usable | Pareto frontier | 17 ms (capacity DP: 83 ms) |

The full entry runs the public practice set in ~0.10 s per run including
interpreter start. All four public examples match their reference outputs
exactly, and the solver was verified against exhaustive brute force on
400 random small cases plus 150 more in the benchmark harness.

## Running it

```sh
python3 main.py
```

It reads every `*.in` file in `/input` (or `$MAKEFUN_INPUT_DIR`) and writes
`<id>.out` next to it in `/output` (or `$MAKEFUN_OUTPUT_DIR`). The output
directory itself is never deleted or modified; output files are written
with mode 0644.
