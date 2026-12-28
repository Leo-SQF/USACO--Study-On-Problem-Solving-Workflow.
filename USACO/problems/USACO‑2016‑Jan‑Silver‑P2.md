# Problem Info
- Name: Subset Sum Divisible by Seven
- Source: USACO 2016 January Silver P2
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given N numbers. Compute prefix sum `sum[i]` = sum of first i elements.
We want **longest subarray whose sum is divisible by 7**.

Mod‑7 property:
If `sum[i] %7 == sum[j] %7` (j < i), then subarray `[j+1 … i]` sum is divisible by 7.

`first[rem]`: store the **first index i** where prefix‑sum mod 7 equals remainder `rem`.
Initialize `first[0]=0` (prefix‑sum 0 at index 0), others `-1`.
Iterate i from 1 to N:
1. add x to total prefix sum
2. compute `rem = sum % 7`
3. if `first[rem] != -1`: candidate length = `i − first[rem]`, update global max ans
4. else: store `first[rem] = i`

Output `ans`; ans remains 0 means no such subarray.

| Item | Value |
|------|-------|
| Input | N; N integer numbers |
| Output | length of longest subarray sum divisible by 7 |
| Constraints | N up to 5e4; prefix sum use long long to avoid overflow; mod 7 only 7 possible remainders |
| Edge cases | prefix‑sum rem=0 (subarray from start); no subarray divisible by 7 (ans=0); whole array divisible by 7 |

## Step 2 — Model
- Model type: Prefix‑sum + modulo remainder hash / first‑occurrence array
- Explanation:
$$sum(j+1\dots i)=sum[i]-sum[j]$$
$sum[i]-sum[j] \equiv 0 \pmod 7 \iff sum[i]\bmod7 = sum[j]\bmod7$.
We keep first occurrence index for each remainder 0‑6. When same remainder appears again, compute subarray length and track maximum.

## Step 3 — Algorithm
- Algorithm chosen: prefix‑sum mod 7, first‑occurrence array for remainders 0…6
- Time complexity: O(N)
- Space complexity: O(1) (fixed‑size array of size 7)
- Why it fits: only seven possible remainders modulo 7, O(1) auxiliary memory.

## Step 4 — Implementation Notes
- Data structures used: `first[7]` store first index for each remainder; `sum` long long prefix sum; `ans` store maximum length.
- Pitfalls / bugs I hit: ____
  1. Initialize `first[0]=0`, others `-1`. Important: prefix‑sum zero is at position 0 (before first element).
  2. `sum` must be `long long` to prevent integer overflow.
  3. Only store **first occurrence** of each remainder; do NOT overwrite later.
  4. Remainder range is 0‑6.
  5. ans starts as 0; output ans (0 means no valid subarray).

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test subarray starting from index 1 (rem=0 case)
- [ ] Test no subarray divisible by seven → output 0
- [ ] Whole array divisible by seven

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
