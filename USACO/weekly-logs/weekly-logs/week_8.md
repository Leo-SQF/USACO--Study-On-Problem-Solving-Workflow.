# Weekly Log Template

<!-- One copy per week. Save as:
  weekly-logs/YYYY-MM-DD-week.md   (use the Sunday date of that week)
Copy the whole file, fill it in, and commit at end of the week. -->

## Week of `2026-12-06` (Week 8 / 16)

### Goals for this week
- [x] Learn interval counting, difference array, contribution method
- [x] Practice greedy proof / counterexample construction
- [x] Avoid O(n²) brute force for pair-counting problems
- [x] Fix overflow bugs (use long long for counting answers)

### Problems attempted
| Problem | Source | Status | Time | Model type | Notes |
|---------|--------|--------|------|------------|-------|
| Interval pair counting | Self training (USACO Silver) | Solved | 90min | Interval + difference + contribution | Edge case on equal endpoints; brute force TLE |
| USACO 2022 Feb Silver P1 | USACO Silver | Solved | 75min | Greedy | First greedy idea invalid; built counterexample |
| Grid selection greedy thinking problem | Self training | Unsolved | 60min | Greedy / DP | Two intuitive greedy strategies both have counterexamples, can't greedy |

### Workflow check
- Which step took the longest? `Verifying greedy correctness and constructing counterexamples`
- Did I skip any step? `Sometimes jumped to coding before proving greedy; now enforced counterexample test before writing code`
- Rating of workflow this week (1–10): `7`

### Algorithm / pattern learned this week
- `Contribution method: count each element's contribution instead of enumerating all O(n²) pairs`
- `Difference array for interval add / coverage statistics`
- `Greedy validation workflow: conjecture → small test → counterexample search → exchange argument proof`
- `Sort intervals by left / right endpoint as preprocessing for scan`

### Problems / blockers
- Easy to misjudge boundary when l == r in interval counting, causing duplicate or missing counts
- Hard to quickly come up with counterexamples for greedy hypotheses
- Off-by-one errors on diff[r+1], out of bounds
- Often forget to set answer variable to long long, leading to integer overflow

### Next week's plan
- [ ] Learn coordinate discretization + sweep line
- [ ] Train binary search on answer with greedy check (common silver pattern)
- [ ] Build fixed template for sweep line & discrete
- [ ] Keep the rule: test at least two small counterexamples before coding greedy

---

## Weekly Summary (to fill at month end)

| Metric | This week | Cumulative |
|--------|-----------|------------|
| Problems attempted | 3 | |
| Problems solved | 2 | |
| Solve rate | 66.7% | |
| Avg time to solve | 82.5min | |
| Confidence (1–10) | 6 | |

