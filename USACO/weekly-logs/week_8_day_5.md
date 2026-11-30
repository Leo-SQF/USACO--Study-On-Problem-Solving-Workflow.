# Daily Experiment Log
Week 8 / Day 5
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week8 Day5; frequency counting + pair‑sum convolution‑style double loop + difference‑array prefix‑sum. Compute for each k the number of ordered interval pairs satisfying `a_i+a_j ≤k < b_i+b_j`. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Count left‑end frequency cntA, right‑end frequency cntB. Compute sa[s] = sum‑left‑equal‑s pairs; sb[t]=sum‑right‑equal‑t pairs. Use diff array: diff[s] += sa[s], diff[t+1] -= sb[t]. Prefix sum diff gives each‑k answer. All variables long long, SZ=2*M.
Selected problems for today:
‑ USACO 2021 December Silver P3 — Convoluted Intervals

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Convoluted Intervals 2021 Dec Silver P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
Given N intervals `[a,b]`, values 0 ≤ a,b ≤ M.
For every integer k from 0 to 2M:
count number of **ordered pairs** of intervals (i,j) such that:
`a_i + a_j ≤ k  <  b_i + b_j`

Break down condition:
answer(k) = (#ordered pairs with a_i+a_j ≤ k) − (#ordered pairs with b_i+b_j ≤ k)

1. `cntA[x]`: how many intervals have left‑endpoint = x
2. `cntB[y]`: how many intervals have right‑endpoint = y
3. `sa[s]`: number ordered pairs where `a_i+a_j = s`
4. `sb[t]`: number ordered pairs where `b_i+b_j = t`

We need for each s: add sa[s] to all k ≥ s.
For each t: subtract sb[t] from all k ≥ t+1.
Difference‑array `diff` implements these range updates, then prefix‑sum diff to get answer for each k.

## Step 2 Algorithm Selection
Candidate1: brute‑force enumerate all N² pairs — too slow when N large.
Candidate2: frequency‑count endpoints, O(M²) compute pair‑sum tables sa/sb, difference‑array for range add/subtract.
Selected algorithm: frequency counting + double‑loop pair‑sum + difference‑array prefix‑sum
Reason: M ≤ 500, O(M²) is small, avoids N².
Complexity: O(M²).

## Step3 Logic & Data Structure Framework
Data structure:
‑ `cntA[M+1]`: frequency of left endpoint a
‑ `cntB[M+1]`: frequency of right endpoint b
‑ `sa[SZ+2]`: count ordered pairs sum‑left = s
‑ `sb[SZ+2]`: count ordered pairs sum‑right = t
‑ `diff[SZ+2]`: difference array, SZ = 2*M
‑ all variables long long

Pseudocode:
Read N, M
fill cntA, cntB with 0
for i in 0..N‑1:
    read a, b
    cntA[a] += 1
    cntB[b] += 1

SZ = 2*M
fill sa, sb with 0
for x from 0 to M:
    for y from 0 to M:
        s = x + y
        sa[s] += cntA[x] * cntA[y]

for x from 0 to M:
    for y from 0 to M:
        t = x + y
        sb[t] += cntB[x] * cntB[y]

fill diff with 0
for s from 0 to SZ:
    diff[s] += sa[s]
for t from 0 to SZ:
    diff[t+1] -= sb[t]

cur = 0
for k from 0 to SZ:
    cur += diff[k]
    print(cur)

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. Multiplication `cntA[x] * cntA[y]` can overflow int → use long long.
2. SZ=2*M; diff array size SZ+2 to safely index t+1.
3. Ordered pairs, so (i,j) and (j,i) count as separate.
4. k runs inclusive from 0 to 2*M.

## Step5 Verification & Reflection Modeling
Test official sample; test k=0 and k=2M boundary outputs.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step1 mathematical transformation of inequality is key insight. Step4 highlights long‑long overflow risk and diff‑array index boundary.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week8 continue Silver‑level exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
