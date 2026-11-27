# RubikLab

**A comparative laboratory of solving strategies for the 3×3×3 Rubik’s Cube, built with logic programming in SWI-Prolog.**

![SWI-Prolog](https://img.shields.io/badge/SWI--Prolog-9.x-blue)
![Paradigm](https://img.shields.io/badge/paradigm-declarative-success)
![Tests](https://img.shields.io/badge/tests-plunit-success)
![Status](https://img.shields.io/badge/status-functional-success)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

RubikLab models the Rubik’s Cube as a declarative knowledge base, validates whether a configuration is physically reachable, and solves it using **two different strategies** that can be compared on the same scramble:

- **Thistlethwaite:** four mathematical phases that progressively restrict the search space, using IDA* and pruning tables.
- **CFOP:** the method commonly used by speedcubers (Cross, F2L, OLL and PLL), combining IDA* search for the first two stages with algorithm recognition for the last layer.

The solvers return a sequence of moves and a phase-by-phase explanation of the strategy used. The backend is implemented in Prolog; the framework-free web client visualizes the cube, sends requests to the HTTP API and animates the returned solutions.

---

## Contents

- [Highlights](#highlights)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Running and testing](#running-and-testing)
- [Using the application](#using-the-application)
- [How it works](#how-it-works)
- [Solving strategies](#solving-strategies)
- [Benchmark](#benchmark)
- [HTTP API](#http-api)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Known limitations](#known-limitations)
- [Technology stack](#technology-stack)
- [References](#references)
- [Academic context](#academic-context)
- [License](#license)

## Highlights

| Feature | Description |
|---|---|
| Cubie-based model | Represents the cube using corner/edge permutations and orientations (`state/4`). |
| Move system | Defines the 18 face turns: clockwise, counterclockwise and half turns. |
| Move utilities | Applies sequences, calculates inverses and generates reproducible scrambles. |
| State validation | Checks whether a configuration can exist on a physical cube and reports why it is invalid. |
| Facelet conversion | Converts between the internal cubie representation and the 54 visible stickers. |
| Generic IDA* | Reusable search predicate with configurable goals, heuristics, pruning and node statistics. |
| Thistlethwaite solver | Four-phase solver guided by coordinate and pruning tables. |
| CFOP solver | Cross and F2L search, followed by OLL/PLL recognition using an algorithm catalog. |
| Solution explanation | Reports the stage, moves and strategy applied by each solver. |
| Benchmark | Compares both methods over reproducible scrambles. |
| Web interface | Interactive 2D/3D cube views, solve playback, comparison, validation and benchmark screens. |
| Persistent table cache | Stores generated tables under `data/` for reuse between runs. |

## Requirements

- **SWI-Prolog 9.x or later**, available on `PATH`.
- **Git**, to clone the repository.
- A modern web browser.
- **Task** to run the prepared project commands. The server and tests can also be run directly without it.
- **Bash** for `run_tests.sh`. On Windows, Git Bash is suitable.

Verify SWI-Prolog:

```bash
swipl --version
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Kaik0405/rubiklab.git
cd rubiklab
```

### 2. Run the tests

Using the prepared command:

```bash
task test
```

Without Task:

```bash
bash run_tests.sh
```

### 3. Start the application

Using the prepared command:

```bash
task server
```

Without Task:

```bash
swipl -q -s prolog/server.pl -g "server:start,thread_get_message(_)"
```

Open **http://localhost:8080** in your browser. Stop the server with `Ctrl+C` in its terminal.

> **First run:** the solvers may need to generate their pruning/coordinate tables. This initial preparation can take longer than subsequent solves. Generated cache files are stored under `data/`; later runs can reuse them instead of rebuilding them.

## Running and testing

The project includes ready-to-use commands for the most common tasks. Run them from the repository root.

### Start RubikLab

```bash
task server
```

Then open **http://localhost:8080** in your browser. Stop the server with `Ctrl+C`.

If you do not have Task installed, you can start the server directly with SWI-Prolog:

```bash
swipl -q -s prolog/server.pl -g "server:start,thread_get_message(_)"
```

### Run the tests

Run the complete test suite:

```bash
task test
```

For more detailed test output:

```bash
task test:verbose
```

You can also run an individual test group:

```bash
task test:cube
task test:moves
task test:validation
task test:facelets
task test:search
task test:tables
task test:thistle
task test:phase3
task test:phase4
task test:oll_pll
task test:cfop
task test:explainer
task test:benchmark
task test:server
```

### Other useful commands

```bash
task check
```

Loads the cube module to check that it can be loaded successfully.

```bash
task benchmark
```

Runs the Prolog benchmark.

To see the available commands:

```bash
task --list
```

**Requirements:** SWI-Prolog 9.x or later and Task must be installed and available on `PATH`. On Windows, run the commands from a terminal where both executables are available (Git Bash is suitable).

## Using the application

RubikLab has four main views:

| View | Purpose |
|---|---|
| **Solver** | Generates or accepts a scramble, selects a method and plays the solution step by step. |
| **Compare** | Runs Thistlethwaite and CFOP against the same starting state and compares their solutions and statistics. |
| **Validate** | Lets users enter a cube configuration and checks whether it is physically reachable, explaining invalid states. |
| **Benchmark** | Runs both solvers over reproducible scrambles and summarizes their performance. |

### Keyboard controls

| Key | Action |
|---|---|
| `U`, `R`, `F`, `D`, `L`, `B` | Turn the corresponding face clockwise. |
| `Shift` + face key | Turn the corresponding face counterclockwise. |
| `2` then a face key | Apply a half turn. |

## How it works

### Cube representation

The backend uses a cubie-based representation instead of storing the 54 sticker colors as its primary state. It records which corner and edge pieces occupy each position and how they are oriented:

```prolog
state(CornerPerm, CornerOri, EdgePerm, EdgeOri)
```

The solved state uses identity permutations and zero orientations:

```prolog
solved(state(
    [0,1,2,3,4,5,6,7],
    [0,0,0,0,0,0,0,0],
    [0,1,2,3,4,5,6,7,8,9,10,11],
    [0,0,0,0,0,0,0,0,0,0,0,0]
)).
```

| Component | Meaning |
|---|---|
| `CornerPerm` | Corner piece occupying each corner slot. |
| `CornerOri` | Orientation of each corner (0–2). |
| `EdgePerm` | Edge piece occupying each edge slot. |
| `EdgeOri` | Orientation of each edge (0–1). |

This representation is compact and makes moves, validation and search more efficient than repeatedly manipulating sticker colors.

### Moves as data

The 18 face turns are represented by facts in `cube.pl`. Each fact describes the permutation and orientation offsets produced by a move relative to the solved reference state. The general `apply/3` predicate uses those facts to transform any cube state.

The model is immutable: applying a move constructs a new Prolog term instead of modifying the previous state. `apply_sequence/3` applies a list of moves recursively.

Backend move names use lowercase atoms:

- `u`, `r`, `f`, `d`, `l`, `b`: clockwise quarter turns.
- `ui`, `ri`, `fi`, `di`, `li`, `bi`: inverse quarter turns.
- `u2`, `r2`, `f2`, `d2`, `l2`, `b2`: half turns.

### State validation

A sticker arrangement is not necessarily reachable on a physical cube. A legal cubie state must satisfy these invariants:

1. Every corner and edge piece appears exactly once.
2. The sum of corner orientations is divisible by 3.
3. The sum of edge orientations is even.
4. Corner-permutation parity equals edge-permutation parity.

These constraints follow from the mechanics of legal face turns. The validation module reports the first detected reason a state is invalid.

### Facelet conversion

The internal cubie state can be converted into a 54-character facelet representation for display in the web interface. The reverse conversion reconstructs corner and edge identities and orientations from sticker colors. This separates the solver’s internal model from the way the cube is displayed or entered by a user.

### Search with IDA*

Both solving strategies use search, but each defines its own goals, allowed moves and heuristics.

IDA* (Iterative Deepening A*) combines:

- `g`: the cost/depth accumulated so far.
- `h`: a heuristic lower bound estimating the remaining distance.
- `f = g + h`: the value compared with the current threshold.

The algorithm performs depth-first exploration under a threshold. If no solution is found, the threshold is increased and the search is repeated. The generic search predicate receives the goal and heuristic as arguments, so the search engine does not need to know the details of the Rubik’s Cube.

Pruning rules avoid redundant move sequences, such as consecutive turns of the same face and equivalent orderings of opposite faces.

### Pruning tables

A pruning table stores distances for a smaller projection of the full cube state. Tables are generated with breadth-first search (BFS), starting from the goal configuration. During IDA*, the solver consults these tables to estimate how far a projected state is from its target.

These lookups make search practical by avoiding repeated exploration of small subproblems. Generated tables are cached in memory and, where configured, on disk under `data/`.

## Solving strategies

### Thistlethwaite

Thistlethwaite progressively restricts the cube to smaller subgroups. Each phase establishes an invariant that later phases preserve, reducing the set of allowed moves.

| Phase | Objective | Allowed moves |
|---|---|---|
| 1 | Orient all 12 edges | All 18 face turns |
| 2 | Orient all corners and place middle-slice edges in their slice | `U`, `D`, `L`, `R`, `F2`, `B2` |
| 3 | Place every piece in its permitted subgroup/orbit | `U`, `D`, `L2`, `R2`, `F2`, `B2` |
| 4 | Reach the solved state | Half turns only |

Each phase is solved with IDA* and a heuristic derived from coordinate/pruning tables. The final solution is the concatenation of the four phase paths.

**Optimality:** the search can find a shortest path within an individual phase under its move set and cost metric. The concatenation is not guaranteed to be globally shortest over all possible cube moves.

### CFOP

CFOP follows the structure commonly used by human speedcubers:

| Stage | Objective | Strategy |
|---|---|---|
| Cross | Solve the four edges of the bottom cross | IDA* guided by edge-pair tables. |
| F2L | Solve the four corner-edge pairs of the first two layers | Repeated IDA* searches; the stage goal allows any remaining pair to be completed. |
| OLL | Orient the last layer | Recognize an orientation pattern and apply its catalog algorithm. |
| PLL | Permute the last-layer pieces | Recognize a permutation pattern and apply its catalog algorithm. |

The first two stages use search with small-piece distance tables. OLL and PLL use a catalog of 57 OLL and 21 PLL algorithms. Recognition patterns are derived from the algorithms and matched through Prolog unification.

CFOP is therefore a hybrid strategy: it searches for Cross/F2L solutions and uses predefined, verified algorithms for the last layer.

## Benchmark

The benchmark module runs both methods against the same generated scrambles. A fixed seed makes the input set reproducible. A warm-up can load or build tables before measuring, separating table preparation from solve time.

```bash
task benchmark
```

The benchmark reports solution length, search nodes and elapsed time. Results depend on the machine, cache state, move metric and benchmark configuration.

> Numerical results are measurements from a particular run, not universal performance guarantees. Regenerate the benchmark on the machine and revision you are presenting.

## HTTP API

The HTTP server exposes Prolog functionality to the web client. The default port is `8080`.

| Endpoint | Description |
|---|---|
| `GET /api/scramble?n=25` | Generates a scramble containing the requested number of moves. |
| `GET /api/state?moves=r,u,ri` | Applies moves and returns the resulting state/facelets and legality information. |
| `GET /api/validate?facelets=...` | Validates a 54-sticker configuration. |
| `GET /api/demo_illegal?kind=corner\|edge\|swap` | Returns a predefined invalid configuration. |
| `GET /api/solve?method=thistle\|cfop&moves=...` | Solves the state produced by the supplied moves and returns explained stages. |
| `GET /api/compare?moves=...` | Runs both methods against the same input state. |
| `GET /api/benchmark?n=10&seed=42` | Runs a reproducible benchmark, subject to the server’s configured maximum. |

A shortened solve response has this general shape:

```json
{
  "method": "thistle",
  "total_moves": 31,
  "nodes": 21380,
  "seconds": 0.43,
  "steps": [
    {
      "id": 1,
      "stage": "EO",
      "moves": ["r", "ui", "f2"],
      "nodes": 29,
      "seconds": 0.0,
      "rule": "IDA* with the edge-orientation table"
    }
  ]
}
```

The values above are illustrative; actual values depend on the input state and runtime. Thistlethwaite returns four phases. CFOP returns Cross, four F2L pair stages, OLL and PLL.

Invalid request parameters or unknown moves are reported as client errors. A syntactically valid but physically unreachable cube state is rejected before a solver is run.

## Project structure

```text
rubiklab/
├── prolog/
│   ├── cube.pl          # Cubie model, solved state and 18 move definitions
│   ├── moves.pl         # Move utilities, inverses and scrambles
│   ├── validation.pl    # Physical reachability checks
│   ├── facelets.pl      # Cubie state <-> 54 stickers
│   ├── search.pl        # Generic IDA* search
│   ├── tables.pl        # Coordinates, distance tables and cache
│   ├── thistle.pl       # Thistlethwaite solver
│   ├── oll_pll.pl       # OLL/PLL catalog and recognition
│   ├── cfop.pl          # CFOP solver
│   ├── explainer.pl     # Stage/rule explanation via meta-interpretation
│   ├── benchmark.pl     # Comparative benchmark
│   └── server.pl        # HTTP API and static web server
├── tests/               # PL-Unit test suites
├── web/                 # index.html, style.css and app.js
├── data/                # Generated cache files (not versioned)
├── docs/                # Project documentation and assets
└── run_tests.sh         # Test runner without Task
```

## Testing

The project uses **PL-Unit**, SWI-Prolog’s unit testing framework. Tests cover individual predicates and global properties of the cube model, including:

- A face turn applied four times returns the cube to its initial state.
- A move followed by its inverse is the identity.
- A half turn is equivalent to two quarter turns.
- A scramble followed by its inverse restores the solved state.
- Facelet encoding and decoding preserve valid states.
- Invalid piece arrangements and orientation/parity violations are rejected.
- Search tables satisfy expected properties.
- Both solvers solve generated legal scrambles.
- OLL/PLL recognition and solution stages behave as expected.
- Benchmarks are reproducible for a fixed seed.

Run the complete suite from the repository root:

```bash
task test
```

Or, without Task:

```bash
bash run_tests.sh
```

## Known limitations

- **Phase-optimal, not globally optimal:** Thistlethwaite’s phase searches do not guarantee that the concatenated solution is the shortest possible solution of the entire cube.
- **CFOP is hybrid:** Cross and F2L use search; OLL and PLL apply algorithms from a predefined catalog.
- **Cache invalidation:** if coordinate definitions or table-generation logic change, previously generated cache data may need to be removed before rebuilding the tables.
- **Benchmark variability:** execution times depend on hardware, runtime conditions and whether tables are already cached.
- **Move metric:** reported move counts depend on the metric used by the implementation. Do not compare them directly with results using a different metric without converting the counts.
- **Declarative core with practical state:** the cube model is declarative, while caches, counters, timing and HTTP serving use stateful/runtime facilities where appropriate.

## Technology stack

- **Logic and backend:** SWI-Prolog 9.x
- **Testing:** PL-Unit
- **HTTP server:** SWI-Prolog HTTP libraries
- **Frontend:** HTML, CSS and vanilla JavaScript
- **Development tools:** Git, VS Code and Task

## References

- H. Kociemba — [The Two-Phase Algorithm](https://www.kociemba.org/cube.htm) and [reference implementation](https://github.com/hkociemba/RubiksCube-TwophaseSolver).
- M. Thistlethwaite — four-phase approach to solving the Rubik’s Cube (1981).
- R. Korf — [Finding Optimal Solutions to Rubik’s Cube Using Pattern Databases](https://cdn.aaai.org/AAAI/1997/AAAI97-109.pdf), AAAI-97.
- [SWI-Prolog Reference Manual](https://www.swi-prolog.org/pldoc/doc_for?object=manual).

## Academic context

RubikLab was developed for the **Declarative Programming** course. It applies facts and rules, unification, recursion, backtracking, arithmetic constraints, higher-order predicates, dynamic predicates, meta-programming and modular program design.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for the full license text.
