# Problem Info
- Name: Photoshoot 2 / Looking Out
- Source: USACO 2022 January Silver P2
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given array `h[1…N]` of heights.
For each position `i`:
1. Look to the **left**: find the index of first element strictly greater than `h[i]`. Call it `L`.
   All positions `[L … i]` are visible from i towards left. Add count `i‑L+1` to answer.
2. Look to the **right**: find the index of first element strictly greater than `h[i]`. Call it `R`.
   All positions `[i … R]` are visible from i towards right. Add count `R‑i+1` to answer.

Sum all these counts over every i, output total sum.
Monotonic‑stack used to compute next greater element to left (NGL) and next greater element to right (NGR).
Array is **1‑based**. `ans` must be `long long` for sum.

| Item | Value |
|------|-------|
| Input | N; array h[1…N] |
| Output | total sum of visible segment lengths for all positions, left+right |
| Constraints | N up to 2e5; O(N) monotonic stack |
| Edge cases | no greater element on one side (stack empty → add nothing); strictly greater comparison; large sum overflow risk |

## Step 2 — Model
- Model type: Monotonic stack, next‑greater‑element (NGE)
- Explanation:
We need for each i:
- NGL: index of nearest element **strictly greater** than h[i] on left side.
- NGR: index of nearest element **strictly greater** than h[i] on right side.

Monotonic decreasing stack: maintain indices whose corresponding height is decreasing.
Pop while stack top’s height < current height. If stack not empty, top is NGL / NGR. Empty stack means no greater element on that side, contributes zero.
Add segment length to total answer for each direction.

## Step 3 — Algorithm
- Algorithm chosen: monotonic decreasing stack for next‑greater‑element left and right pass
- Time complexity: O(N), each element pushed & popped from stack at most once
- Space complexity: O(N) for stack and height array
- Why it fits: N up to 2e5; O(N) required, brute‑force O(N²) is too slow.

## Step 4 — Implementation Notes
- Data structures used: `h[N+1]` 1‑based height array; `stack<int>` store indices; `ans` long long total sum.
- Pitfalls / bugs I hit: ____
  1. Array indices are **1‑based**.
  2. Condition: pop while `h[st.top()] < h[i]` — **strictly greater**, not >=.
  3. If stack empty after popping: no greater element on that side → add 0 for that direction.
  4. Segment length formula left pass: `i‑L+1`; right pass: `R‑i+1`.
  5. `ans` must be `long long` to avoid integer overflow.
  6. Must clear stack between left‑to‑right pass and right‑to‑left pass.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test element with no greater element on left / right
- [ ] Strict‑greater test case with equal heights
- [ ] Large N overflow test (use long long)

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
