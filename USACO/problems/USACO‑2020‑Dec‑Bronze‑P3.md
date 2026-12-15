# Problem Info
- Name: Stuck in a Rut
- Source: USACO 2020 December Bronze P3
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
We have N cows. Each cow starts at `(x,y)`, moving either North ('N', increasing y) or East ('E', increasing x).
A north‑moving cow and east‑moving cow can potentially block each other:
- Cow i moves N, cow j moves E.
- Intersection condition: `cows[i].x > cows[j].x` and `cows[i].y < cows[j].y`.
Intersection point is `(cows[i].x, cows[j].y)`.
- `dist_N`: time for N‑cow i to reach intersection = `cows[j].y − cows[i].y`
- `dist_E`: time for E‑cow j to reach intersection = `cows[i].x − cows[j].x`

Case:
1. `dist_N < dist_E`: N‑cow i arrives earlier. It will block E‑cow j. Event: blocker=i, blocked=j, event‑time = dist_E.
2. `dist_E < dist_N`: E‑cow j arrives earlier. It will block N‑cow i. Event: blocker=j, blocked=i, event‑time = dist_N.
If equal arrival time: they arrive together, no blocking.

Collect all valid blocking‑events, sort events by increasing time.
Process events in chronological order:
- Skip event if blocker is already stopped OR blocked cow is already stopped.
- Otherwise: mark `blocked` as stopped; record `ans[blocked] = ev.time`.

At end: print ans[i]; `-1` means never stopped → output `"Infinity"`.

| Item | Value |
|------|-------|
| Input | N; each cow: direction char, x, y coordinates |
| Output | For each cow: time when it gets stopped, or "Infinity" |
| Constraints | Use long long for coordinate / time values; N small, O(N²) pairwise check feasible |
| Edge cases | cows never intersect; equal arrival‑time (no block); blocker already stopped before event time; blocked already stopped by earlier event |

## Step 2 — Model
- Model type: Event‑driven simulation, pairwise collision detection, process events sorted by time
- Explanation:
Only N‑moving and E‑moving pairs can block each other; same‑direction cows never interfere.
Generate potential blocking event for every valid N‑E pair.
Sort all events by time ascending.
Process events in time order: an event only takes effect **if both blocker and blocked cow are still moving at event time**.
If valid: blocked cow stops at event‑time. Blocker continues moving.
Cows with no valid stopping event run forever (Infinity).

## Step 3 — Algorithm
- Algorithm chosen: pairwise O(N²) generate candidate events; sort events by time; chronological simulation
- Time complexity: O(N² + M log M), M ≤ N² events
- Space complexity: O(N²) for event list
- Why it fits: N small for Bronze, brute‑force pairwise checking acceptable.

## Step 4 — Implementation Notes
- Data structures used: `Cow` struct(dir,x,y,id); `Event` struct(blocker,blocked,time); `ans[]` stop‑time initialized to -1; `stopped[]` boolean array.
- Pitfalls / bugs I hit: ____
  1. Only consider pairs: one N, one E. Same direction cannot block each other.
  2. Intersection geometric condition: `i(N), j(E): i.x > j.x && i.y < j.y`.
  3. When arrival times equal: skip; no blocking event created.
  4. Event must be skipped if blocker is already stopped OR blocked is already stopped.
  5. All time / coordinate variables must be `long long` to avoid integer overflow.
  6. `ans[i]==‑1` → output string `"Infinity"`, not‑1 number.
  7. Sort events by event.time ascending.

## Step 5 — Verification
- [ ] Pass official sample input
- [ ] Test equal arrival‑time (no‑block)
- [ ] Test blocker already stopped before this event
- [ ] Test blocked already stopped by earlier event
- [ ] Test cow never gets blocked → Infinity output

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
