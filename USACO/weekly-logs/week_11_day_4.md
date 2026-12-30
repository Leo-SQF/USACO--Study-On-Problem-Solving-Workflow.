# Daily Experiment Log
Week 11 / Day 4
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week11 Day4; matrix‑reconstruction problem. Count global frequency, locate value occurring exactly once. Compute rs array from its column j0, cs array from its row i0. Generate two candidate matrices by two formulas. Row‑major lex‑compare and output smaller matrix. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Read N and table. Compute freq for all numbers. Find u with freq[u]==1 and its position(i0,j0). rs[k]=freq[table[k][j0]]; cs[k]=freq[table[i0][k]]. ans0[i][j]=rs[i]+cs[j]; ans1[i][j]=2*(N+1)-rs[i]-cs[j]. Pick lex‑min matrix by row‑major scan and print.
Selected problems for today:
‑ USACO 2025 January Silver P3 Hidden Matrix

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Hidden‑Matrix 2025 Jan Silver P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
给定N×N输入矩阵table。
1.统计所有数值全局出现频次freq[u]，找到恰好只出现一次的数值u，得到它所在单元格坐标`(i0,j0)`。
2.利用该单元格所在**第j0列**计算rs数组：`rs[k] = freq[ table[k][j0] ]`
3.利用该单元格所在**第i0行**计算cs数组：`cs[k] = freq[ table[i0][k] ]`

两套重建公式，得到两个候选输出矩阵：
- ans0[i][j] = rs[i] + cs[j]
- ans1[i][j] = 2*(N+1) − (rs[i] + cs[j])

按**行优先顺序字典序比较两个矩阵**，输出字典序更小的矩阵；完全相等输出ans0。

## Step 2 Algorithm Selection
Candidate1: mathematical guessing without frequency — not feasible.
Candidate2: frequency‑based reconstruction + generate two candidates + lex compare.
Selected algorithm: frequency counting + matrix reconstruction + lex comparison
Reason: Directly follows problem hidden mathematical property.
Complexity: O(N²).

## Step3 Logic & Data Structure Framework
Data structure:
‑ table[N][N] input matrix
‑ freq[] global frequency count
‑ rs[N], cs[N] reconstruction parameters
‑ ans[2][N][N] two candidate matrices

Pseudocode:
Read N
read N×N table
fill freq with zero
for i in 0..N‑1:
    for j in 0..N‑1:
        val = table[i][j]
        freq[val] += 1

// find u with freq[u]==1 and its position(i0,j0)
int u,i0,j0;
for u=2; u <= 2*N; u++:
    if freq[u]==1:
        for i=0; i<N; i++:
            for j=0; j<N; j++:
                if table[i][j]==u:
                    i0=i; j0=j;
                    break;
            break
        break

// compute rs and cs
for k=0;k<N;k++:
    rs[k] = freq[ table[k][j0] ]
    cs[k] = freq[ table[i0][k] ]

// build two candidate matrices
for i=0;i<N;i++:
    for j=0;j<N;j++:
        ans[0][i][j] = rs[i] + cs[j]
        ans[1][i][j] = 2*(N+1) - rs[i] - cs[j]

// pick lex‑min matrix row‑major
int k=0;
for i=0;i<N;i++:
    for j=0;j<N;j++:
        if ans[0][i][j] < ans[1][i][j]:
            k=0; goto endcmp;
        if ans[0][i][j] > ans[1][i][j]:
            k=1; goto endcmp;
endcmp:

// print ans[k] matrix
for i from 0 to N‑1:
    for j from 0 to N‑1:
        if(j>0) print space
        print ans[k][i][j]
    print newline
