# Daily Experiment Log
Week 10 / Day 1
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day1; greedy construct decision‑list made of simple if‑return rules. Each round brute‑force search valid (bit,val,output) rule among unresolved test‑cases. Mark matching unresolved test‑cases as passed. If all test‑cases resolved print OK else LIE. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Maintain tcPassed array for resolved test‑cases. In each iteration search over bit(0..n‑1), val(0/1), output(0/1). Rule valid iff: among unresolved tc, every tc with input[bit]==val has same expected output AND at least one tc matches. Apply rule, mark matching unresolved tc as passed. Repeat until no rule found. Check all tcPassed. Reset per test‑case.
Selected problems for today:
‑ Logic Program Checker

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Logic‑Program‑Checker | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
Given n‑bit binary inputs, m test cases: each test case has binary input string and expected one‑bit output.
We build a sequential decision‑list program consisting of simple rules:
`if(input[bit]==val) return output;`
Rules execute top‑to‑bottom; once a test‑case matches a rule it is done and ignored for later rules.

We repeatedly find valid if‑rule:
Looking only at unresolved test‑cases: all test‑cases satisfying `input[bit]==val` must produce same expected output; and at least one unresolved test‑case must match this condition.
If found: mark all unresolved matching test‑cases as resolved(`tcPassed=true`).
If no valid rule exists, stop.
If all m test‑cases resolved → output `OK`; else `LIE`.

## Step 2 Algorithm Selection
Candidate1: search all possible combinations of rules — exponential, infeasible.
Candidate2: greedy iterative brute‑force search one valid rule per round.
Selected algorithm: greedy round‑based brute‑force rule search
Reason: n small, enumerate all possible simple if‑clauses each iteration.
Complexity: O(rounds * n * 2 * 2 * m).

## Step3 Logic & Data Structure Framework
Data structure:
‑ `inputs`: vector<string> store binary input string for each test‑case
‑ `outputs`: vector<char> expected output bit for each test‑case
‑ `tcPassed`: vector<bool> whether test‑case is already resolved by earlier rule

Pseudocode:
Read t test‑cases
for each test‑case:
    read n, m
    read m pairs(input string, output char)
    fill tcPassed(m, false)

    while true:
        foundIfStatement = false
        for bit in 0..n‑1:
            for val in 0,1:
                for ret_out in 0,1:
                    consistent = true
                    atLeastOneInput = false
                    for tc in 0..m‑1:
                        if tcPassed[tc]: continue
                        if inputs[tc][bit] == '0'+val:
                            atLeastOneInput = true
                            if outputs[tc] != '0'+ret_out:
                                consistent = false
                    if consistent && atLeastOneInput:
                        foundIfStatement = true
                        // mark matching unresolved test‑cases as passed
                        for tc in 0..m‑1:
                            if (!tcPassed[tc] && inputs[tc][bit] == '0'+val):
                                tcPassed[tc]=true
                        break
                if foundIfStatement: break
            if foundIfStatement: break
        if (!foundIfStatement): break

    ok = true
    for tc in 0..m‑1:
        if (!tcPassed[tc]) ok = false
    print ok ? "OK" : "LIE"

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. Multiple test‑cases in one input file; reset all arrays for each solve().
2. Skip already‑passed test‑cases during rule validation.
3. Rule cannot be empty: must have `atLeastOneInput == true`.
4. Consistent check: all unresolved matching test‑cases must share identical expected output.
5. Only mark **unresolved** test‑cases when applying a rule.
6. While‑loop exits when no new if‑rule can be discovered.

## Step5 Verification & Reflection Modeling
Test sample OK case; test LIE case; test rule matches exactly one test‑case.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step‑1 correctly modeling what constitutes a valid if‑rule is main mental hurdle.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week10 continue Silver/Greedy / Simulation exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
