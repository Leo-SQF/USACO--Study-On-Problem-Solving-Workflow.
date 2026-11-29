# Daily Experiment Log
Week 8 / Day 4
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week8 Day4; grid greedy observation problem. No two selected cells can be 4‑adjacent. Optimal answer is either sum from per‑row even/odd‑column choices OR sum from per‑column even/odd‑row choices. Compute both and take maximum. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Compute row_sum: for every row take max(sum even‑j, sum odd‑j). Compute col_sum: for every column take max(sum even‑i, sum odd‑i). Answer = max(row_sum, col_sum). Use long long for totals, grid is 0‑based.
Selected problems for today:
‑ USACO 2021 January Silver P3 — Spaced Out

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Spaced Out 2021 Jan Silver P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
Given N×N grid. Pick cells such that **no two selected cells share a side (4‑direction adjacency)**. Maximize sum of selected values.

Special problem insight:
The optimal solution is guaranteed to be one of two options:
1. Row‑mode: For each row independently choose either all even‑index columns or all odd‑index columns. Sum `max(even‑col‑sum, odd‑col‑sum)` across all rows → `row_sum`.
2. Column‑mode: For each column independently choose either all even‑index rows or all odd‑index rows. Sum `max(even‑row‑sum, odd‑row‑sum)` across all columns → `col_sum`.

Result = maximum of `row_sum` and `col_sum`.

## Step 2 Algorithm Selection
Candidate1: General independent‑set / DP on grid — hard for N=1000.
Candidate2: Use problem‑specific observation; compute row‑mode sum and column‑mode sum.
Selected algorithm: direct summation using problem observation
Reason: Special constraint of this problem guarantees optimum lies in those two families of patterns. O(N²) simple iteration.
Complexity: O(N²).

## Step3 Logic & Data Structure Framework
Data structure:
‑ `a[N][N]`: input grid, 0‑based indices
‑ `row_sum`: total for row‑wise strategy
‑ `col_sum`: total for column‑wise strategy

Pseudocode:
Read N
read N×N grid a

row_sum = 0
for each row i from 0 to N‑1:
    s0 = 0, s1 = 0
    for j from 0 to N‑1:
        if j % 2 == 0:
            s0 += a[i][j]
        else:
            s1 += a[i][j]
    row_sum += max(s0, s1)

col_sum = 0
for each col j from 0 to N‑1:
    s0 = 0, s1 = 0
    for i from 0 to N‑1:
        if i % 2 == 0:
            s0 += a[i][j]
        else:
            s1 += a[i][j]
    col_sum += max(s0, s1)

print(max(row_sum, col_sum))

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. N=1 single cell: both strategies give same value.
2. Row‑mode yields better answer; column‑mode yields better answer.
3. All sums must use long long for large N to avoid overflow.
4. Code uses 0‑based grid indices.

## Step5 Verification & Reflection Modeling
Test official sample; test N=1; test row‑better / column‑better cases.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step‑1 / Step‑2 insight is the main difficulty; implementation itself is trivial.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week8 continue Silver exercises, keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
