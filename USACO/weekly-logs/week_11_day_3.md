# Daily Experiment Log
Week 11 / Day 3
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week11 Day3; find longest subarray sum divisible by 7. Prefix‑sum modulo 7; keep first‑occurrence index for each remainder 0‑6. When same remainder repeats compute length i‑first[rem], track max length. sum as long long. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: first[0]=0, rest first[rem]=‑1. Iterate i=1..N accumulate sum, rem=sum%7. If first[rem]≠‑1 ans=max(ans,i‑first[rem]); else first[rem]=i. Output ans.
Selected problems for today:
‑ USACO 2016 January Silver P2

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Mod7‑Longest‑Subarray 2016 Jan Silver P2 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
给定N个数字，求**和能被7整除的最长子数组的长度**。

前缀和性质：
$sum(j+1\dots i)=sum[i]-sum[j]$
$sum[i]-sum[j]$ 是7的倍数等价于 $sum[i]\bmod7 = sum[j]\bmod7$。

维护`first[rem]`：余数rem第一次出现的前缀下标。
`first[0]=0`：前缀和0出现在下标0（还没有取任何元素）。
当再次遇到相同余数rem：子数组长度 = $i-first[rem]$，更新最大值ans。
只记录第一次出现下标，保证得到最长子数组。

## Step 2 Algorithm Selection
Candidate1: brute‑force all subarrays O(N²) too slow.
Candidate2: prefix‑sum mod 7 + first‑occurrence array.
Selected algorithm: prefix‑sum modulo remainder tracking
Reason: Only seven remainders 0‑6, O(N) time, O(1) extra space.
Complexity: O(N).

## Step3 Logic & Data Structure Framework
Data structure:
‑ first[7]: first occurrence index for remainder 0~6
‑ sum: long long running prefix sum
‑ ans: maximum subarray length

Pseudocode:
Read N
fill first array with -1
first[0] = 0
sum = 0
ans = 0
for i from 1 to N:
    read x
    sum += x
    rem = sum % 7
    if first[rem] != -1:
        ans = max(ans, i - first[rem])
    else:
        first[rem] = i
print(ans)
