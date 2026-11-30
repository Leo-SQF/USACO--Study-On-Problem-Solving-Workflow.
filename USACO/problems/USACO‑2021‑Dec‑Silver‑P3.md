# Problem Info
- Name: Convoluted Intervals
- Source: USACO 2021 December Silver P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have N intervals, each interval given as `[a, b]`.
- `cntA[x]`: number of intervals whose left‑endpoint equals x
- `cntB[y]`: number of intervals whose right‑endpoint equals y

`sa[s]`: total pairs of intervals such that sum of left‑endpoints = `s` → `sa[s] += cntA[x] * cntA[y]`
`sb[t]`: total pairs of intervals such that sum of right‑endpoints = `t` → `sb[t] += cntB[x] * cntB[y]`

For a given value k: count the number of ordered interval pairs `(i,j)` satisfying `a_i + a_j ≤ k < b_i + b_j`.
We use **difference‑array**:
- Add `sa[s]` at position `s`
- Subtract `sb[t]` at position `t+1`
Then run prefix‑sum over `diff[]` to get answer for each k from 0 to 2M.

| Item | Value |
|------|-------|
| Input | N M; N pairs `a b`; 0 ≤ a,b ≤ M |
| Output | For each k in 0 … 2M, output count of ordered pairs (i,j): `a_i+a_j ≤ k < b_i+b_j` |
| Constraints | M ≤ 500; SZ = 2*M; use long long for counts to avoid overflow |
| Edge cases | k = 0; large multiplication products; range boundaries for difference array |

## Step 2 — Model
- Model type: Frequency counting + convolution (double loop compute sa/sb) + difference‑array prefix sum
- Explanation:
Condition `a_i+a_j ≤ k < b_i+b_j` can be rewritten:
total = (#pairs with a_i+a_j ≤k) − (#pairs with b_i+b_j ≤k).
1. Count frequency `cntA[x]` for left ends, `cntB[y]` for right ends.
2. `sa[s]` = number of ordered pairs whose sum‑of‑left‑ends = s.
3. `sb[t]` = number of ordered pairs whose sum‑of‑right‑ends = t.
4. Build difference array `diff`: add sa[s] at index s; subtract sb[t] at index t+1.
5. Prefix‑sum `diff` yields answer for each k.

## Step 3 — Algorithm
- Algorithm chosen: frequency table, double‑loop compute sum‑pair counts, difference‑array + prefix‑sum
- Time complexity: O(M²). M ≤500 → 501*501 ≈250k operations, fast.
- Space complexity: O(M) for cntA,cntB; O(2*M) for sa,sb,diff
- Why it fits: M is small, brute‑force double loop over x,y feasible; difference array efficiently compute range add/subtract.

## Step 4 — Implementation Notes
- Data structures used: `cntA[], cntB[]` frequency for endpoints; `sa[]` sum‑left pair count; `sb[]` sum‑right pair count; `diff[]` difference array; all `long long`.
- Pitfalls / bugs I hit: ____
  1. All count variables must be `long long`, product `cntA[x]*cntA[y]` can overflow int.
  2. SZ = 2*M, array size need `SZ+2` to avoid out‑of‑bounds for `t+1`.
  3. Difference‑array rule: range [L, ∞) add val → diff[L] += val; range [R, ∞) subtract val → diff[R] -= val.
  4. Output k runs 0 … 2*M inclusive.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test small M edge‑values k=0, k=2M
- [ ] Check overflow by using long long everywhere

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
