# Daily Experiment Log
Week 11 / Day 2
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week11 Day2; given three cow positions, sort them, compute minimal and maximal number of cows to add. Minimal to make them consecutive; maximal fill all empty slots inside outer bounds. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Sort a[0],a[1],a[2]. If a2‑a0 ==2 → mi=0; else if one adjacent gap ≤2 → mi=1 else mi=2. ma = (a[2]‑a[0]‑1)‑1. Print mi, then ma.
Selected problems for today:
‑ USACO 2019 February Bronze P1 Sleepy Cow Herd

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Sleepy‑Cow‑Herd 2019 Feb Bronze P1 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
给定三头奶牛的位置坐标。
- mi：最少增加多少头奶牛，可以让三头奶牛的位置变成连续整数。
- ma：在不超出原来最左、最右奶牛的区间范围内，最多还能放入多少头奶牛。

将三个数排序得到 a0 ≤ a1 ≤ a2。
1. mi判断：
  - 如果 `a2‑a0 == 2`，已经连续：mi=0
  - 如果有一对相邻差 ≤2：mi=1
  - 否则 mi=2
2. ma：区间`[a0,a2]`中间总空位减去原本中间已经存在的那头奶牛：`ma = (a[2]‑a[0]‑1)‑1`

## Step 2 Algorithm Selection
Candidate1: brute‑force enumerate positions — unnecessary.
Candidate2: sort 3 numbers + gap arithmetic.
Selected algorithm: sort + gap formula calculation
Reason: fixed three elements, O(1) computation.
Complexity: O(1).

## Step3 Logic & Data Structure Framework
Data structure:
‑ int a[3] store three positions

Pseudocode:
read a[0], a[1], a[2]
sort(a, a+3)
if a[2] - a[0] == 2:
    mi = 0
else if (a[1]-a[0] <=2) || (a[2]-a[1] <=2):
    mi = 1
else:
    mi = 2

ma = (a[2] - a[0] - 1) - 1

print mi
print ma
