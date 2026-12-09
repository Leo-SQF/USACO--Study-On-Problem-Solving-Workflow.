# Daily Experiment Log
Week 9 / Day 5
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week9 Day5; two‑state linear DP turn‑based game problem. dp[i][0] = i enemies cleared, first‑player’s turn next; dp[i][1] = i enemies cleared, second‑player’s turn next. Each player can take 1‑2 enemies. Only first‑player kills add cost. Compute minimal total cost. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: dp[0][0]=0. From dp[i][0] add a values and transition to state‑1. From dp[i][1] zero‑cost transition to state‑0. Each step take 1 or 2 enemies. Answer min(dp[n][0], dp[n][1]). Reset dp for each test‑case.
Selected problems for today:
‑ Codeforces Div2‑C Mortal Kombat Tower

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| CF Mortal Kombat Tower | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
n enemies in order. Two players play game. On a turn a player can defeat 1 or 2 consecutive enemies.
Only enemies killed by **first player add their value to total cost**. Second player’s kills cost nothing.
Start with first‑player’s turn. Clear all n enemies, minimize total cost.

DP state definition:
- `dp[i][0]`: first i enemies are cleared; **next is first‑player’s turn**
- `dp[i][1]`: first i enemies are cleared; **next is second‑player’s turn**

Transitions:
1. Next is player‑0 (first player):
    take 1 enemy i+1: cost += a[i+1] → `dp[i+1][1]`
    take 2 enemies i+1,i+2: cost += a[i+1]+a[i+2] → `dp[i+2][1]`
2. Next is player‑1 (second player):
    take 1 enemy i+1: cost +=0 → `dp[i+1][0]`
    take 2 enemies i+1,i+2: cost +=0 → `dp[i+2][0]`

Base: `dp[0][0]=0`. Result = `min(dp[n][0], dp[n][1])`.

## Step 2 Algorithm Selection
Candidate1: brute‑force recursion / game search — exponential, too slow.
Candidate2: linear two‑state DP.
Selected algorithm: two‑state linear DP
Reason: n up to 2000; O(n) per test‑case, clean state definition.
Complexity: O(n) per test‑case.

## Step3 Logic & Data Structure Framework
Data structure:
‑ `a[1..n]`: enemy values (1‑based)
‑ `dp[i][0/1]`: dp table, INF initial value

Pseudocode:
Read t test‑cases
loop over t:
    read n
    read a[1] ... a[n]
    initialize dp array fill INF
    dp[0][0] = 0
    for i from 0 to n:
        if dp[i][0] != INF:
            if i+1 <= n:
                dp[i+1][1] = min(dp[i+1][1], dp[i][0] + a[i+1])
            if i+2 <= n:
                dp[i+2][1] = min(dp[i+2][1], dp[i][0] + a[i+1] + a[i+2])
        if dp[i][1] != INF:
            if i+1 <= n:
                dp[i+1][0] = min(dp[i+1][0], dp[i][1])
            if i+2 <= n:
                dp[i+2][0] = min(dp[i+2][0], dp[i][1])
    print min(dp[n][0], dp[n][1])

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. n=1, n=2 small cases.
2. dp must be reset for every test‑case.
3. State semantics: dp[i][0/1] represents **whose turn comes next**, not who just moved.
4. First‑player transition adds enemy values; second‑player adds zero cost.
5. Check bounds i+1 ≤ n, i+2 ≤ n to avoid out‑of‑bounds.
6. Initialize dp with INF large value, base dp[0][0]=0.

## Step5 Verification & Reflection Modeling
Test official sample; n=1, n=2; multiple test‑cases.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step‑1 correct state definition is critical; easy to mix‑up “who just moved” vs “who moves next”.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week9 continue DP / greedy / number‑theory Silver‑level exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
