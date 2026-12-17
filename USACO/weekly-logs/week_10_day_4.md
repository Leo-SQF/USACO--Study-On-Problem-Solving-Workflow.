# Daily Experiment Log
Week 10 / Day 4
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day4; connected‑component BFS on grid. Compute area and perimeter for each ice region. Select component with maximum area; tie‑break by minimal perimeter. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Scan grid, BFS unvisited '#'. area++ for each cell. For each cell count four‑direction in‑grid '#' neighbors; peri += (4‑neighbor). Update best: larger area replace; equal‑area take smaller perimeter. 0‑based grid.
Selected problems for today:
‑ USACO 2019 Jan Silver P2 Ice Perimeter

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Ice Perimeter 2019 Jan Silver P2 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
n×n网格，`#`代表冰块，`.`为空。四连通`#`构成一个冰块区域。
每个单元格贡献周长：`4 − 四邻域内冰块邻居数量`。
- area：区域内`#`单元格总数
- peri：区域总周长

目标：选出面积最大的区域；若多个区域面积相等，取周长最小的。输出该区域的面积与周长。

## Step 2 Algorithm Selection
Candidate1: DFS — risk stack overflow for large n=1000.
Candidate2: Iterative BFS connected‑component.
Selected algorithm: BFS connected‑component
Reason: O(n²), safe for n up to 1000, no recursion stack risk.
Complexity: O(n²).

## Step3 Logic & Data Structure Framework
Data structure:
‑ grid: vector<string>
‑ vis: 2‑D boolean visited array
‑ dx[], dy[] four direction offset
‑ queue<pair<int,int>> for BFS

Pseudocode:
Read n
read n lines into grid
initialize vis all false
best_area = 0, best_peri = 0

for i from 0 to n‑1:
    for j from 0 to n‑1:
        if grid[i][j] == '#' and not vis[i][j]:
            q.clear()
            q.push({i,j})
            vis[i][j] = true
            area = 0
            peri = 0
            while q not empty:
                (x,y) = q.front(); q.pop()
                area += 1
                neighbor = 0
                for each four direction d:
                    nx = x+dx[d], ny = y+dy[d]
                    if 0<=nx<n and 0<=ny<n and grid[nx][ny] == '#':
                        neighbor += 1
                        if not vis[nx][ny]:
                            vis[nx][ny]=true
                            q.push({nx,ny})
                peri += 4 - neighbor
            // update global best
            if area > best_area:
                best_area = area
                best_peri = peri
            else if area == best_area:
                if peri < best_peri:
                    best_peri = peri

print(best_area, best_peri)
