# Daily Experiment Log
Week 10 / Day 3
Date: ____ (YYYY‑MM‑DD)
Active modeling version: v1.0
Today's Experiment Objective: Month2 Week10 Day3; event‑driven simulation for moving cows(N/E direction). Generate potential blocking‑events for every N‑E cow pair, sort events by time. Process events chronological; skip if blocker or blocked already stopped. Record stop‑time; output Infinity if never stopped. Continue baseline timing & bug‑classification data collection.
Pre‑set hypothesis: Pairwise check N‑E cow pairs, compute intersection and arrival‑times. Create event only when one arrives strictly earlier. Sort events by time. Process in order; event valid only when both cows are still moving. ans=-1 means Infinity. Use long long for time and coordinates.
Selected problems for today:
‑ USACO 2020 December Bronze P3 Stuck in a Rut

| Problem Link | Modeling Time | Coding Time | Debug Time | Result | Bug Type |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Stuck in a Rut 2020 Dec Bronze P3 | ____ min | ____ min | ____ min | ____ | ____ |

---
## Step 1 Problem Abstraction
N cows, each starting at (x,y), moving North(y increases) or East(x increases).
Only N‑cow and E‑cow pairs can possibly block each other.
For i(N), j(E):
Intersection condition: `i.x > j.x && i.y < j.y`.
- dist_N: time for N‑cow i to reach intersection
- dist_E: time for E‑cow j to reach intersection

- dist_N < dist_E → i arrives first, blocks j; event(blocker=i, blocked=j, time=dist_E)
- dist_E < dist_N → j arrives first, blocks i; event(blocker=j, blocked=i, time=dist_N)
‑ equal arrival time: no event, pass‑through.

Collect all events, sort by time ascending.
Process each event:
If blocker is stopped OR blocked is stopped → skip this event.
Else: blocked cow stops at event.time; record ans[blocked]=time.

After processing all events:
If ans[cow]==‑1 → print `"Infinity"`, else print stop‑time.

## Step 2 Algorithm Selection
Candidate1: time‑stepping simulation — bad, coordinates large.
Candidate2: generate all potential blocking‑events, sort and process chronologically.
Selected algorithm: pairwise event generation + event‑driven simulation
Reason: N small; avoid simulating every discrete time step.
Complexity: O(N² + M log M), M number of events.

## Step3 Logic & Data Structure Framework
Data structure:
‑ Cow struct: dir, x, y, id
‑ Event struct: blocker, blocked, time
‑ ans[]: stop‑time, initialized ‑1
‑ stopped[]: boolean whether cow has been stopped

Pseudocode:
Read N
read N cows
events.clear()
for i from 0 to N‑1:
    for j from 0 to N‑1:
        if cows[i].dir == 'N' && cows[j].dir == 'E':
            xi = cows[i].x; yi = cows[i].y
            xj = cows[j].x; yj = cows[j].y
            if xi > xj && yi < yj:
                dist_N = yj - yi
                dist_E = xi - xj
                if dist_N < dist_E:
                    events.push_back({i, j, dist_E})
                else if dist_E < dist_N:
                    events.push_back({j, i, dist_N})

sort events by time ascending

fill ans with -1
fill stopped with false

for ev in events:
    if stopped[ev.blocker] || stopped[ev.blocked]:
        continue
    stopped[ev.blocked] = true
    ans[ev.blocked] = ev.time

for i from 0 to N‑1:
    if ans[i] == -1:
        print("Infinity")
    else:
        print(ans[i])
