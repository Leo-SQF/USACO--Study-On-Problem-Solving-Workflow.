# Problem Info
- Name: Logic Program Checker
- Source: USACO / Contest problem (construct‑if‑rules verification)
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have n‑bit binary input strings, m test cases.
Each test case: binary input string `inputs[tc]` and expected single‑bit output `outputs[tc]`.

We try to build a decision‑list program made of **if‑rules**:
`if (input[bit] == val) return output_bit;`
Rules are checked in order; once a test case matches an if‑rule, it is resolved and ignored in later steps.

Greedy construction loop:
1. Find an if‑rule `(bit, val, ret_out)` such that:
   - Among **unresolved test cases**: every test case satisfying `input[bit]==val` must have the **same expected output**.
   - At least one unresolved test case matches this condition (`atLeastOneInput = true`).
2. If such rule is found: mark all unresolved test‑cases matching `input[bit]==val` as `tcPassed` (resolved). Repeat loop.
3. If cannot find any valid new if‑rule → exit loop.

Finally check: are **all m test‑cases resolved(tcPassed=true)**?
- All resolved → print `OK` (Elsie is truthful).
- Some unresolved → print `LIE`.

| Item | Value |
|------|-------|
| Input | t test‑cases; n m; m lines: binary‑string input, char output(0/1) |
| Output | `OK` or `LIE` |
| Constraints | small n, m; brute‑force search over (bit,val,output) triples |
| Edge cases | zero unresolved left; no valid if‑rule can be found; multiple test‑cases conflicting on same bit‑val condition |

## Step 2 — Model
- Model type: Greedy rule‑set construction / decision‑list verification
- Explanation:
We simulate building a sequential if‑then‑return decision list.
At each iteration we search for one valid if‑clause:
For currently unresolved test cases: all test cases that match `input[bit]==val` must share identical expected output.
When found, all matching unresolved test‑cases get marked as passed (handled by this rule).
Repeat until no more valid if‑clause exists.
If every test case is covered by some rule → OK, else LIE.

## Step 3 — Algorithm
- Algorithm chosen: Greedy brute‑force search for valid (bit,val,output) rule in each round
- Time complexity: O(rounds × n × 2 × 2 × m). n,m small, feasible.
- Space complexity: O(n*m) store inputs, outputs, tcPassed array.
- Why it fits: n is small; brute‑force enumerate all possible simple if‑clauses each iteration.

## Step 4 — Implementation Notes
- Data structures used: `inputs[]` binary‑string per test‑case; `outputs[]` expected output char; `tcPassed[]` boolean whether test‑case already resolved by earlier rule.
- Pitfalls / bugs I hit: ____
  1. Skip test‑cases where `tcPassed[tc]==true`; they are already handled by previous rules.
  2. Condition `consistent`: all unresolved tc with `inputs[tc][bit] == '0'+val` must have same expected output `'0'+output`.
  3. `atLeastOneInput`: rule must match at least one unresolved test‑case, cannot pick empty rule.
  4. Once valid rule found: mark **only unresolved** test‑cases satisfying bit==val as tcPassed=true.
  5. Outer infinite while‑loop terminates when `foundIfStatement == false`.
  6. Multiple test‑cases per input file (t test‑cases); reset all arrays for each `solve()`.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test case output OK: all test‑cases can be covered by if‑rules
- [ ] Test case output LIE: some test‑cases cannot be covered
- [ ] Test rule matches exactly one test‑case

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
