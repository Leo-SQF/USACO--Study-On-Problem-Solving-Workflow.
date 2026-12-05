# Daily Experiment Log
Week 9 / Day 2
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week9 Day2; number‑theory problem on coprime numbers modulo n. Collect numbers 1…n‑1 coprime with n; compute product modulo n; if product≠1 remove that product value from list so remaining product mod n equals 1. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Collect i where gcd(i,n)=1. Compute prod = product(i) mod n. If prod != 1 erase prod from good list. Output size and list. Use long long for modular multiplication.
Selected problems for today:
‑ Codeforces 1514C Product 1‑Modulo‑n

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| CF‑1514‑C | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
Given n. Take all integers `1 ≤ i ≤ n‑1` satisfying `gcd(i,n)=1`.
We want a subset such that product of subset ≡ 1 (mod n).
Group‑theory property: either product of all coprimes ≡1 (mod n), or product = p≠1. In the latter case deleting p yields product ≡ 1 (mod n).
Output subset size and elements.

## Step 2 Algorithm Selection
Candidate1: brute‑force subset search — impossible, exponential.
Candidate2: Use group‑theory observation, simple linear scan + gcd + conditional element removal.
Selected algorithm: linear scan, gcd filter, modular product, conditional erase element
Reason: mathematical observation avoids any complex search; O(n log n) acceptable for n ≤ 1e6.
Complexity: O(n log n).

## Step3 Logic & Data Structure Framework
Data structure:
‑ `good`: vector storing numbers coprime with n
‑ `prod`: long long for modular product
‑ Euclidean gcd helper function

Pseudocode:
Read n
good.clear()
prod = 1
for i from 1 to n‑1:
    if gcd(i, n) == 1:
        good.push_back(i)
        prod = (prod * i) % n

if prod != 1:
    create new vector nxt
    for x in good:
        if x != prod:
            nxt.push_back(x)
    good = nxt

print(good.size())
for x in good:
    print(x, end=' ')
print('\n')

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. n = 2: small boundary case.
2. prod == 1: keep all elements, do not delete anything.
3. prod != 1: must remove exactly value prod from list.
4. Multiplication overflow risk: prod must be long long and take modulo n each step.
5. Loop runs i = 1 … n‑1 (exclude n).

## Step5 Verification & Reflection Modeling
Test sample n=2; test cases requiring erase / no erase.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step‑1 mathematical observation is main difficulty; implementation straightforward.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week9 continue number‑theory / greedy / silver‑level exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
