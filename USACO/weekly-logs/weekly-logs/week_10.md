# Weekly Log Template

<!-- One copy per week. Save as:
  weekly-logs/2026‑12‑20‑week.md   (use the Sunday date of that week)
Copy the whole file, fill it in, and commit at end of the week. -->

## Week of `2026‑12‑20` (Week 10 / 16)

### Goals for this week
- [x] Practice simulation‑style problems: rule‑based simulation, geometric event‑driven simulation, string simulation
- [x] Practice graph / grid BFS connected‑component, compute derived metrics(area,perimeter)
- [x] Master monotonic‑stack pattern for next‑greater‑element problems
- [x] Reinforce prefix‑sum pattern: multi‑dimension / multi‑frequency prefix‑sum for range‑count queries
- [x] Follow v1.0 five‑step modeling workflow; record timing, edge‑case analysis before coding

### Problems attempted
| Problem | Source | Status | Time | Model type | Notes |
|---------|--------|--------|------|------------|-------|
| Logic‑Program‑Checker | Custom contest | ____ | ____min | Greedy brute‑force rule‑search | Iteratively find valid if‑rules for decision‑list |
| 2018 Feb Bronze P3 Log Validation | USACO Bronze | ____ | ____min | Constraint‑based array simulation | Apply segment constraints, detect conflicting log entries |
| Stuck in a Rut 2020 Dec Bronze P3 | USACO Bronze | ____ | ____min | Event‑driven geometric simulation | Generate candidate collision‑events, process sorted‑time order |
| Ice Perimeter 2019 Jan Silver P2 | USACO Silver | ____ | ____min | Grid BFS connected‑component | Compute area and perimeter for each region; tie‑break rule |
| Looking‑Out 2022 Jan Silver P2 | USACO Silver | ____ | ____min | Monotonic‑stack next‑greater‑element | Two‑pass strictly‑greater stack, sum visible lengths |
| Cow Signal 2016 Dec Bronze P3 | USACO Bronze | ____ | ____min | String simulation / image scaling | Horizontal + vertical character magnification, file IO |
| 2015 Dec Silver P3 Multi‑prefix‑sum | USACO Silver | ____ | ____min | Multiple frequency prefix‑sum | O(1) range frequency queries for three possible values |

### Workflow check
- Which step took the longest? `Edge‑case analysis and getting comparison‑conditions correct(stack / geometry / rule‑validation)`
- Did I skip any step? `Occasionally rushed step‑4 boundary analysis for straightforward bronze simulation problems`
- Rating of workflow this week (1–10): `7`

### Algorithm / pattern learned this week
- `Greedy rule‑search: iteratively find valid simple rules to cover test‑cases`
- `Event‑driven simulation: generate all candidate events, sort by time, process chronologically; skip invalid events when actors already changed state`
- `Grid BFS connected‑component: compute composite metrics (area, perimeter); avoid DFS stack overflow on large grid`
- `Monotonic decreasing stack for next‑strictly‑greater‑element; two‑pass left‑to‑right / right‑to‑left`
- `Multi‑frequency prefix‑sum: maintain several separate prefix arrays for range‑count queries, answer each query O(1)`
- `File‑IO simulation problem: pay attention to exact filename spelling`

### Problems / blockers
- Easy to mix‑up comparison condition (`<` / `<=`, strict vs non‑strict) in monotonic‑stack and geometry‑event logic
- Off‑by‑one index bugs (1‑based vs 0‑based) appear frequently in prefix‑sum, BFS, stack problems
- Event‑driven simulation: forget to skip event when blocker/blocked has already changed state
- Large input size: forget fast‑IO leading to TLE on prefix‑sum / query problems
- Simulation‑type problems have many small boundary conditions easy to overlook

### Next week's plan
- [ ] Work on two‑pointer / sliding‑window classic silver‑level problems
- [ ] More practice on 1D‑DP and simple interval‑DP
- [ ] Continue enforcing step‑4 boundary modeling, write explicit edge‑cases before writing code
- [ ] Maintain v1.0 workflow, timing and bug‑classification logging

---

## Weekly Summary (to fill at month end)

| Metric | This week | Cumulative |
|--------|-----------|------------|
| Problems attempted | 7 | |
| Problems solved | | |
| Solve rate | | |
| Avg time to solve | | |
| Confidence (1–10) | | |
