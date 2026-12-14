# Intelligent Pathfinding with Dijkstra and A*

[![Intelligent Pathfinding: four search algorithms on a weighted grid](docs/media/banner-og-dark.png)](https://emir.crazhub.com/projects/intelligent-pathfinding/)

<p align="center">
  <a href="https://emir.crazhub.com/projects/intelligent-pathfinding/"><b>▶ Try it in your browser</b></a>
  &nbsp;·&nbsp;
  <a href="#results">Results</a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#using-the-code">API</a>
</p>

CSCI218 project, Topic 8, Lab group 1, University of Wollongong in Dubai, Autumn 2026.

An agent has to find the cheapest route through a 2D grid with walls, terrain of different cost and obstacles that move while it walks. We implement four planners on one shared best-first search core (Dijkstra, A* with four heuristics, Greedy Best-First and Weighted A*), check them against a `networkx` oracle, and benchmark them in five controlled sweeps on nodes expanded, runtime, peak memory and path cost.

## Live demo

**[emir.crazhub.com/projects/intelligent-pathfinding](https://emir.crazhub.com/projects/intelligent-pathfinding/)** is a browser port of this package. The search code is translated to TypeScript and runs entirely on your device, with nothing to install. A parity check runs 1,512 seeded searches in both the port and the Python package: path, cost and node counts match exactly.

### Explore: watch one algorithm search

Pick an algorithm and heuristic, draw walls, move the start and goal, and replay the search step by step. Below, Dijkstra floods almost the whole 41 × 41 map, then A* with the octile heuristic finds a path of the same cost while expanding a narrow band toward the goal.

![Explore mode: Dijkstra, then A*, on the same 41×41 map](docs/media/web-explore-dark.gif)

### Compare: race all four on the same map

All four planners run on the same weighted-terrain map with the same start and goal. The table reports cost, nodes expanded, peak frontier and time, and how far each cost is above the optimum (Δ).

![Compare mode: Dijkstra, A*, Greedy and Weighted A* side by side](docs/media/web-compare-dark.gif)

### Dynamic: moving obstacles and replanning

The agent (orange) walks its route while obstacles (purple) random-walk or patrol. When one blocks the path, the agent waits a tick and replans from the cell it is standing on.

![Dynamic mode: the agent replans around moving obstacles](docs/media/web-dynamic-dark.gif)

The same three modes exist in the desktop pygame visualiser (`python -m pathfinding.viz`), see [Visualiser controls](#visualiser-controls).

## How it works

All four planners are one best-first search over a binary heap. Only the priority `f(n)` changes:

| Planner | Priority | Optimal? | Behaviour |
|---|---|---|---|
| Dijkstra | `f = g` | Yes | Ignores the goal and grows outward by cost. Explores the most. |
| A* | `f = g + h` | Yes, if `h` is admissible | Adds an estimate of the remaining cost and expands far fewer nodes. |
| Weighted A* | `f = g + w·h` | Within a factor `w` | Trusts the estimate `w` times more. Faster, cost at most `w` × optimum. |
| Greedy Best-First | `f = h` | No | Looks only at the estimate. Very fast on open maps, can take long detours. |

`g` is the cost so far and `h` is the estimate to the goal. Heuristics:

| Heuristic | Formula (Δr, Δc = row and column gaps) | Admissible on an 8-way grid? |
|---|---|---|
| Octile (default) | `max + (√2 − 1)·min` | Yes, exact on an open map |
| Euclidean | `√(Δr² + Δc²)` | Yes |
| Chebyshev | `max(Δr, Δc)` | Yes, but weak: a diagonal counts as 1 |
| Manhattan | `Δr + Δc` | No: it overestimates when √2 diagonals are allowed |

Every heuristic is multiplied by the cheapest terrain cost on the grid (`grid.min_cost`), so it stays admissible on weighted terrain.

### Shared rules

- Every planner takes `(grid, start, goal)` and returns a `SearchResult`.
- No path: `path` is empty and `cost` is `inf`.
- Step cost = cost of the cell being entered × step length (1 straight, √2 diagonal). Terrain costs are 2, 3 or 5 by default (sweep 5 uses 2–5); walls cannot be entered.
- No corner cutting: a diagonal move needs both orthogonal cells beside it to be passable.
- Ties on equal `f` go to the larger `g`, then to insertion order, so node counts are identical on every machine.
- `runtime` is `time.perf_counter` seconds for the search only.

### Correctness

`tests/oracle.py` builds the same grid as a `networkx.DiGraph` and computes reference shortest-path costs. The tests check Dijkstra and A* (admissible heuristics) against it on 200 seeded random maps, check that Weighted A* stays within `w` × optimum, and cover the grid model, generators, dynamic environment and the visualiser's agent logic. CI runs `pytest` on every pull request.

## Results

Five sweeps, 50 random start/goal pairs per configuration, 1 warm-up and 5 timed runs each. Base configuration: 128 × 128 random map, 20 % walls, 8-connected, uniform cost, octile heuristic.

| Planner | Nodes expanded | Runtime (ms) | Path cost | Cost / optimal | Peak memory (nodes) |
|---|---|---|---|---|---|
| Dijkstra | 9574 ± 2354 | 52.17 ± 13.01 | 101.7 ± 20.1 | 1.000 | 9773 ± 2373 |
| A* (Octile) | 1110 ± 684 | 7.22 ± 4.44 | 101.7 ± 20.1 | 1.000 | 1470 ± 762 |
| Greedy Best-First | 117 ± 26 | 0.78 ± 0.17 | 113.3 ± 21.3 | 1.118 | 289 ± 56 |
| Weighted A* (w = 2) | 125 ± 31 | 0.83 ± 0.20 | 110.4 ± 21.2 | 1.087 | 299 ± 60 |

Key findings:

- **A* vs Dijkstra:** A* expands 86.5 % fewer nodes on average across grid sizes (87.1 % and 7.0× faster at 512 × 512), with the same optimal cost.
- **Weighted A* (w = 2):** a further 89.7 % fewer nodes than A*, for paths on average 8.5 % (at worst 18.4 %) above optimal.
- **Heuristic choice matters:** on an 8-way grid octile expands 1309 nodes, Euclidean 1956 and Chebyshev 2770, all optimal. Manhattan expands only 586 but loses optimality (up to 11.4 % above optimal) because it is not admissible.
- **Maps where the heuristic can't help:** in mazes the straight-line estimate is almost useless, so A* saves only 2.5 % over Dijkstra (vs 87.2 % on random maps). Weighted terrain drops the saving on random maps to 70.2 %, because `h` is scaled by the cheapest cell cost.

<table>
  <tr>
    <td><img src="docs/media/figures-dark/fig_sweep1_nodes_vs_size.png" alt="Nodes expanded vs grid size"></td>
    <td><img src="docs/media/figures-dark/fig_sweep4_weight_tradeoff.png" alt="Weighted A* trade-off between nodes and cost"></td>
  </tr>
  <tr>
    <td align="center">Sweep 1: nodes expanded vs grid size</td>
    <td align="center">Sweep 4: Weighted A* speed / quality trade-off</td>
  </tr>
  <tr>
    <td><img src="docs/media/figures-dark/fig_sweep3_heuristics.png" alt="Heuristics and connectivity"></td>
    <td><img src="docs/media/figures-dark/fig_sweep5_map_terrain.png" alt="Map type and terrain"></td>
  </tr>
  <tr>
    <td align="center">Sweep 3: heuristic × connectivity</td>
    <td align="center">Sweep 5: map type × terrain</td>
  </tr>
</table>

Sweep 2 (runtime vs obstacle density) is in [`fig_sweep2_runtime_vs_density.png`](docs/media/figures-dark/fig_sweep2_runtime_vs_density.png). All tables are in [`results/tables/`](results/tables/), raw per-run data in `results/*.csv`.

| Sweep | Config | Varies |
|---|---|---|
| 1 | `configs/sweep1_grid_size.json` | Grid size 32 → 512 |
| 2 | `configs/sweep2_obstacle_density.json` | Wall density 0 → 40 % |
| 3 | `configs/sweep3_heuristic_connectivity.json` | Heuristic × 4/8-connectivity (A* only) |
| 4 | `configs/sweep4_weight.json` | Weight w ∈ {1, 1.25, 1.5, 2, 3} and Greedy |
| 5 | `configs/sweep5_map_terrain.json` | Random vs maze × uniform vs weighted terrain |

## Install

Python 3.11 or newer.

```bash
git clone https://github.com/CrazyFFester/Intelligent-Pathfinding-with-Dijkstra-and-A-star.git
cd Intelligent-Pathfinding-with-Dijkstra-and-A-star
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt -e .
```

We use `pygame-ce` (the maintained fork, same `import pygame`), because plain `pygame` has no Python 3.14 wheels. Do not install `pygame` alongside it.

## Run

```bash
pytest                                                 # all tests
python -m pathfinding.viz                              # interactive visualiser
python experiments/benchmark.py configs/<sweep>.json   # one experiment sweep
```

### Visualiser controls

| Input | Action |
|---|---|
| 1 / 2 / 3 / 4 or the buttons | Run Dijkstra / A* / Greedy / Weighted A* and replay the search step by step |
| Left click on the grid | Add or remove a wall |
| S, then click | Move the start (green) |
| G, then click | Move the goal (red) |
| Compare Algorithms | Table of nodes expanded, cost, time and frontier for all four planners |
| D | Moving obstacles on/off: the agent (orange) walks its path, obstacles (purple) move, and it replans from its current cell when the path is blocked |
| R | New random map |

### Reproducing the results

```bash
for c in configs/sweep*.json; do python experiments/benchmark.py "$c"; done   # ~15 min, writes results/*.csv
jupyter nbconvert --to notebook --execute --inplace notebooks/analysis.ipynb  # writes results/figures and results/tables
```

The committed CSVs were produced on an Apple M2 Pro, 16 GB RAM, macOS, Python 3.12. Node counts and path costs are deterministic; runtimes depend on the machine.

## Layout

| Path | What | Owner |
|---|---|---|
| `src/pathfinding/result.py` | `SearchResult`, the shared return type | Emir |
| `src/pathfinding/grid.py` | `Grid`: neighbours, corner rule, editing, save/load | Shazeel |
| `src/pathfinding/generators.py` | `random_grid`, `maze_grid`, `scatter_terrain`, `random_start_goal` | Shazeel |
| `src/pathfinding/dynamic.py` | `DynamicEnvironment` (moving obstacles, terrain changes), `path_blocked` | Shazeel |
| `src/pathfinding/search.py` | `dijkstra`, `astar`, `greedy_best_first`, Weighted A* via `astar(weight=...)` | Aymen |
| `src/pathfinding/heuristics.py` | `manhattan`, `euclidean`, `octile`, `chebyshev` | Aymen |
| `src/pathfinding/viz.py` | pygame visualiser and editor | Abdul |
| `src/pathfinding/stubs.py` | Fixed 5×5 map and known result, used by tests | Emir |
| `experiments/benchmark.py` | Runs a sweep from `configs/`, writes CSV to `results/` | Sobaan |
| `notebooks/analysis.ipynb` | All tables and figures, read only from `results/` | Sobaan |
| `tests/` | pytest, run by CI on every pull request | Emir |
| `docs/media/` | README media: banner and GIFs from the web demo, dark copies of the figures (the originals in `results/figures/` stay light for the report) | Emir |

## Using the code

```python
from pathfinding.generators import random_grid, maze_grid, scatter_terrain, random_start_goal
from pathfinding.search import dijkstra, astar, greedy_best_first
from pathfinding.heuristics import octile, euclidean
from pathfinding.dynamic import DynamicEnvironment

grid = random_grid(128, 128, density=0.2, seed=42)          # or maze_grid(129, 129, seed=42)
scatter_terrain(grid, seed=42, fraction=0.3)                 # optional: costs 2, 3, 5 on 30% of free cells
start, goal = random_start_goal(grid, seed=42, min_distance=64)

result = astar(grid, start, goal)                            # Octile by default
result = astar(grid, start, goal, heuristic=euclidean)
result = astar(grid, start, goal, weight=2.0)                # Weighted A*
result = dijkstra(grid, start, goal)
result = greedy_best_first(grid, start, goal)
print(result.found, result.cost, result.expanded, result.runtime)

env = DynamicEnvironment(grid, n_obstacles=20, seed=42, protected=[start, goal])
env.step()                                                   # obstacles move one cell
if env.path_blocked(result.path):
    result = astar(grid, start, goal)                        # replan
```

- `scatter_terrain` and `DynamicEnvironment` change the grid in place. Use `grid.copy()` to keep the original map.
- Change cells only with `grid.set_wall(cell)`, `grid.set_cost(cell, value)` or `grid.clear(cell)`. Writing to `grid.cost[r, c]` directly leaves `grid.min_cost` stale, and A* can then return a non-optimal path.
- `random_start_goal` does not check that the goal is reachable. When it is not, `result.found` is `False` and `result.cost` is `inf`.

## Workflow

1. Never push to `main`. Create a branch: `git checkout -b yourname/feature`.
2. Commit often from your own GitHub account.
3. Push and open a pull request. Another member reviews and merges once the tests pass. Never merge your own pull request.
4. Before starting new work, update your branch: `git checkout main && git pull`, then create the branch.
