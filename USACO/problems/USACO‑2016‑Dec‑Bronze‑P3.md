# Problem Info
- Name: Cow Signal
- Source: USACO 2016 December Bronze P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given M rows, N columns input signal grid composed of characters. Scale the picture by factor K:
1. **Horizontal scaling**: every character in a line is repeated K times.
2. **Vertical scaling**: each expanded line is printed K times.

Read input from file `cowsignal.in`, write output to `cowsignal.out`.

| Item | Value |
|------|-------|
| Input | M N K; M lines of string of length N |
| Output | scaled grid after K‑times magnification |
| Constraints | small bronze constraints; file‑IO with ifstream / ofstream |
| Edge cases | K=1 (no scaling); M=1 or N=1 |

## Step 2 — Model
- Model type: String simulation / image scaling
- Explanation:
For each original input row string:
1. Expand each character K times horizontally to build one expanded‑line string.
2. Output this expanded‑line K times to achieve vertical scaling.

## Step 3 — Algorithm
- Algorithm chosen: straightforward string expansion simulation
- Time complexity: O(M*N*K²)
- Space complexity: O(N*K) for expanded line string
- Why it fits: Bronze problem, input size small, brute‑force string copy is acceptable.

## Step 4 — Implementation Notes
- Data structures used: input string `s`; `expanded_line` for horizontally enlarged row; file streams `fin`, `fout`.
- Pitfalls / bugs I hit: ____
  1. File names exact: `"cowsignal.in"` / `"cowsignal.out"`.
  2. Horizontal: each character repeated K times to make expanded_line.
  3. Vertical: print expanded_line K separate lines.
  4. Remember close fin / fout (optional in practice but good habit).

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test K=1 (no change to image)
- [ ] Test single‑row / single‑column input

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip any step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
