# Problem Info
- Name: Hidden Matrix
- Source: USACO 2025 January Silver P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We are given an N×N matrix `table`.
The original hidden matrix is either matrix A or matrix B.
Formula rules:
- A[i][j] = rs[i] + cs[j]
- B[i][j] = 2*(N+1) − (rs[i] + cs[j])

Where `rs[i]` = frequency count of values in row i of table
Where `cs[j]` = frequency count of values in column j of table

How to get rs and cs:
1. Count global frequency `freq[u]` for every value u inside table.
2. Find unique value `u` such that `freq[u]==1`. This u occurs exactly once in table at position (i0,j0).
3. For this (i0,j0):
    - `rs[k] = freq[ table[k][j0] ]` for every row k
    - `cs[k] = freq[ table[i0][k] ]` for every column k

Now build two candidate matrices ans[0] (A) and ans[1] (B).
Function `pick_lexmin()`: compare two matrices in row‑major order (lexicographical).
Return 0 if ans[0] is lex smaller or equal; return 1 if ans[1] is lex smaller.
Finally output the selected matrix.

| Item | Value |
|------|-------|
| Input | N; N×N integer table matrix |
| Output: | lex‑smaller of the two candidate N×N matrices |
| Constraints | N ≤ 1000; global freq array size 2001; 2‑layer answer array ans[2][N][N] |
| Edge cases | two candidate matrices are identical; unique‑value location finding; row‑major lex comparison |

## Step 2 — Model
- Model type: Matrix reconstruction, frequency counting, lexicographical comparison
- Explanation:
There exists exactly one value u that occurs exactly once in input table. Locate its cell (i0,j0).
Using column j0 to compute all rs array, using row i0 to compute all cs array.
Two possible reconstruction formulas produce two full matrices.
Pick lexicographically smaller matrix by row‑major scan and output it.

## Step 3 — Algorithm
- Algorithm chosen: frequency counting, locate singleton element, compute rs/cs, generate two matrices, lex compare.
- Time complexity: O(N²)
- Space complexity: O(N²) for table and two candidate answer matrices
- Why it fits: N ≤1000, O(N²) memory acceptable.

## Step 4 — Implementation Notes
- Data structures used:
`table[N][N]` input matrix; `freq[2001]` global value frequency;
`rs[N]` row‑parameter array; `cs[N]` column‑parameter array;
`ans[2][N][N]` store two candidate output matrices.
- Pitfalls / bugs I hit: ____
  1. Find value u with freq[u]==1, then find its coordinates (i0,j0).
  2. rs[k] = freq[ table[k][j0] ] — use column j0, for each row k.
  3. cs[k] = freq[ table[i0][k] ] — use row i0, for each column k.
  4. ans[0][i][j] = rs[i]+cs[j]; ans[1][i][j] = 2*(N+1) − rs[i] − cs[j].
  5. Lex‑compare: iterate i,j row‑major order; return index at first differing cell. If all equal return 0.
  6. Use c‑style printf / scanf for speed for N=1000 large matrix IO.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Two candidate matrices identical case
- [ ] Singleton element at corner position

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
