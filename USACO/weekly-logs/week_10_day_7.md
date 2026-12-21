# Daily Experiment Log
Week 10 / Day 7
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day7; multiple frequency prefix‑sum for values {1,2,3}. Build pre1,pre2,pre3. Each query [a,b] compute preX[b]‑preX[a‑1]. Answer each query O(1). Fast IO for large N,Q. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: 1‑based prefix arrays initialized zero. Iterate i=1..N increment corresponding prefix. For each query a,b output pre1[b]-pre1[a‑1], pre2[b]-pre2[a‑1], pre3[b]-pre3[a‑1].
Selected problems for today:
‑ USACO 2015 December Silver P3

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 2015 Dec Silver P3 Multi‑prefix‑sum | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
N numbers, each is 1,2 or 3. Q queries `[a,b]`(1‑based). For each query output区间内1、2、3各自出现次数。
维护三套前缀和数组，`pre1[i]`代表1~i中1的个数，pre2、pre3同理。
区间查询公式：`count = preX[b] − preX[a‑1]`，每个查询O(1)。

## Step 2 Algorithm Selection
Candidate1: iterate from a to b for each query — O(Q*N), will TLE for 1e5.
Candidate2: multiple prefix‑sum arrays.
Selected algorithm: multiple frequency prefix‑sum
Reason: O(N+Q), suitable for large input size.
Complexity: O(N+Q).

## Step3 Logic & Data Structure Framework
Data structure:
‑ pre1[], pre2[], pre3[] : prefix count for value 1,2,3

Pseudocode:
Read N,Q
pre1[0]=pre2[0]=pre3[0]=0
for i from 1 to N:
    read x
    pre1[i]=pre1[i‑1]
    pre2[i]=pre2[i‑1]
    pre3[i]=pre3[i‑1]
    if x ==1: pre1[i]++
    else if x==2: pre2[i]++
    else: pre3[i]++

while Q>0:
    read a,b
    c1=pre1[b]-pre1[a‑1]
    c2=pre2[b]-pre2[a‑1]
    c3=pre3[b]-pre3[a‑1]
    print(c1,c2,c3)
    Q--

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. a=1，a‑1=0，前缀数组0号位置必须为0。
2. 全部1‑based下标。
3. N,Q up to 1e5，开启快读IO，防止cin超时。

## Step5 Verification & Reflection Modeling
Test sample; test a=1 query; test full‑range query.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): straightforward prefix‑sum, main risk is index off‑by‑one.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Start week11 exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
