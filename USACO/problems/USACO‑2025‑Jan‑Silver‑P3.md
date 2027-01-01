# Problem Info
- Name: Hidden Matrix
- Source: USACO 2025 January Silver P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
给定 N×N 的输入矩阵 table。

统计每个数值在整个矩阵中的出现次数 `freq[x]`，找到恰好出现一次的数值 u，并记录它的位置 `(i0, j0)`。

利用该位置：
- 对每一行 k，取第 j0 列元素 `table[k][j0]`，其全局出现次数作为 `rs[k]`。
- 对每一列 k，取第 i0 行元素 `table[i0][k]`，其全局出现次数作为 `cs[k]`。

存在两种候选重建矩阵：
- `ans[0][i][j] = rs[i] + cs[j]`
- `ans[1][i][j] = 2*(N+1) - rs[i] - cs[j]`

按照行优先顺序比较两个矩阵，输出字典序更小的矩阵；完全相同时输出 `ans[0]`。

| Item | Value |
|------|-------|
| Input | N，随后是 N×N 的整数矩阵 |
| Output | 字典序更小的候选矩阵 |
| Constraints | N ≤ 1000；数值范围约为 2 到 2N |
| Edge cases | 两个候选矩阵完全相同；唯一值位于角落；输入规模较大，需要快速 IO |

## Step 2 — Model
- Model type: 频率统计、矩阵重建、字典序比较
- Explanation:
唯一出现一次的值用于确定一个特殊行和特殊列。

`rs` 来自该特殊列，`cs` 来自该特殊行。之后分别构造两种满足题目条件的矩阵，再用行优先的字典序规则选出答案。

## Step 3 — Algorithm
- Algorithm chosen: 全局频率统计 → 定位唯一值 → 计算 rs/cs → 构造两个矩阵 → 行优先比较
- Time complexity: O(N²)
- Space complexity: O(N²)
- Why it fits: N ≤ 1000，O(N²) 的时间和空间均可行。

## Step 4 — Implementation Notes
- Data structures used:
  - `table[N][N]`：输入矩阵
  - `freq[2001]`：全局频率
  - `rs[N]`、`cs[N]`：重建参数
  - `ans[2][N][N]`：两个候选矩阵
- Pitfalls / bugs I hit: ____
  1. `rs` 必须从唯一值所在列读取，`cs` 必须从唯一值所在行读取，二者不能写反。
  2. 找到唯一值后，要在对应位置计算 `rs` 和 `cs`。
  3. 比较时按行优先顺序，遇到第一个不同元素即可确定结果。
  4. 两个矩阵完全相同，默认返回 `0`。
  5. 大矩阵输入输出建议使用 `scanf` / `printf`。

## Step 5 — Verification
- [ ] 通过官方样例
- [ ] 测试两个候选矩阵完全相同
- [ ] 测试唯一值位于矩阵角落
- [ ] 测试唯一值位于内部位置

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
