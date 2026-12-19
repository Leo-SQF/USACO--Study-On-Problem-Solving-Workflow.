# Daily Experiment Log
Week 10 / Day 6
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day6; simple image scaling simulation. Horizontal repeat each char K times; vertical repeat each expanded row K times. File‑IO cowsignal.in / cowsignal.out. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Read M,N,K. For each input string: build expanded_line by repeating each character K times; output expanded_line K times to file.
Selected problems for today:
‑ USACO 2016 December Bronze P3 Cow Signal

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Cow Signal 2016 Dec Bronze P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
Given M‑row N‑column character grid and scaling factor K.
Perform K‑times magnification:
1. Horizontal scale: every character in original row is repeated K times.
2. Vertical scale: each horizontally‑expanded row is printed K times.

Read data from `cowsignal.in`, write scaled result into `cowsignal.out`.

## Step 2 Algorithm Selection
Candidate1: manual character‑by‑character output without building intermediate string.
Candidate2: build expanded horizontal‑row string then print K times.
Selected algorithm: string expansion simulation
Reason: simple string manipulation, small constraints for Bronze.
Complexity: O(M*N*K²).

## Step3 Logic & Data Structure Framework
Data structure:
‑ fin / fout file streams
‑ s: original input line
‑ expanded_line: horizontally scaled line

Pseudocode:
open fin("cowsignal.in")
open fout("cowsignal.out")
read M, N, K
for i from 0 to M‑1:
    read s
    expanded_line = ""
    for each char ch in s:
        repeat K times append ch to expanded_line
    for t from 0 to K‑1:
        fout << expanded_line << '\n'
close fin
close fout

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. K = 1: output identical to input.
2. M=1 single row or N=1 single column.
3. Exact filename spelling for file‑IO.

## Step5 Verification & Reflection Modeling
Test official sample; test K=1 edge‑case.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Very straightforward string‑simulation problem; main risk is file‑IO names typo.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week10 continue exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
