# Problem Info
- Name: Bucket Brigade / The Cow‑Signals — **Sleepy Cow Herd**
- Source: USACO 2019 February Bronze P1
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given three integer positions of cows. We can add new cows into empty integer positions.
Compute two values:
1. `mi`: minimal number of cows we need to add so that three cows form a consecutive‑integer block.
2. `ma`: maximal number of cows we **can add**, such that cows still stay in the minimal interval containing original three cows.

Workflow:
- Sort the three numbers `a[0] ≤ a[1] ≤ a[2]`.
- Min cows to add (`mi`):
    - If `a[2]‑a[0]==2`: already consecutive → `mi = 0`
    - Else if either adjacent pair difference ≤2 → only need `mi =1`
    - Else `mi =2`
- Max cows we can add (`ma`): total empty slots inside interval `[a[0], a[2]]`.
  Formula: `ma = (a[2]‑a[0]‑1)‑1`
  Explanation: total positions between a0 and a2 = `a2‑a0‑1`, subtract original one inner cow(a1).

| Item | Value |
|------|-------|
| Input | three integers a,b,c |
| Output | print mi on first line, ma on second line |
| Constraints | exactly three integers; sort array of size 3 |
| Edge cases | already consecutive numbers; two numbers adjacent; large gap on one side |

## Step 2 — Model
- Model type: Simple sorting & gap calculation
- Explanation:
Sort three points. Look at gaps between sorted values.
Minimum additions: to make all three consecutive.
Maximum additions: fill every empty spot inside the original outer bounds [a0,a2].

## Step 3 — Algorithm
- Algorithm chosen: sort three elements, compute gap‑based formulas
- Time complexity: O(1) (sort fixed‑size 3‑element array)
- Space complexity: O(1)
- Why it fits: only three input numbers, pure arithmetic after sorting.

## Step 4 — Implementation Notes
- Data structures used: fixed‑size int array a[3].
- Pitfalls / bugs I hit: ____
  1. Must sort before computing gaps.
  2. mi logic order: first check if whole span is exactly 2.
  3. ma formula: `(a[2]‑a[0]‑1)‑1` count empty slots between outer boundaries.
  4. Output mi first line, ma second line.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test already consecutive case e.g. {4,5,6} → mi=0
- [ ] Test one small gap case e.g. {1,2,4} → mi=1
- [ ] Test large gaps {1,4,7} → mi=2

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
