# Problem Info
- Name: High Card Low Card (Gold) / Feast
- Source: USACO 2015 December Gold P1
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have total capacity `T`. We can add amounts `A` or `B` any number of times.
`ok[s] = true` means value `s` can be formed as sum of some combination of A and B (starting from 0).

`pre_max[v]`: maximum reachable value ≤ v (prefix maximum over ok array).

Operation rule: we may pick a reachable `s1`, then replace it with `s1/2` (integer division by two).
After halving `s1 → s2 = s1/2`, remaining capacity is `rem = T‑s2`.
We can take another reachable value ≤ rem. Total value = `s2 + pre_max[rem]`.

Answer is maximum over:
1. original `pre_max[T]` (do NOT use the halving operation)
2. all candidates `s2 + pre_max[rem]` for every reachable `s1` (using one halving operation).

| Item | Value |
|------|-------|
| Input | T A B |
| Output | maximum attainable total value ≤ T |
| Constraints | T ≤ 5000; boolean dp subset‑sum style ok array; pre‑max prefix array |
| Edge cases | s1/2 reduces value heavily; rem becomes zero; halving gives no improvement over original answer |

## Step 2 — Model
- Model type: boolean knapsack / subset‑sum DP + prefix maximum + one special halving operation
- Explanation:
1. `ok[s]`: can we make sum `s` adding A, B starting at zero, classic unbounded knapsack boolean DP.
2. `pre_max[v]`: store largest s ≤ v such that ok[s] is true. Quick lookup for best value not exceeding rem.
3. We are allowed **at most one halving operation**: choose constructible `s1`, replace it with `s2 = s1/2`. Then we can add another constructible number within leftover capacity `T‑s2`.
4. Compute candidate total for every valid `s1`. Compare against baseline answer `pre_max[T]`, take maximum.

## Step 3 — Algorithm
- Algorithm chosen: Unbounded boolean DP (ok array), pre‑compute prefix max, brute‑force iterate reachable s1 for halving.
- Time complexity: O(T)
- Space complexity: O(T)
- Why it fits: T ≤ 5000, linear pass feasible.

## Step 4 — Implementation Notes
- Data structures used: `ok[T+1]` boolean dp; `pre_max[T+1]` prefix maximum array.
- Pitfalls / bugs I hit: ____
  1. Initialize `ok[0]=true`.
  2. Unbounded knapsack loop order: s from 0 to T; propagate s+A, s+B.
  3. `pre_max[v]` keep updating `best` whenever ok[v] is true.
  4. `s2 = s1 / 2` integer division. Compute `rem = T‑s2`. Skip if rem < 0.
  5. Baseline answer `pre_max[T]` (case without using halving).
  6. Iterate **only s1 where ok[s1]==true**.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test case halving operation yields better answer
- [ ] Test case halving gives no gain (answer stays pre_max[T])
- [ ] rem=0 edge

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
