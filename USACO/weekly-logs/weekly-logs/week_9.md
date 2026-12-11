# Weekly Log Template

<!-- One copy per week. Save as:
  weekly-logs/2026‑12‑13‑week.md   (use the Sunday date of that week)
Copy the whole file, fill it in, and commit at end of the week. -->

## Week of `2026‑12‑13` (Week 9 / 16)

### Goals for this week
- [x] Practice gap‑greedy pattern for segment‑split problems
- [x] Work through number‑theory problems: coprime group property, divisor‑sum with modular geometric series
- [x] Practice brute‑force parameter enumeration simulation
- [x] Implement turn‑based two‑state linear dynamic programming
- [x] Boolean unbounded knapsack plus special‑operation post‑processing
- [x] Keep v1.0 5‑step modeling workflow, record timing & bug classification

### Problems attempted
| Problem | Source | Status | Time | Model type | Notes |
|---------|--------|--------|------|------------|-------|
| Gap Greedy (paint barn) | USACO 2021 Feb Silver P2 | ____ | ____min | Gap‑removal greedy | Sort gaps descending, remove largest K‑1 gaps |
| Product Modulo n | Codeforces 1514C | ____ | ____min | Number‑theory / multiplicative group | Remove single element when product ≠ 1 mod n |
| Sigma(A^B) divisor sum | Self practice | ____ | ____min | Number‑theory, trial division, mod geometric series | Special‑case p ≡ 1 mod MOD to avoid division‑by‑zero |
| Berry Picking | USACO 2020 Jan Silver P2 | ____ | ____min | Brute‑force parameter enumeration + simulation | Enumerate bucket‑size x within small bound |
| Mortal Kombat Tower | Codeforces Div2‑C | ____ | ____min | Two‑state linear DP game‑turn | State stores whose turn comes next, easy to misinterpret |
| Feast | USACO 2015 Dec Gold P1 | ____ | ____min | Boolean unbounded knapsack + prefix‑max | At most one allowed halving special operation |

### Workflow check
- Which step took the longest? `Understanding mathematical observation / state definition for DP and number‑theory problems`
- Did I skip any step? `Occasionally jumped to coding before fully enumerating edge‑cases in step4`
- Rating of workflow this week (1–10): `7`

### Algorithm / pattern learned this week
- `Gap greedy: split into K segments → discard K‑1 largest gaps to minimize covered length`
- `Modular number‑theory: multiplicative group property; divisor‑sum σ(n) multiplicative formula; geometric‑series sum under prime modulus, handle p ≡ 1 mod MOD special‑case`
- `Brute‑force parameter enumeration: when search‑space bound is small, simulate every candidate parameter`
- `Turn‑based DP: state stores whose turn is next, not who has just acted`
- `Boolean unbounded knapsack + prefix‑max array for fast range‑maximum query; handle one special post‑processing operation`

### Problems / blockers
- Number‑theory: easy to forget special‑case for p ≡ 1 mod MOD leading to division‑by‑zero
- DP state semantics easy to misread (mix‑up “next‑turn” vs “previous‑actor”)
- Modular arithmetic: forgetting `+MOD` before modulo can produce negative intermediate values
- Brute‑force simulation problems: many small boundary details to track, easy to omit one edge‑case
- Tendency to rush step‑4 boundary modeling when problem statement seems straightforward

### Next week's plan
- [ ] More classic Silver / Gold DP problems (knapsack variants, interval DP)
- [ ] Train two‑pointer / sliding‑window pattern
- [ ] Enforce writing at least two explicit edge‑cases during step‑4 before coding
- [ ] Continue using v1.0 workflow, maintain timing‑bug logging

---

## Weekly Summary (to fill at month end)

| Metric | This week | Cumulative |
|--------|-----------|------------|
| Problems attempted | 6 | |
| Problems solved | | |
| Solve rate | | |
| Avg time to solve | | |
| Confidence (1–10) | | |
