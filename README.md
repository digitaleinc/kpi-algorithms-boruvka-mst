# Borůvka's Minimum Spanning Tree (KPI Algorithms Coursework)

Python implementation of **Borůvka's algorithm** for computing the Minimum Spanning Tree (MST) of an undirected weighted graph, developed as part of Algorithms & Data Structures coursework at **Igor Sikorsky Kyiv Polytechnic Institute (KPI)**.

## Overview

- **Graph Representation:** Edge-list representation using typed Python `@dataclass` structures (`Edge`).
- **Disjoint Set Union (Union-Find):** Path compression and union-by-rank for near-constant-time component merging.
- **Complexity:** Runs in $O(E \log V)$ time by iteratively selecting the cheapest outgoing edge for every connected component in parallel-friendly phases.

## Run

```bash
python3 main.py
```
