# Adjacency List vs Matrix — When to Use Which

**Book section:** Chapter 3 — Graph-Like Data Models
**Topic:** Comparing graph representations and their strengths

---

## Quick Comparison

```
  ┌───────────────────┬──────────────────────┬──────────────────────┐
  │                   │  ADJACENCY LIST      │  ADJACENCY MATRIX    │
  ├───────────────────┼──────────────────────┼──────────────────────┤
  │ Access pattern    │ "Next neighbor?"     │ "All at once"        │
  │                   │  one at a time       │  bulk operation      │
  ├───────────────────┼──────────────────────┼──────────────────────┤
  │ Hardware fit      │ CPU (sequential)     │ GPU (parallel)       │
  ├───────────────────┼──────────────────────┼──────────────────────┤
  │ Skips zeros?      │ YES (only stores     │ NO (processes all    │
  │                   │  real edges)         │  V² cells)           │
  ├───────────────────┼──────────────────────┼──────────────────────┤
  │ Math operations   │ Hard (no structure)  │ Easy (multiply,      │
  │                   │                      │  eigenvalues, etc.)  │
  ├───────────────────┼──────────────────────┼──────────────────────┤
  │ Best for          │ BFS, DFS, Dijkstra   │ GNNs, PageRank,     │
  │                   │ path finding         │  spectral clustering │
  └───────────────────┴──────────────────────┴──────────────────────┘
```

---

## Why List Wins for Traversals

Traversals ask: "give me all neighbors of this node"

```
  LIST:   A → [ B, C ]        Read 2 items. Done.     O(neighbors)
  MATRIX: A → [0,1,1,0,0]     Scan all 5 cells.       O(all vertices)
```

At scale (1M users, 150 friends each):

```
  ┌──────────────────┬──────────────────────────────────┐
  │ Adjacency List   │ Read 150 entries. Done.           │
  ├──────────────────┼──────────────────────────────────┤
  │ Adjacency Matrix │ Scan 1,000,000 cells              │
  │                  │ to find 150 ones among 999,850 0s │
  │                  │ That's 6,666x MORE work           │
  └──────────────────┴──────────────────────────────────┘
```

---

## Why Matrix Wins for Machine Learning

ML asks a different question: "Combine ALL nodes' data with their neighbors, ALL AT ONCE."

### The core operation: Matrix × Features

```
  Each node has a score:     A=2, B=5, C=3, D=7

  ML wants: "sum of each node's neighbors' scores"

  Adjacency Matrix  ×   Features   =   Result

  ┌───────────────┐     ┌───┐         ┌───┐
  │ 0   1   1   0 │     │ 2 │         │ 8 │  A: neighbors B+C = 5+3
  │ 1   0   0   1 │  ×  │ 5 │    =    │ 9 │  B: neighbors A+D = 2+7
  │ 1   0   0   1 │     │ 3 │         │ 9 │  C: neighbors A+D = 2+7
  │ 0   1   1   0 │     │ 7 │         │ 8 │  D: neighbors B+C = 5+3
  └───────────────┘     └───┘         └───┘

  ONE multiplication gave us ALL nodes' results!
```

### How it works (row by row):

```
  Row A:  [0, 1, 1, 0]  ×  [2, 5, 3, 7]

          (0×2) + (1×5) + (1×3) + (0×7)  =  8
            ↑       ↑       ↑       ↑
          ignore  pick up  pick up  ignore
          (not    (yes,    (yes,    (not
          neighbor) neighbor) neighbor) neighbor)

  The 0s AUTOMATICALLY ignore non-neighbors.
  The 1s AUTOMATICALLY pick up neighbors.
```

### Why GPUs make this fast:

```
  LIST approach (CPU):           MATRIX approach (GPU):

  ┌──────┐                       ┌──────┐ → Row A = 8 ─┐
  │ core │ → A... done.          ├──────┤ → Row B = 9  │ ALL AT
  │      │ → B... done.          ├──────┤ → Row C = 9  │ THE SAME
  │      │ → C... done.          ├──────┤ → Row D = 8 ─┘ TIME
  │      │ → D... done.          └──────┘
  └──────┘                       thousands of cores
  ONE AT A TIME                  working in parallel
  Time: 4 steps                  Time: 1 step
```

### ML repeats this hundreds of times:

```
  ┌─────────┐     ┌─────────┐     ┌─────────┐
  │ Layer 1 │ ──▶ │ Layer 2 │ ──▶ │ Layer 3 │ ...
  │ A × F₁  │     │ A × F₂  │     │ A × F₃  │
  └─────────┘     └─────────┘     └─────────┘

  Each layer = one matrix multiplication
  The speed advantage compounds with every layer
```

---

## Also: Matrix Powers Find Multi-Hop Paths

```
  A × A = A²  →  paths of length 2 between every pair
  A³           →  paths of length 3
  Aⁿ           →  paths of length n

  With a list, you'd need to run BFS from EVERY node.
```
