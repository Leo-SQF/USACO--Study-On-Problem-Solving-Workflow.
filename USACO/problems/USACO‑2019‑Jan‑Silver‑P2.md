# Problem Info
- Name: Ice Perimeter
- Source: USACO 2019 January Silver P2
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given n‑by‑n grid. `'#'` represents ice cell, `'.'` empty.
Connected ice cells (4‑direction adjacency) form one region.
For each connected region:
- `area`: number of `#` cells in region
- `peri`: total perimeter. One cell contributes `4 − neighbor_count` to perimeter, where `neighbor_count` is number of 4‑adjacent ice cells inside grid.

Goal: find region with **maximum area**. If multiple regions tie for max area, pick the one with **smallest perimeter**.
Output best_area and best_peri.

| Item | Value |
|------|-------|
| Input | n; n lines of grid consisting of '#' and '.' |
| Output | best_area best_peri |
| Constraints | n ≤ 1000; BFS for connected‑component; 0‑based grid |
| Edge cases | single‑cell region; multiple regions with equal max‑area; grid full of '.'; grid full of '#' |

## Step 2 — Model
- Model type: Connected‑component BFS, compute area and perimeter for each component
- Explanation:
Loop over every grid cell. When find unvisited `'#'`, start BFS for this connected component.
- `area`: increment by one for every cell visited in component.
- For each cell in component: count how many four‑direction neighbours are also `'#'` inside grid. Add `4‑neighbor` to perimeter.
Update global best:
1. If current area > best_area → overwrite best_area, best_peri.
2. If area == best_area → choose smaller perimeter.

## Step 3 — Algorithm
- Algorithm chosen: Multi‑source BFS for connected components
- Time complexity: O(n²), each cell visited exactly once
- Space complexity: O(n²) for grid, visited, queue
- Why it fits: n ≤ 1000, BFS linear in grid size.

## Step 4 — Implementation Notes
- Data structures used: `grid[]` string grid; `vis[][]` visited boolean matrix; dx, dy four‑direction offset; queue for BFS.
- Pitfalls / bugs I hit: ____
  1. Grid 0‑based indices, boundary check `0 ≤ nx < n, 0 ≤ ny < n`.
  2. Count `neighbor` only for in‑bounds `'#'` cells. Perimeter contribution per cell = `4‑neighbor`.
  3. Update rule: larger area wins; equal area take smaller perimeter.
  4. Mark `vis` when enqueuing, not when popping.
  5. Ignore '.' cells.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test single‑cell region (area=1, peri=4)
- [ ] Multiple components with same max area (select minimal perimeter)
- [ ] All dots edge‑case

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
