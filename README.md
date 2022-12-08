# ✈️ OpenFlight Route Analyzer

A C++ application that models the global airline network as a weighted directed graph and implements graph traversal and shortest-path algorithms to analyze flight connectivity between 7,000+ airports worldwide.

**Authors:** William Hong, Stacey Lee, Yanjie Han  
**Course:** CS 225 – Data Structures, University of Illinois Urbana-Champaign  
**Date:** December 2022

---

## Overview

Given the [OpenFlights](https://openflights.org/data.html) dataset containing 67,000+ routes across 7,000+ airports, this project builds a graph representation and answers questions like:

- **What is the shortest path** (by distance) between two airports?
- **Which airports are reachable** from a given starting point?
- **How does the global airline network connect** different regions?

---

## Algorithms Implemented

### BFS (Breadth-First Search)
Traverses the airport graph level by level from a source airport, discovering all reachable destinations. Used to determine connectivity between airports and find paths with the fewest layovers.

### Dijkstra's Shortest Path
Finds the minimum-distance route between any two airports using great-circle distances as edge weights. Returns both the optimal path and total distance.

### Graph Construction
- Airports → **nodes** (with latitude/longitude coordinates)
- Routes → **directed, weighted edges** (weight = Haversine distance between airports)
- Adjacency list representation for memory-efficient storage of sparse graphs

---

## Dataset

| | Count |
|---|---|
| Airports | 7,698 |
| Routes | 67,663 |
| Airlines | 548 |

Source: [OpenFlights.org](https://openflights.org/data.html) — `airports.dat` and `routes.dat`

---

## Project Structure

```
.
├── open-flight/
│   ├── src/              # Core source code
│   │   ├── graph.h / graph.cpp       # Graph data structure & algorithms
│   │   ├── BFS.h / BFS.cpp           # Breadth-first search traversal
│   │   ├── dijkstra.h / dijkstra.cpp # Dijkstra's shortest path
│   │   └── utils.h / utils.cpp       # CSV parsing, Haversine distance
│   ├── entry/
│   │   └── main.cpp      # Interactive CLI entry point
│   ├── tests/             # Catch2 unit tests
│   ├── dataset/           # OpenFlights CSV data files
│   ├── docs/              # Written report & project proposal
│   └── lib/               # External libraries
├── CMakeLists.txt
├── Dockerfile             # Dev container for reproducible builds
└── .devcontainer/
```

---

## How to Run

### Prerequisites
- Docker Desktop (recommended) or a C++17 compiler (Clang)
- CMake 3.10+

### Quick Start (Docker)

```bash
# 1. Open project in VS Code Dev Container
#    (click green button in bottom-left corner → "Open Folder in Container")

# 2. Build
cd open-flight && mkdir build && cd build
cmake ..
make

# 3. Run
./main
```

The interactive CLI will prompt you to select an algorithm and input airport names.

### Run Tests

```bash
cd open-flight/build
make && ./test
```

---

## Key Technical Details

- **Haversine formula** computes great-circle distances between airport coordinates for realistic edge weights
- **Adjacency list** representation chosen over adjacency matrix — the OpenFlights graph is sparse (avg. degree ~9 vs. 7,698 possible connections)
- **Catch2** testing framework with unit tests for graph construction, BFS traversal correctness, and Dijkstra optimality

---

## Presentation

📹 [Project Video (YouTube)](https://youtu.be/zY1RODBWK1w)

---

## License

University of Illinois Urbana-Champaign — CS 225 Fall 2022 Final Project.
