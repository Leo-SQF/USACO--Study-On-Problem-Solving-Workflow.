# Daily Experiment Log
Week 11 / Day 4
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week11 Day4；统计矩阵全局频率，定位唯一出现一次的数值。利用其所在列计算 rs、所在行计算 cs，生成两种候选矩阵，按行优先字典序输出较小者。
Pre‑set hypothesis: 找到 `freq[u] == 1` 的位置 `(i0, j0)`。`rs[k] = freq[table[k][j0]]`，`cs[k] = freq[table[i0][k]]`。构造 `ans[0][i][j] = rs[i] + cs[j]` 和 `ans[1][i][j] = 2*(N+1) - rs[i] - cs[j]`，再比较字典序。
Selected problems for today:
- USACO 2025 January Silver P3 Hidden Matrix

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Hidden Matrix 2025 Jan Silver P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
给定 N×N 矩阵。

先统计所有数值的全局出现次数。找到恰好出现一次的值 u，并记录其坐标 `(i0, j0)`。

随后：
- 对每个 k，使用第 j0 列的元素计算 `rs[k]`。
- 对每个 k，使用第 i0 行的元素计算 `cs[k]`。

两种候选矩阵为：
- `ans[0][i][j] = rs[i] + cs[j]`
- `ans[1][i][j] = 2*(N+1) - rs[i] - cs[j]`

按行优先顺序比较两个矩阵，输出字典序更小的矩阵。

## Step 2 Algorithm Selection
Candidate1: 直接猜测行参数和列参数，缺少可靠依据。
Candidate2: 频率统计定位唯一值，再利用特殊行和特殊列恢复参数。
Selected algorithm: 频率统计 + 矩阵重建 + 字典序比较
Reason: 利用题目给出的唯一值和频率关系，可直接恢复重建参数。
Complexity: O(N²)。

## Step 3 Logic & Data Structure Framework
Data structure:
- `table[N][N]`：输入矩阵
- `freq[]`：数值出现次数
- `rs[]`、`cs[]`：重建参数
- `ans[2][N][N]`：两个候选矩阵

Pseudocode:
```text
读入 N 和 table
统计 freq[x]

找到 freq[u] == 1 的 u
遍历矩阵找到其位置 (i0, j0)

for k = 0 .. N-1:
    rs[k] = freq[table[k][j0]]
    cs[k] = freq[table[i0][k]]

for i, j:
    ans[0][i][j] = rs[i] + cs[j]
    ans[1][i][j] = 2*(N+1) - rs[i] - cs[j]

按行优先比较 ans[0] 和 ans[1]
输出较小的矩阵
