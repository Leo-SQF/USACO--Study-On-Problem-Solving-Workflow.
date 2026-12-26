# Problem Info
- Name: Milk Pails / Where Am I — **Where's Bessie?**
- Source: USACO 2019 December Bronze P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Fixed set of exactly 8 cows:
`{"Bessie","Buttercup","Belinda","Beatrice","Bella","Blue","Betsy","Sue"}`

Given N constraints. Each constraint says cow `a` and cow `b` must be **adjacent** in the final ordering.
We need to find the lexicographically‑smallest permutation of these 8 cows satisfying all adjacency constraints.

Approach: brute‑force all permutations using `next_permutation`.
For each permutation check every constraint pair `(a,b)`: their positions index difference must equal `1`.
The first valid permutation output immediately; `next_permutation` generates permutations in lex order so first match is lex‑min answer.

| Item | Value |
|------|-------|
| Input | N; N lines of sentence‑style input describing "a must be beside b" |
| Output | each cow name one per line, lex‑min valid permutation |
| Constraints | Exactly 8 cows → total 8! =40320 permutations, brute‑force feasible |
| Edge cases | multiple constraints; multiple valid permutations, pick lex smallest |

## Step 2 — Model
- Model type: Brute‑force permutation enumeration with next_permutation, constraint checking
- Explanation:
Only 8 distinct cows, total permutations 40320, very small.
Read each constraint pair `(a,b)` (ignore 5 filler middle words in input line).
Store constraint pairs inside a set.
Iterate permutations via `next_permutation` (generates ascending lex order).
For each permutation verify every constraint pair: two cows must be neighbours (`abs(xi‑yi)==1`).
The **first permutation satisfying all constraints** is lexicographically minimal, print and exit program.

## Step 3 — Algorithm
- Algorithm chosen: brute‑force permutation enumeration + validation
- Time complexity: O(8! * N * 8), trivial for computer
- Space complexity: O(1) fixed‑size 8‑element vector
- Why it fits: 8! is tiny; no need for graph / backtracking pruning.

## Step 4 — Implementation Notes
- Data structures used: fixed initial `vector<string> cows` list of 8 cow names; `set<pair<string,string>> cons` store adjacency constraints.
- Pitfalls / bugs I hit: ____
  1. Input format: each line has a, then five throwaway words, then b. Must read and discard 5 intermediate string tokens.
  2. `next_permutation` depends on **initial sorted order** of vector to produce lex‑order enumeration. The hard‑coded starting list must be sorted.
  3. For each constraint, scan permutation to find indices xi, yi of two cows.
  4. Check condition `abs(xi‑yi) == 1`.
  5. Once found valid permutation print and `return 0` immediately.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Multiple adjacency constraints
- [ ] Multiple valid permutations (verify lex‑smallest output)

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
