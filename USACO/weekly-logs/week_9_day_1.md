# Daily Experiment Log
Week 9 / Day 1
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week9 Day1; gap‑greedy problem. Round coordinates to 12‑aligned blocks, deduplicate, collect gaps between blocks. To minimize total covered length with at most K segments: remove the K‑1 largest gaps. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Map each y to block start `((y‑1)/12)*12`. Deduplicate sorted block positions. Compute gaps between consecutive blocks. Sort gaps descending, subtract largest min(K‑1,gaps.size()) gaps from `ox.back()`. Use long long for positions.
Selected problems for today:
‑ USACO 2021 February Silver P2

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 2021 Feb Silver P2 Gap Greedy | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
N stall positions given as y‑coordinate. Every stall sits inside a block of height 12, block start = `((y‑1)/12)*12`.
Collect all blocks containing stalls, deduplicate and sort.
We may use **at most K continuous vertical segments** to cover all these blocks.
Goal: minimize total covered length.

Greedy insight: original span from 0 to farthest block start = `ox.back()`.
Splitting into segments lets us skip over gaps between blocks. To minimize total length we skip the **K‑1 largest gaps**.

## Step 2 Algorithm Selection
Candidate1: brute‑force enumerate where to split segments — exponential, not feasible.
Candidate2: greedy gap removal: remove largest K‑1 gaps.
Selected algorithm: coordinate transform + deduplicate + gap greedy
Reason: classic gap‑cut greedy pattern, O(N log N) sorting.
Complexity: O(N log N).

## Step3 Logic & Data Structure Framework
Data structure:
‑ `ox`: vector of long long, rounded block starting positions
‑ `gaps`: vector storing distance between consecutive unique blocks

Pseudocode:
Read N, K
ox.clear()
for i from 0 to N‑1:
    read y
    r = ((y - 1)/12)*12
    ox.push_back(r)

sort(ox.begin(), ox.end())
ox.erase(unique(ox.begin(), ox.end()), ox.end())
m = ox.size()

gaps.clear()
for i from 1 to m‑1:
    gaps.push_back(ox[i] - ox[i‑1])

sort(gaps.rbegin(), gaps.rend())

total = ox.back()
take = min(K‑1, (int)gaps.size())
for i from 0 to take‑1:
    total -= gaps[i]

print(total)

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. K = 1: cannot remove any gap.
2. K >= number of blocks: remove all gaps.
3. Single block after deduplication, gaps vector empty.
4. Integer rounding formula `((y‑1)/12)*12` must be correct.
5. Positions and gaps use `long long`.
6. Sort gaps descending order.

## Step5 Verification & Reflection Modeling
Test official sample; test K=1; test large K; test single stall case.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step‑1 coordinate rounding and greedy insight are key.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week9 continue sweep‑line / discretization / binary‑search‑check Silver exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
