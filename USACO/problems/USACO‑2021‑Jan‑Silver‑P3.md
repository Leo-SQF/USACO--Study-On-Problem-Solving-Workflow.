# Problem Info
- Name: Spaced Out
- Source: USACO 2021 January Silver P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given an N×N grid of values. We want to select a subset of cells such that **no two selected cells are adjacent (4‑direction neighbours)**. Maximize sum of selected cells.

Key observation for this problem: optimal solution is either:
1. Row‑based choice: for each row independently pick either all even‑index columns or all odd‑index columns in that row; sum `max(even‑col‑sum, odd‑col‑sum)` for every row → total `row_sum`.
OR
2. Column‑based choice: for each column independently pick either all even‑index rows or all odd‑index rows in that column; sum `max(even‑row‑sum, odd‑row‑sum)` for every column → total `col_sum`.

Answer = `max(row_sum, col_sum)`.

| Item | Value |
|------|-------|
| Input | N; N×N integer grid (0‑based indices in code) |
| Output | maximum sum for non‑adjacent cell selection |
| Constraints | N ≤ 1000; use long long for total sums to avoid overflow |
| Edge cases | N=1 single cell; all numbers positive; mix large/small values in rows/columns |

## Step 2 — Model
- Model type: Greedy grid observation problem
- Explanation:
Constraints: cannot pick two orthogonally adjacent cells.
This problem’s special property: global optimum is guaranteed to come from one of two families of patterns:
‑ Per‑row decision: each row choose even columns or odd columns independently.
‑ Per‑column decision: each column choose even rows or odd rows independently.
Compute both total sums and output the larger one.

## Step 3 — Algorithm
- Algorithm chosen: Row‑wise and column‑wise greedy summation
- Time complexity: O(N²), iterate full grid twice
- Space complexity: O(N²) store input grid
- Why it fits: N ≤ 1000, O(N²) is acceptable. No DP / flow needed due to problem‑specific observation.

## Step 4 — Implementation Notes
- Data structures used: 2D vector `a[N][N]` grid; `row_sum`, `col_sum` as `long long`.
- Pitfalls / bugs I hit: ____
  1. Grid indices are **0‑based** in this code.
  2. For each row: `s0` sum of even j (0,2,4…), `s1` sum of odd j (1,3,5…). Add `max(s0,s1)` to row_sum.
  3. For each column: `s0` sum even i, `s1` sum odd i; add `max(s0,s1)` to col_sum.
  4. Total sums must be `long long` to prevent integer overflow.
  5. Final answer is `max(row_sum, col_sum)`.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test N=1 single cell case
- [ ] Test case where row‑based is better
- [ ] Test case where column‑based is better

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
