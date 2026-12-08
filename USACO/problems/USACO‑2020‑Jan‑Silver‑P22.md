# Problem Info
- Name: Berry Picking
- Source: USACO 2020 January Silver P2
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have n bushes, bush `i` produces `B[i]` berries.
We choose bucket size `x`. Split berries from every bush into buckets of size x:
- `full = b / x`: number of full x‑size buckets from bush b
- `r = b % x`: remainder berries left (0 ≤ r < x; skip if r=0)

Collect all full‑size buckets and all remainder partial buckets.
We pick total `k` buckets. Fill missing slots with zero if there are not enough buckets.
Sort all k buckets in descending order.
Take the larger‑half: indices `half = k/2` to `k‑1`, sum those values.
Iterate all possible bucket‑size `x` from `1` to `max(B)`. Keep maximum sum over all x as answer.

| Item | Value |
|------|-------|
| Input | n k; array B of berry counts per bush |
| Output | maximum achievable sum |
| Constraints | max(B) ≤ 1000, brute‑force iterate x from 1…maxb feasible |
| Edge cases | remainder buckets; not enough total buckets (pad zero); k even/odd via integer k/2 |

## Step 2 — Model
- Model type: Brute‑force enumerate candidate parameter x + simulation
- Explanation:
We try every possible bucket size x (1 ~ max(B)).
1. For each bush b: generate full buckets of size x, plus one remainder bucket for leftover berries.
2. Gather all buckets (full + remainders).
3. Take first up‑to‑k buckets; pad with zero if fewer than k buckets exist.
4. Sort k buckets descending. Sum elements from index `k/2` onward (second‑half).
5. Track global maximum sum across all x.

## Step 3 — Algorithm
- Algorithm chosen: brute‑force enumerate x, simulate bucket splitting & selection
- Time complexity: O(maxb * (n + k log k)). maxb ≤1000, fits constraints.
- Space complexity: O(n + k) for bucket vectors
- Why it fits: Upper bound for x is small (max(B) ≤ 1000), brute‑force feasible.

## Step 4 — Implementation Notes
- Data structures used: `B[]` berry counts; `bask` list of buckets; `rems` list of remainder partial buckets; `maxb` maximum berry count among bushes; `half = k/2`.
- Pitfalls / bugs I hit: ____
  1. x runs **1 to maxb inclusive**, not zero.
  2. `r = b%x >0` only push remainder bucket when remainder is non‑zero.
  3. After full buckets, fill up to k by taking largest remainders; pad with zero if still short of k buckets.
  4. Sort final k buckets descending; sum starting index = `k/2`.
  5. Keep updating `ans = max(ans, sum)`.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test case with few total buckets (zero padding triggered)
- [ ] Test remainder‑heavy case
- [ ] Test small k, large k

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
