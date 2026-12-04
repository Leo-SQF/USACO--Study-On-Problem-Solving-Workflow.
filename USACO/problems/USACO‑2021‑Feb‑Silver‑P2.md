# Problem Info
- Name: Just Stalling / Paint the Barn
- Source: USACO 2021 February Silver P2
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given N vertical stall positions (y‑coordinates). Each stall occupies a 12‑unit high block starting at rounded‑down multiple of 12: `r = ((y‑1)/12)*12`.
Collect these rounded starting positions, deduplicate after sorting.
`ox[]`: unique sorted start positions of 12‑height blocks that contain stalls.
Total raw span = `ox.back()` (distance from 0 to farthest block start).
Gaps are distances between consecutive unique blocks `ox[i]‑ox[i‑1]`.
We are allowed **K‑1 gaps to remove** (merge blocks by skipping over largest gaps).
Sort gaps descending, subtract largest `min(K‑1, gaps.size())` gaps from total span.
Result is minimal total length we need to cover using at most K separate segments.

| Item | Value |
|------|-------|
| Input | N K; N integer y coordinates |
| Output | minimal total length of coverage using ≤K segments |
| Constraints | Use long long for position and gap values |
| Edge cases | K >= number‑of‑blocks; K=1 (cannot remove any gap); single block after dedup |

## Step 2 — Model
- Model type: Greedy gap‑removal problem
- Explanation:
1. Each input stall maps to its 12‑aligned block start `r = ((y‑1)/12)*12`.
2. Deduplicate to get list of distinct blocks that contain stalls, sorted.
3. Original total span from 0 to farthest block start is `ox.back()`.
4. The empty spaces (gaps) between adjacent blocks can be saved if we split into separate segments.
5. If we may use up to K segments, we can eliminate the **K‑1 largest gaps** (skip them, do not cover those empty gaps).
6. Subtract those largest gaps from raw total span to get minimal required length.

## Step 3 — Algorithm
- Algorithm chosen: coordinate rounding + deduplicate + greedy remove largest gaps
- Time complexity: O(N log N), dominated by sort
- Space complexity: O(N)
- Why it fits: Classic gap‑greedy: to minimize covered length with K segments, cut the largest K‑1 gaps.

## Step 4 — Implementation Notes
- Data structures used: `ox` vector for rounded unique block starts; `gaps` for inter‑block distances.
- Pitfalls / bugs I hit: ____
  1. Rounding formula `r = ((y‑1)/12)*12` integer division; maps y to the start of its 12‑height block.
  2. Sort then `unique` to deduplicate block positions.
  3. `total = ox.back()`: raw span from origin zero to last block start.
  4. We can remove at most `K‑1` gaps; take `min(K‑1, gaps.size())`.
  5. Sort gaps in **descending order**.
  6. All position/gap variables must be `long long`.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test K=1: zero gaps removed
- [ ] Test K >= number‑of‑blocks: remove all gaps → answer equals size of one block
- [ ] Test N=1 single stall

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
