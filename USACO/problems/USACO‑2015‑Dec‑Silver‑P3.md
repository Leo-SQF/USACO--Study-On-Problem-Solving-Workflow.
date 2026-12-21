# Problem Info
- Name: Counting Haybales variant (Type‑prefix‑sum)
- Source: USACO 2015 December Silver P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have N elements, each value is 1,2,3. Q queries, each query gives interval `[a,b]`.
For each query output count of 1’s, count of 2’s, count of 3’s inside range `a … b`.

Maintain three separate prefix‑sum arrays:
`pre1[i]`: number of value‑1 in `1…i`
`pre2[i]`: number of value‑2 in `1…i`
`pre3[i]`: number of value‑3 in `1…i`

For query [a,b]:
`c1 = pre1[b]‑pre1[a‑1]`
`c2 = pre2[b]‑pre2[a‑1]`
`c3 = pre3[b]‑pre3[a‑1]`
Print c1 c2 c3.

| Item | Value |
|------|-------|
| Input | N Q; N numbers ∈{1,2,3}; Q queries a b (1‑based) |
| Output | per‑query: count1 count2 count3 |
| Constraints | N,Q ≤ 1e5; 1‑based prefix arrays |
| Edge cases | a=1 (a‑1=0); large number of queries |

## Step 2 — Model
- Model type: Multiple prefix‑sum (frequency prefix sum)
- Explanation:
Instead of one prefix‑sum array, keep three prefix arrays for each possible value.
Standard range‑query formula `sum[L…R] = pre[R] − pre[L‑1]`.
Answer each query in O(1).

## Step 3 — Algorithm
- Algorithm chosen: three independent 1‑based prefix‑sum arrays
- Time complexity: O(N + Q)
- Space complexity: O(N)
- Why it fits: N,Q up to 1e5, need O(1) per‑query. Brute‑force per‑query O(N) would TLE.

## Step 4 — Implementation Notes
- Data structures used: `pre1[],pre2[],pre3[]` global prefix arrays, MAXN=1e5+5.
- Pitfalls / bugs I hit: ____
  1. Input array is **1‑based indexing**.
  2. Query formula uses `a‑1`, careful when a=1.
  3. Initialize `pre[0]=0`.
  4. Fast IO `ios::sync_with_stdio(false); cin.tie(nullptr);` for large Q.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test query starting at a=1
- [ ] Test full‑array query a=1,b=N

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
