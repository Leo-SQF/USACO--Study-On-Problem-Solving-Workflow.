# Daily Experiment Log
Week 10 / Day 5
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day5; monotonic‑stack compute next‑greater‑element to left and right (strictly greater). Sum visible segment lengths for every position. Left pass: add i‑L+1; right pass add R‑i+1. Use long long for total answer. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: 1‑based array h. Left‑to‑right monotonic decreasing stack: pop while h[st.top()] < h[i]. If stack not empty ans += i‑L+1. Clear stack. Right‑to‑left pass: pop while h[st.top()] < h[i]; if stack not empty ans += R‑i+1. Output ans.
Selected problems for today:
‑ USACO 2022 January Silver P2 Looking Out

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Looking‑Out 2022 Jan Silver P2 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
Given height array h[1…N], for every index i:
1. Look left: find nearest element **strictly greater** than h[i] at position L. Visible segment length = `i‑L+1`. Add to total. If no such L, add zero.
2. Look right: find nearest element **strictly greater** than h[i] at position R. Visible segment length = `R‑i+1`. Add to total. If no such R, add zero.

Sum all segment lengths and output answer.
We use monotonic decreasing stack two‑pass: left‑to‑right for NGL; right‑to‑left for NGR.

## Step 2 Algorithm Selection
Candidate1: brute‑force scan left/right for each i → O(N²), too slow for N=2e5.
Candidate2: monotonic decreasing stack two‑pass next‑greater‑element.
Selected algorithm: monotonic stack next‑greater‑element
Reason: O(N) time, suitable for large N.
Complexity: O(N).

## Step3 Logic & Data Structure Framework
Data structure:
‑ h[1…N]: height array, 1‑based
‑ stack<int>: stores indices, maintain decreasing‑height order
‑ ans: long long total sum

Pseudocode:
Read N
read h[1] ... h[N]
ans = 0
stack<int> st

// left‑to‑right: next greater to left
for i from 1 to N:
    while (!st.empty() && h[st.top()] < h[i]):
        st.pop()
    if (!st.empty()):
        L = st.top()
        ans += i - L + 1
    st.push(i)

// clear stack for right pass
while (!st.empty()) st.pop()

// right‑to‑left: next greater to right
for i from N down to 1:
    while (!st.empty() && h[st.top()] < h[i]):
        st.pop()
    if (!st.empty()):
        R = st.top()
        ans += R - i + 1
    st.push(i)

print(ans)

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. No greater element on one side: stack empty → add nothing for that direction.
2. Comparison condition is strictly less `h[st.top()] < h[i]`, equal heights do NOT pop.
3. Array is 1‑based indexing.
4. Remember to clear stack between two passes.
5. ans variable must be long long to prevent overflow.
6. Segment length formulas `i‑L+1` and `R‑i+1`.

## Step5 Verification & Reflection Modeling
Test official sample; test elements with no greater neighbour; test equal‑height cases.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step‑1 getting comparison condition strictly‑greater correct is major pitfall.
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
