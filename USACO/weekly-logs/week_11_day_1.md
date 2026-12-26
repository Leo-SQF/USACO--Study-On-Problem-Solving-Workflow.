# Daily Experiment Log
Week 10 / Day 8
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day8; brute‑force permutation with next_permutation. Exactly 8 cows, check adjacency constraints; first valid permutation is lex‑minimum. Skip five filler words on each input constraint‑line. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Initialize sorted 8‑cow vector. Read N constraints, discard 5 middle tokens, store pair(a,b). Loop next_permutation. For each permutation check all constraints: abs(index(a)-index(b)) ==1. Output first valid permutation and exit.
Selected problems for today:
‑ USACO 2019 December Bronze P3 Where's Bessie

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Where's Bessie 2019 Dec Bronze P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
There are exactly eight fixed‑named cows.
N constraints: cow a and cow b must sit adjacent to each other.
Input lines are natural‑language sentences: a [5 useless words] b.
Enumerate permutations in lexicographic order.
Find the lex‑smallest ordering where every constrained pair are neighbours. Print each cow name one per line.

## Step 2 Algorithm Selection
Candidate1: custom backtracking / graph‑based search for valid permutation.
Candidate2: brute‑force `next_permutation` over all 8! permutations.
Selected algorithm: brute‑force permutation enumeration
Reason: 8! = 40320 is extremely small, brute force is simplest code.
Complexity: O(8! * N * 8).

## Step3 Logic & Data Structure Framework
Data structure:
‑ cows: hard‑coded sorted vector of eight cow names
‑ cons: set of string‑pair adjacency constraints

Pseudocode:
Initialize cows vector with the 8 sorted cow names
Read N
cons.clear()
for i in 0..N‑1:
    read a
    for j in 0..4: read t // discard five filler tokens
    read b
    cons.insert({a,b})

do {
    ok = true
    for each (x,y) in cons:
        find xi = index of x in cows
        find yi = index of y in cows
        if abs(xi‑yi) != 1:
            ok = false
            break
    if ok:
        print every string in cows line‑by‑line
        return 0
} while(next_permutation(cows.begin(), cows.end()))
