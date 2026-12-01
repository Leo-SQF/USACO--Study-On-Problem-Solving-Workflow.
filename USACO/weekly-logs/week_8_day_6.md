# Daily Experiment Log
Week 8 / Day 6
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week8 Day6; graph‑model transformation: cereals as vertices, cows as edges. DFS traverses cereal‑graph; classify tree‑edge / back‑edge(cycle edge). Generate special cow order; simulate cereal assignment to count hungry cows. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Build undirected graph where cereals are nodes and each cow is an edge between its two favourite cereals. DFS cereal‑nodes; tree‑edge cows added normally; back‑edge cows pushed to answer list (likely hungry). After full sequence generated simulate assignment: cow takes first free cereal from {f,s}. Count hungry cows. 1‑based indices.
Selected problems for today:
‑ USACO 2022 January Silver P3 — Cereal 2

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Cereal 2 2022 Jan Silver P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
N cows, M cereal types.
Each cow i has first‑choice cereal f[i], second‑choice s[i].
Model trick: build undirected graph:
‑ **Vertices: cereal types**
‑ **Edges: cows**, each cow connects f[i] and s[i], edge stores cow index.

Run DFS starting from each unvisited cereal vertex:
1. For each edge(cow) out of current cereal u:
    - If cow already processed: skip.
    - If neighbour cereal v is already visited: this is a back‑edge (cycle‑forming). Append cow to ans sequence, mark cow processed.
    - Else: mark cereal v visited, mark cow processed, append cow to ans, DFS(v, u).

After generating full cow‑order `ans`:
Process cows in that exact sequence:
- Try assign f[i] if unused; else try s[i] if unused; else cow is hungry.
Count hungry total. Output hungry count, then output all cow ids in ans sequence.

## Step 2 Algorithm Selection
Candidate1: Brute‑force permutation search — impossible for N up to 1e5.
Candidate2: Graph‑transformation + DFS tree/back‑edge classification, then simulate assignment.
Selected algorithm: cereal‑vertex graph DFS + post‑simulation assignment
Reason: O(N+M) linear time, fits constraints N,M ≤1e5.
Complexity: O(N+M).

## Step3 Logic & Data Structure Framework
Data structure:
‑ `adj[MAXM]`: adjacency list indexed by cereal id; stores pair(neighbour_cereal, cow_id)
‑ `vis_cereal[]`: visited flag for cereal graph‑vertices
‑ `vis_cow[]`: visited flag for cow‑edges
‑ `ans`: vector storing cow processing order
‑ `used[]`: mark whether cereal has been taken during assignment simulation

Pseudocode:
Read N, M
read f[1..N], s[1..N]
// build graph: cereal as node, cow as edge
for i from 1 to N:
    adj[f[i]].emplace_back(s[i], i);
    adj[s[i]].emplace_back(f[i], i);

fill vis_cereal, vis_cow with false
ans.clear()

for i from 1 to M:
    if not vis_cereal[i]:
        vis_cereal[i] = true
        dfs(i, -1)

// simulate assignment in ans order
fill used[1..M] = false
hungry = 0
for cow in ans:
    fi = f[cow]
    si = s[cow]
    if (!used[fi]) used[fi]=true;
    else if (!used[si]) used[si]=true;
    else hungry += 1

print(hungry)
for cow in ans:
    print(cow)

DFS(u, from_cereal):
    for each (v, cow) in adj[u]:
        if vis_cow[cow]: continue
        if vis_cereal[v]:
            // back‑edge, cycle edge
            ans.push_back(cow)
            vis_cow[cow] = true
            continue
        vis_cereal[v] = true
        vis_cow[cow] = true
        ans.push_back(cow)
        dfs(v, u)

## Step4 Boundary & Fault Tolerance Modeling
Pre‑predicted edge cases:
1. Graph has tree‑only connected‑components, no cycles.
2. Graph has cycles; back‑edge cows become hungry candidates.
3. Multiple disconnected cereal‑graph components, must loop over all cereals 1..M to start DFS.
4. Critical conceptual trap: vertices are cereals, edges are cows; do NOT swap cow/cereal as nodes.
5. Two separate visited arrays: vis_cereal(graph node), vis_cow(graph edge).
6. 1‑based for both cow ids and cereal ids.

## Step5 Verification & Reflection Modeling
Test official sample; test tree‑component; test cycle‑containing component.
Classify bug type: ____ (A/B/C/D) — fill after real testing.
Evaluate 5‑step workflow(v1.0): Step1 graph‑transformation is the major mental hurdle. Step4 points out node‑vs‑edge mix‑up trap.
Did the process catch errors early? ____

---
## Review after solving all problems
Compare predicted edge cases and real bugs: ____
Did the 5‑step modeling process help catch errors in advance? ____
Suggestions to improve the modeling workflow (save for weekly review, DO NOT modify Methodology.md today): ____

## Quick Reflection
Which step was hardest today: ____

## Tomorrow's Simple Plan
Week8 continue Silver‑level exercises; keep v1.0 workflow and timing‑bug logging.

✅ Checklist
- [x] New problem markdown added to /problems
- [x] Source code added to /solutions
- [x] This daily log saved
- [x] Git commit completed
