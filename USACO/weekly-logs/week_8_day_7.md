# Daily Experiment Log
Week 8 / Day 7
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week8 Day7; directed‑graph transitive‑closure using bitset‑optimized Floyd‑Warshall. Invert preference list to rank table, build initial reachability bitset, compute closure, scan preference list for first valid g satisfying reach[g][u]. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Build rk rank lookup table. Initial reach[i][j] true when rk[i][j] ≤ rk[i][i]. Bitset Floyd‑Warshall transitive closure. For each u scan pref list top‑down, output first g where reach[g][u] is set. Nodes 1‑based, N ≤500.
Selected problems for today:
‑ USACO 2022 February Silver P1

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 2022 Feb Silver P1 Preference & Transitive Closure | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
N cows, each cow u has a full ranked preference list over all cows.
`rk[u][g]` = rank position of cow g in u’s preference list (smaller = more preferred).

Construct directed edge i → j: j appears in i’s preference list at or before the position where i ranks itself (`rk[i][j] ≤ rk[i][i]`).

Compute transitive closure for this directed graph: `reach[i][j]` = i can reach j via zero‑or‑more edges.

For each cow u: go through u’s preference list from most‑liked to least‑liked, output **the first cow g such that g can reach u (`reach[g][u] == true`)**.

## Step 2 Algorithm Selection
Candidate1: DFS per node for transitive closure — O(N(N+E)), works but bitset Floyd is cleaner for dense graph N=500.
Candidate2: Bitset‑optimized Floyd‑Warshall transitive‑closure.
Selected algorithm: bitset Floyd‑Warshall transitive closure
Reason: Dense directed graph, bitset bitwise‑OR reduces effective complexity O(N³ / 64), fits N=500.
Complexity: O(N³ / w), w=64.

## Step3 Logic & Data Structure Framework
Data structure:
‑ `pref[u][k]`: u‑th cow’s k‑th preference
‑ `rk[u][g]`: rank of cow g for cow u (inverted preference table)
‑ `bitset<MAXN> reach[MAXN]`: reachability bitset

Pseudocode:
Read N
for u from 1 to N:
    for k from 1 to N:
        read pref[u][k]
        g = pref[u][k]
        rk[u][g] = k

// build initial direct reach
for i from 1 to N:
    limit = rk[i][i]
    for j from 1 to N:
        if rk[i][j] <= limit:
            reach[i].set(j)

// bitset Floyd‑Warshall transitive closure
for k from 1 to N:
    for i from 1 to N:
        if (reach[i][k]) {
            reach[i] |= reach[k];
        }

// find answer for each u
for u from 1 to N:
    for k from 1 to N:
        g = pref[u][k]
        if (reach[g][u]) {
            cout << g << '\n';
            break;
        }
