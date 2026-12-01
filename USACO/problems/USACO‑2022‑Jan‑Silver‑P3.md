# Problem Info
- Name: Cereal 2
- Source: USACO 2022 January Silver P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have N cows and M types of cereal.
Each cow has two preferred cereal types `f[i]` (first choice), `s[i]` (second choice).
We build an undirected graph: vertices = cereal types. Each cow is an edge connecting its two cereals `f[i] ↔ s[i]`, edge stores cow index.

We perform DFS over cereal‑vertex graph:
- `vis_cereal[]`: whether cereal vertex is visited
- `vis_cow[]`: whether cow‑edge has been processed
- `ans`: stores processing order of cows

DFS rule:
Iterate edges(cows) from current cereal vertex `u`.
If cow already processed → skip.
If neighbour cereal `v` is already visited: this edge is a back‑edge (cycle‑forming extra edge). Push cow to ans, mark cow processed (this cow will end up hungry).
Else: mark cereal `v` visited, mark cow processed, push cow to ans, recurse DFS(v, u).

After DFS for all cereal components, iterate cow list in `ans` order:
Assign cereal to cow: take first choice if free; else take second choice if free; else cow becomes hungry.
Count total hungry cows and output hungry count, then output the cow processing sequence stored in ans.

| Item | Value |
|------|-------|
| Input | N M; N lines f[i] s[i]; cow 1‑based, cereal 1‑based |
| Output | number of hungry cows; then print permutation of all N cow indices |
| Constraints | N,M ≤ 1e5; adjacency‑list graph on cereal vertices |
| Edge cases | tree‑component; cycle‑component; multiple disconnected graph components; all cows get cereal; many hungry cows |

## Step 2 — Model
- Model type: Graph build (cow as edge, cereal as vertex), DFS tree‑back‑edge classification, simulate assignment in DFS‑output order
- Explanation:
Model transformation: treat cereals as graph nodes, each cow as an undirected edge between its two favourite cereals.
1. DFS traverses cereal‑vertices. Tree‑edges are added normally into answer list. Back‑edges (to already‑visited cereal) are also appended to answer; these correspond to cows that will be starved.
2. After obtaining this special ordering of all cows, simulate assignment sequentially in that order: cow takes first available of its two cereals; if both taken → hungry.
3. Output hungry count and the cow order.

## Step 3 — Algorithm
- Algorithm chosen: Build cereal‑vertex / cow‑edge undirected graph, DFS to generate cow sequence; simulate cereal assignment.
- Time complexity: O(N+M), linear graph traversal
- Space complexity: O(N+M) adjacency list, visited arrays, answer vector
- Why it fits: N,M up to 1e5, linear DFS works; graph model transforms cereal‑choice problem into tree/cycle graph problem.

## Step 4 — Implementation Notes
- Data structures used: `adj[]` adjacency list on cereal index; each entry pair(neighbour_cereal, cow_id); `vis_cereal[]` mark cereal node visited; `vis_cow[]` mark cow‑edge processed; `ans` stores cow processing order; `used[]` mark cereal already taken.
- Pitfalls / bugs I hit: ____
  1. **Graph model**: vertices = cereals, edges = cows, not the other way around.
  2. Two separate visited arrays: `vis_cereal` for graph‑nodes(cereal), `vis_cow` for graph‑edges(cows).
  3. Back‑edge detection: neighbour cereal `v` already visited, but cow‑edge not processed → push cow into ans as hungry‑cow candidate, mark vis_cow. Do NOT recurse.
  4. 1‑based indexing for cows (1…N) and cereals (1…M).
  5. After DFS completes, simulate assignment in ans sequence order, use `used[]` to track taken cereals.
  6. M can be up to 1e5+10; adj array size must be large enough.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test tree‑only component
- [ ] Test graph containing cycles (back‑edges produce hungry cows)
- [ ] Multiple disconnected cereal components

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
