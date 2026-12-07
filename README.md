
# RideBid: A Negotiated Ride-Hailing Simulator

RideBid is a ride-hailing engine in the style of inDrive, built for the *Data Structures and Business Applications* semester project. The passenger proposes a fare, drivers accept it or counter-offer, and the passenger picks the bid they like best.

The city is a weighted road graph: intersections are nodes, roads are edges, and each edge weight is a travel time of 1 to 10 minutes. Every business problem in the system is solved with a data structure or graph algorithm written from scratch: linked lists, a stack, a queue, a binary heap, a BST, an order-statistic BST, an N-ary tree, an adjacency-list graph, BFS and Dijkstra.

A tick-based simulator stress-tests the engine in two scenarios. Benchmarks compare each key structure against a naive baseline.

---

## Contents

- [Features and data structures](#features-and-data-structures)
- [Team and code ownership](#team-and-code-ownership)
- [Setup](#setup)
- [How to run](#how-to-run)
- [Command-line interface](#command-line-interface)
- [Design decisions](#design-decisions)
- [Simulation](#simulation)
- [Benchmarks](#benchmarks)
- [Testing](#testing)
- [Ground rules compliance](#ground-rules-compliance)
- [Project structure](#project-structure)
- [Not included](#not-included)

---

## Features and data structures

| Module | What it does | Structure used | Cost of key operations |
|---|---|---|---|
| **M1** City graph and zones | Grid-like city (about 200 nodes), add/remove intersections and roads, close/reopen roads, roll up stats from zone to district to city, BFS reachability and connected components | Adjacency list (dict of dicts), N-ary tree, dict for node-to-zone lookup, own queue for BFS | Zone lookup O(1), BFS O(V + E), roll-up O(number of tree nodes) |
| **M2** Routing and nearby drivers | Route and ETA between two nodes; nearby search that stops at a time limit T; k closest drivers with early exit | Dijkstra on our own min-heap (with decrease-key), dict from node to drivers standing there | Route O((V + E) log V); nearby search only explores nodes within T minutes |
| **M3** Request board | Open requests ranked by `offer + 10 * waited_ticks - 5 * nearest_driver_eta`, so old requests are not starved | Max-heap with an index map (request id to heap position) | push, remove, update key O(log n); re-scoring all keys each tick O(n log n) |
| **M4** Bidding and counter-offers | Bids with a price and ETA, one passenger counter per driver, withdraw, accept; views sorted by price, ETA, rating or weighted score | Four BSTs per request (one per view) and a dict from (request_id, driver_id) to bid | Add or withdraw O(log b) average per tree; switching views is an in-order walk, no rebuild |
| **M5** Expiry | Requests expire after their own time limit, bids after a fixed shorter limit (5 ticks) | Min-heap for requests, FIFO queue for bids | Per expired item: O(log n) for the heap, O(1) for the queue |
| **M6** Fare suggestion | Suggested fare is the median of the last 50 accepted fares in the same zone and 5-minute route bucket; falls back to `50 + 20 * minutes` | Two heaps (max-heap low half, min-heap high half) per (zone, bucket), plus a queue for the sliding window | Insert O(log n), median O(1) |
| **M7** Ratings and leaderboard | Average rating, rank ("2nd of 8"), percentile, top 10, k-th best driver | Order-statistic BST keyed by `(-rating, driver_id)`; every node stores its subtree size | rank, kth, count in range O(height) |
| **M8** Trip lifecycle and history | States REQUESTED, BIDDING, ACCEPTED, EN_ROUTE, IN_PROGRESS, COMPLETED, CANCELLED, EXPIRED; invalid transitions are rejected; history newest first, page by page, jump to a trip by ID | Dict-based state machine, singly linked list of events per trip, doubly linked list of trips per user with a dict index | Transition O(1), page O(page x size), jump to trip O(1) |
| **M9** Cancellation and undo | Free cancel inside 2 ticks after acceptance, later cancels count against the canceller; admin can undo the last N reversible actions (cancel, close road, reopen road, online/offline) | Stack of `Action` objects, each with `apply()` and `undo()` | push and pop O(1) |
| **M10** CLI | Act as a passenger, a driver or the admin | Command dispatcher over the engine | |

BST costs are average-case. A BST built from sorted keys degenerates to a linked list with height n. The benchmark below shows this on purpose.

---

## Team and code ownership

All code is in one file, `ridebid.py`. It is split into three sections, and each section starts with a `# Person:` comment.

| Section | Owner | Contents |
|---|---|---|
| `# Person: 1` | Structures and graph lead | `ListNode`, `Stack`, `Queue`, `SinglyLinkedList`, `DoublyLinkedList`, `Heap`, `BST`, `OrderStatisticBST`, `TreeNode` (N-ary tree), `Graph`, BFS (`bfs_order`, `bfs_reachable`, `connected_components`), Dijkstra (`dijkstra`, `shortest_path`, `search_targets`), `City`, `generate_city`, graph demo |
| `# Person: 2` | Ride engine lead | `Driver`, `Passenger`, `Trip`, `Bid`, `Action`, `RunningMedian`, `RideSystem` (board, bidding, expiry, fare suggestion, leaderboard, lifecycle, history, cancellation, undo, zone stats), `RideCLI`, demo data and the scripted CLI demo |
| `# Person: 3` | Simulation, benchmarks and testing lead | `Simulator` (normal and rush hour), metrics report, `check_invariants`, naive baselines, three benchmarks, matplotlib charts, 34 unit, scenario and integration tests, `main()` |

---

## Setup

Requirements:

- Python 3.10 or later
- `matplotlib`, used only to draw the benchmark and simulation charts

```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install matplotlib
```

Everything else is from the Python standard library: `random`, `time`, `math`, `unittest`, `io`, `contextlib` and `sys`.

---

## How to run

| Command | What it does |
|---|---|
| `python ridebid.py` | Full run: graph and Dijkstra demo, scripted CLI session, both simulations, benchmarks with charts, then all tests |
| `python ridebid.py cli` | Interactive command-line interface on the demo city (8 drivers, 5 passengers) |
| `python ridebid.py simulate` | Runs the normal and rush hour scenarios and draws `simulation.png` |
| `python ridebid.py bench` | Runs the three benchmarks and draws `benchmarks.png` |
| `python ridebid.py test` | Runs all 34 tests; the exit code is 0 when everything passes |
| `python -m unittest ridebid -v` | Same tests through the standard unittest runner |

Coverage (optional, needs `pip install coverage`):

```bash
coverage run ridebid.py test
coverage report -m
```

**Jupyter notebook.** The course asks for a `.ipynb`. Paste each `# Person:` section into its own cell and put the final `if __name__ == "__main__":` block in the last cell. Then run all cells from top to bottom. Inside a notebook that block calls `main()`, and the charts appear inline.

The full run takes about a minute. Most of that is the naive baselines in the benchmarks, which are slow on purpose.

---

## Command-line interface

Log in as a role first. Each command checks that you are logged in as the right role.

```
login passenger <id> | login driver <id> | login admin
route <from> <to>                          nearby <node> [--limit T] [--k K]
request --to <node> [--from <node>] [--offer <fare>] [--limit <ticks>]
board [--top N]                            bid <request_id> [--price P]
bids <request_id> [--sort price|eta|rating|score]
counter <request_id> <driver_id> <price>   respond <request_id> yes|no
accept <request_id> <driver_id>            withdraw <request_id>
cancel <trip_id>                           rate <trip_id> <1-5|skip>
history [--page N] [--id trip_id]          trip <trip_id>
online | offline | move <node>             tick [n]
close-road <u> <v> | open-road <u> <v>     reach <from> <to> | components
undo [n]                                   stats [--zone Z-3 | D-0 | City]
leaderboard [--top 10] | rank <driver_id> | kth <k>
help | quit
```

Demo riders (drivers): Ahmed, Bilal, Hamza, Usman, Faisal, Zain, Danish and Saad (D1 to D8). Demo passengers: Ayesha, Fatima, Zara, Hira and Sana (P1 to P5). The simulator uses larger name lists of the same kind.

Example session (taken from the program output):

```
ridebid [passenger P1 Ayesha]> request --from 12 --to 85 --offer 900
created R1: 12 -> 85, route 39 min, suggested fare 830, your offer 900, expires at tick 20

ridebid [passenger P1 Ayesha]> bids R1 --sort price
bids on R1 sorted by price:
  D2   Bilal    price 900   ETA 10  rating 4.90  score 853
  D3   Hamza    price 950   ETA 18  rating 4.20  score 1004
  D1   Ahmed    price 1000  ETA 8   rating 4.60  score 942

ridebid [passenger P1 Ayesha]> counter R1 D1 940
counter-offer of 940 sent to D1 on R1

ridebid [passenger P1 Ayesha]> counter R1 D1 920
error: the passenger already countered D1 on R1

ridebid [admin]> close-road 87 86
road 87-86 closed; 1 active trip(s) rerouted

ridebid [admin]> undo
undone: close-road 87 86
```

Invalid actions never crash the program; the CLI prints an error message instead. Examples are bidding on an expired request, countering twice, rating a trip that hasn't finished, an unknown node, or a missing argument.

---

## Design decisions

**Changing keys on the request board (M3).** A request's priority changes over time, both because it waits longer and because drivers move. The board is a max-heap with an index map from request ID to heap position, so any key can be updated in place in O(log n). At the end of every tick the system runs one multi-source Dijkstra from all available drivers. This gives the distance to the nearest available driver for every intersection at once. Each open request is then re-scored with `update`. One graph search per tick replaces one search per request.

**Expiry: heap for requests, queue for bids (M5).** Each request has its own time limit, so requests created later can expire earlier, and only a min-heap ordered by expiry tick returns them in the right order. Every bid has the same lifetime (5 ticks), so bids expire in the order they were created, and a plain FIFO queue is enough with O(1) per step. Each tick only looks at the front of the heap and the front of the queue, never at every item. A bid that was withdrawn early stays in the queue and is skipped when it reaches the front (lazy deletion).

**Bid views without rebuilding (M4).** Each request keeps four BSTs over the same bid objects, keyed by `(price, driver_id)`, `(eta, driver_id)`, `(-rating, driver_id)` and `(score, driver_id)`. Switching the sort order is just an in-order walk of a different tree. A counter-offer that the driver accepts removes the bid from the four trees and reinserts it with the new price. The driver ID in each key makes duplicate prices or ratings unique.

**Running median with a window (M6).** "Recent accepted fares" means the last 50 per (zone, 5-minute bucket). Each fare gets a unique ID. A queue remembers the order of arrival, and when the window is full the oldest fare is removed from whichever heap holds it, using the heap's index map.

**Leaderboard (M7).** The key `(-rating, driver_id)` puts the best driver first in sorted order, so rank and k-th best are plain order-statistic queries. A new rating deletes the old key, updates the average and inserts the new key, and the subtree sizes stay correct. A registered rating counts as the driver's first rating.

**Trips move through the graph.** An accepted trip goes to EN_ROUTE on the next tick, and the driver follows the Dijkstra path edge by edge, one minute per tick. When a road closes, every active trip whose remaining path uses that road is rerouted at once from the driver's current node. If no route exists, the trip waits until a road reopens. This is how closures "affect routing immediately".

**Undo (M9).** Every reversible operation is an `Action` with `apply()` and `undo()`, pushed onto a stack. Undoing a cancel restores the previous state, the board entry, the expiry entry and the cancellation count. It is refused if the passenger or driver has taken another trip since.

---

## Simulation

Each tick, passengers may create requests, drivers near each open request bid or counter, passengers accept, counter or wait, and a few requests or trips are cancelled. Drivers go online or offline, trips move, requests and bids expire, and completed trips are rated or explicitly skipped.

- **Normal traffic:** pickups and drop-offs anywhere in the city.
- **Rush hour:** more than three times the request rate, with 80% of pickups in two "hot" zones. At tick 150 the road used by the most active routes is closed.

Both runs use 40 drivers, 120 passengers, 300 ticks and seed 2026, so every run gives the same numbers.

| Metric | Normal | Rush hour |
|---|---:|---:|
| Requests | 172 | 443 |
| Completed trips | 108 | 103 |
| Avg time to first bid (ticks) | 1.42 | 5.33 |
| Expired unmatched % | 7.6 | 60.7 |
| Avg accepted fare | 858.7 | 941.2 |
| Avg suggested fare | 875.5 | 948.0 |
| Accepted vs suggested % | 98.4 | 99.0 |
| Driver utilization % | 54.9 | 53.3 |
| Cancellation rate % | 11.6 | 9.3 |

In rush hour the closure at tick 150 rerouted 5 active trips. The invariant check passed after both runs.

**Reading the results.** Rush hour brings 2.6 times more requests, but completed trips barely change and 61% of requests expire. Demand is packed into two zones, and drivers more than 20 minutes away never see those requests. So utilization does not rise even though passengers are waiting. The problem is that drivers are in the wrong places, not that there are too few of them. Surge pricing or moving drivers toward busy zones would address it; both are optional extensions.

![Simulation chart](simulation.png)

---

## Benchmarks

Timings come from one machine and will differ on yours. The shape of each curve is what matters. Every benchmark also checks that the fast and naive versions return the same answer.

**B1. Nearby driver search (50 drivers, T = 20 minutes).** One time-limited Dijkstra from the pickup, against the naive baseline of one shortest-path search from every driver to the pickup.

| Nodes | Dijkstra ms | Naive ms | Speed-up | Same result |
|---:|---:|---:|---:|:---:|
| 200 | 0.60 | 86.78 | 145x | yes |
| 1,000 | 0.48 | 527.03 | 1,106x | yes |
| 2,000 | 0.72 | 1,705.41 | 2,354x | yes |
| 5,000 | 1.29 | 3,171.12 | 2,465x | yes |

The time-limited search only visits intersections within 20 minutes of the pickup, so its cost stays almost flat as the city grows. The naive version runs 50 full searches of O((V + E) log V) each.

**B2. Leaderboard BST: random vs sorted insert order** (build plus 200 rank queries, best of 3).

| n | Random ms | Random height | Sorted ms | Sorted height | log2(n) |
|---:|---:|---:|---:|---:|---:|
| 250 | 2.42 | 19 | 28.88 | 250 | 8.0 |
| 500 | 2.13 | 19 | 82.00 | 500 | 9.0 |
| 1,000 | 5.17 | 26 | 332.31 | 1,000 | 10.0 |
| 1,500 | 14.39 | 25 | 649.66 | 1,500 | 10.6 |
| 2,000 | 20.07 | 26 | 1,223.27 | 2,000 | 11.0 |

With random keys the height stays near 2.4 x log2(n). With sorted keys every node goes to the right, so the height equals n and building the tree becomes O(n²). This is the expected BST degradation, shown here rather than hidden. A self-balancing tree such as AVL would fix it.

**B3. Request board: max-heap vs naive list** (push n requests, then pop all in priority order).

| n | Heap ms | Naive ms | Speed-up | Same order |
|---:|---:|---:|---:|:---:|
| 1,000 | 33.65 | 86.07 | 2.6x | yes |
| 2,000 | 66.94 | 416.88 | 6.2x | yes |
| 4,000 | 124.86 | 1,450.95 | 11.6x | yes |
| 6,000 | 227.25 | 2,915.91 | 12.8x | yes |

The heap does O(n log n) work in total and the naive list does O(n²). The naive version's `max()` runs in fast C code, so for small n the gap is small. It grows with n, as theory predicts.

![Benchmark charts](benchmarks.png)

---

## Testing

`python ridebid.py test` runs 34 tests with `unittest`. All of them pass.

- **Structures:** empty structures, single elements, duplicates and large inputs (up to 10,000 items) for both linked lists, the stack, the queue, the heap, the BST, the order-statistic BST and the N-ary tree.
- **BST deletion:** a leaf, a node with one child, a node with two children, and the root.
- **Order-statistic tree:** 4,000 random inserts and deletes, then `validate_sizes()` checks that every stored size equals the real subtree size. Rank, k-th and count in range are compared with a sorted reference, and a deliberately corrupted size is detected.
- **Heap:** 3,000 random push, update, remove and pop operations for both min and max comparators. The heap property is checked after every step, and results are compared with `sorted()`. Build from a list and update key in both directions are also tested.
- **Running median:** compared with a sorted window after each of 600 insertions.
- **Graph:** Dijkstra is compared with a Bellman-Ford baseline on 40 random graphs. A closed road forces a longer route. A disconnected pickup and drop-off returns no route instead of crashing. The time-limited search, early exit after k targets and multi-source search are covered too.
- **Ride scenarios:** no drivers reachable, two drivers bidding in the same tick, a counter-offer only once per driver, cancel after accept (free, then late) with undo, a bid arriving after the request expired, bid expiry, a driver going offline with an open bid, a road closure rerouting an active trip, fare suggestion from the running median, leaderboard rank and percentile, history paging, invalid actions, zone roll-up, and CLI error handling.
- **Integration:** a seeded rush hour simulation checks the invariants after every tick: no trip in two states, no driver on two trips, and every completed trip has a rating or an explicit skip. A second run with the same seed must produce an identical report.

**Coverage:** about 99% of the lines in the structure section and 83% of the ride engine section. This was measured with Python's built-in `trace` module. The ride engine lines that tests miss are mostly CLI printing commands, which the scripted demo runs instead.

---

## Ground rules compliance

- The core logic uses no `heapq`, `bisect`, `sorted()`, `list.sort()`, `sortedcontainers`, `queue.PriorityQueue`, `networkx` or any other data structure or graph library.
- `sorted()` appears only in the naive nearby-search baseline and inside tests, both of which the brief allows.
- `collections.deque` is not used anywhere. The queue is a linked implementation of our own.
- The structures (Person 1 section) do not depend on any ride-hailing class.
- External library: `matplotlib`, used only for charts.

---

## Project structure

```
ridebid.py        all code: Person 1 (structures and graph), Person 2 (ride engine and CLI), Person 3 (simulation, benchmarks, tests)
README.md         this file
benchmarks.png    created by `python ridebid.py` or `python ridebid.py bench`
simulation.png    created by `python ridebid.py` or `python ridebid.py simulate`
```

---

## Not included

The optional bonus extensions from the brief are not implemented: A* search, an AVL tree, surge pricing, driver auto-bid rules with expression parsing, fraud flags, a visual city map and a GUI.
