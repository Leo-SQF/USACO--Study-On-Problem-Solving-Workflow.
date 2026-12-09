# Problem Info
- Name: Mortal Kombat Tower
- Source: Codeforces Round #721 (Div.2) C
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have n enemies in sequence `a[1…n]`.
Two players take turns. On a player’s turn, they can defeat **1 or 2 consecutive enemies**.
Only the **first player’s defeated enemies add their a‑values to total cost**. Second player’s kills cost nothing.
State definition:
`dp[i][0]`: finished first `i` enemies, **next turn belongs to player‑0 (first player)** → it will be first‑player’s turn to attack.
`dp[i][1]`: finished first `i` enemies, **next turn belongs to player‑1 (second player)** → it will be second‑player’s turn to attack.

Transitions:
1. If current state `dp[i][0]` (first‑player about to move):
   He can take 1 enemy `i+1`: cost += a[i+1], go to `dp[i+1][1]`.
   Or take 2 enemies `i+1,i+2`: cost += a[i+1]+a[i+2], go to `dp[i+2][1]`.

2. If current state `dp[i][1]` (second‑player about to move):
   He can take 1 enemy `i+1`: adds zero cost, go to `dp[i+1][0]`.
   Or take 2 enemies `i+1,i+2`: adds zero cost, go to `dp[i+2][0]`.

Base case: `dp[0][0]=0`; zero enemies done, first player moves first, cost zero.
All others initialized to INF.
Answer = `min(dp[n][0], dp[n][1])`.

| Item | Value |
|------|-------|
| Input | t test‑cases; each test: n, array a[1…n] |
| Output | minimal total cost (sum of enemies killed only by first player) |
| Constraints | n ≤ 2000; dp table n+2 × 2; INF = 1e9; 1‑based array a |
| Edge cases | n=1; n=2; test‑case multiple rounds |

## Step 2 — Model
- Model type: 2‑state dynamic programming
- Explanation:
DP state keeps track of how many enemies are cleared, and whose turn is next.
- `dp[i][0]`: cleared i enemies, **first player’s turn coming up**
- `dp[i][1]`: cleared i enemies, **second player’s turn coming up**

First player’s actions add enemy values to cost; second player’s actions add nothing.
Each player may remove 1 or 2 enemies on their move.
Goal: clear all n enemies with minimal sum of first‑player kills.

## Step 3 — Algorithm
- Algorithm chosen: 2‑state linear DP
- Time complexity: O(n) per test case
- Space complexity: O(n) dp table
- Why it fits: Simple turn‑based state, only two states per position i.

## Step 4 — Implementation Notes
- Data structures used: `a[]` enemy values 1‑based; `dp[n+2][2]`; INF = 1e9.
- Pitfalls / bugs I hit: ____
  1. Base case: `dp[0][0]=0`. All dp initialized INF.
  2. State meaning: `dp[i][0/1]` means **whose turn is next after i enemies done**, not who just played.
  3. First‑player move adds a values; second‑player adds zero cost.
  4. Each move can take 1 or 2 enemies; boundary check i+1 ≤ n, i+2 ≤ n.
  5. Answer is `min(dp[n][0], dp[n][1])`.
  6. Multiple test‑cases: reset dp for every test case.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test n=1
- [ ] Test n=2
- [ ] Multiple test‑cases

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
