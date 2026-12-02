# Problem Info
- Name: Moo Network / Cow Preferences
- Source: USACO 2022 February Silver P1
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have N cows.
Each cow `u` gives a full preference list `pref[u][1…N]`, ranking every other cow.
`rk[u][g]`: rank position of cow `g` in u’s preference list (smaller = more preferred).

For cow `i`, `limit = rk[i][i]`: the rank position where cow `i` appears in its‑own preference list.
Cow `i` will consider any cow `j` that appears **at or before this limit position** as reachable in initial direct set: `rk[i][j] ≤ limit`.
Store this set in bitset `reach[i]`.

Then run Floyd‑Warshall‑style transitive closure using bitset optimization:
`for k from 1..N; for i from 1..N: if reach[i][k] then reach[i] |= reach[k]`

After computing full transitive closure:
For each cow `u`, iterate its preference list from most‑preferred to least‑preferred.
Output the **first cow g** such that `reach[g][u]` is true (g can reach u in the closure).

| Item | Value |
|------|-------|
| Input | N; N lines each with N integers: preference permutation for each cow |
| Output | For each cow u, print its answer cow g |
| Constraints | N ≤ 500; use `bitset<MAXN>` to speed‑up transitive‑closure O(N³ / w) |
| Edge cases | self‑reference; early answer in preference list; deep indirect reachability |

## Step 2 — Model
- Model type: Directed graph transitive‑closure with bitset‑optimized Floyd‑Warshall
- Explanation:
1. Build rank table `rk[u][g]`: invert preference list, lookup rank of cow g for cow u.
2. Build initial directed adjacency bitset `reach[i]`: i has direct edge to j if `rk[i][j] ≤ rk[i][i]`.
3. Compute transitive closure: if i can reach k, then i gains all nodes reachable from k. Bitset OR operation accelerate this step.
4. For each u scan its preference list top‑to‑bottom; pick first g where g can reach u (`reach[g][u]==true`). Output g.

## Step 3 — Algorithm
- Algorithm chosen: Bitset‑optimized Floyd‑Warshall transitive closure
- Time complexity: O(N³ / w), w = bitset word‑size (~64). N=500 feasible.
- Space complexity: O(N² / w) for array of bitsets
- Why it fits: Plain O(N³) would be too slow for N=500; bitset bitwise‑OR parallelizes inner loop.

## Step 4 — Implementation Notes
- Data structures used:
`pref[MAXN][MAXN]`: preference list;
`rk[MAXN][MAXN]`: rank lookup table;
`bitset<MAXN> reach[MAXN]`: reachability bitset for each node.
- Pitfalls / bugs I hit: ____
  1. Nodes are **1‑based**.
  2. `rk[u][g]`: invert preference array: `rk[u][pref[u][k]] = k`.
  3. Initial reach condition: `rk[i][j] <= rk[i][i]`.
  4. Floyd‑Warshall order: outer loop intermediate node `k`, then i, do `reach[i] |= reach[k]`.
  5. Answer condition: iterate u’s preference list, find **first g with reach[g][u] = 1**, not reach[u][g].
  6. MAXN >= 505 for bitset size.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test self‑case i appears early in own preference
- [ ] Test answer comes via indirect transitive path

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
