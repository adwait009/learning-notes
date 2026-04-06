# Adjacency Matrix

**Book section:** Chapter 3 — Graph-Like Data Models
**Topic:** Storing graphs — Adjacency Matrix representation

---

## What Is It?

A **2D grid** where rows and columns are vertices, and each cell says "is there an edge?"

```
  Graph:                          Matrix:

      A ────── B                  ┌───┬───┬───┬───┬───┐
      │        │                  │   │ A │ B │ C │ D │
      │        │                  ├───┼───┼───┼───┼───┤
      C ────── D                  │ A │ 0 │ 1 │ 1 │ 0 │
                                  │ B │ 1 │ 0 │ 0 │ 1 │
                                  │ C │ 1 │ 0 │ 0 │ 1 │
                                  │ D │ 0 │ 1 │ 1 │ 0 │
                                  └───┴───┴───┴───┴───┘

                                  1 = edge exists
                                  0 = no edge
```

Reading the matrix:

```
  "Is A connected to B?"  →  Row A, Col B  →  1  →  YES
  "Is A connected to D?"  →  Row A, Col D  →  0  →  NO
```

---

## Undirected vs Directed

```
 UNDIRECTED (symmetric)              DIRECTED (not symmetric)

     A ─── B                            A ───▶ B
     │     │                            │       │
     C ─── D                            ▼       ▼
                                        C ───▶ D

 ┌───┬───┬───┬───┬───┐            ┌───┬───┬───┬───┬───┐
 │   │ A │ B │ C │ D │            │   │ A │ B │ C │ D │
 ├───┼───┼───┼───┼───┤            ├───┼───┼───┼───┼───┤
 │ A │ 0 │ 1 │ 1 │ 0 │            │ A │ 0 │ 1 │ 1 │ 0 │
 │ B │ 1 │ 0 │ 0 │ 1 │            │ B │ 0 │ 0 │ 0 │ 1 │
 │ C │ 1 │ 0 │ 0 │ 1 │            │ C │ 0 │ 0 │ 0 │ 1 │
 │ D │ 0 │ 1 │ 1 │ 0 │            │ D │ 0 │ 0 │ 0 │ 0 │
 └───┴───┴───┴───┴───┘            └───┴───┴───┴───┴───┘
       mirror image                    NOT mirrored
   matrix[A][B] = matrix[B][A]     matrix[A][B] ≠ matrix[B][A]
```

---

## Weighted Graph

Instead of 0/1, store the **weight** (distance, cost, etc.):

```
         5
    A ──────── B
    │          │
  2 │          │ 7
    │          │
    C ──────── D
         3

  ┌───┬─────┬─────┬─────┬─────┐
  │   │  A  │  B  │  C  │  D  │
  ├───┼─────┼─────┼─────┼─────┤
  │ A │  0  │  5  │  2  │  ∞  │
  │ B │  5  │  0  │  ∞  │  7  │
  │ C │  2  │  ∞  │  0  │  3  │
  │ D │  ∞  │  7  │  3  │  0  │
  └───┴─────┴─────┴─────┴─────┘

  The three types of values:
  ┌──────────┬────────────────────────────────┐
  │ Value    │ Meaning                        │
  ├──────────┼────────────────────────────────┤
  │ 0        │ diagonal — distance to self    │
  │ number   │ edge exists with that weight   │
  │ ∞        │ no direct edge between nodes   │
  └──────────┴────────────────────────────────┘
```

---

## Reading Degree From the Matrix

Degree = how many edges connect to a vertex. **Just count the 1s.**

```
  Row A:  0  [1]  [1]  0     →  two 1s   →  degree = 2  (connects to B, C)
  Row B: [1]  0    0  [1]    →  two 1s   →  degree = 2  (connects to A, D)
  Row C: [1]  0    0  [1]    →  two 1s   →  degree = 2  (connects to A, D)
  Row D:  0  [1]  [1]  0     →  two 1s   →  degree = 2  (connects to B, C)
```

For **directed graphs**, rows and columns tell different things:

```
      A ───▶ B
      │       │
      ▼       ▼
      C ───▶ D

  ┌───┬───┬───┬───┬───┐
  │   │ A │ B │ C │ D │
  ├───┼───┼───┼───┼───┤
  │ A │ 0 │ 1 │ 1 │ 0 │  Row sum = 2  (A points TO 2 nodes)
  │ B │ 0 │ 0 │ 0 │ 1 │  Row sum = 1  (B points TO 1 node)
  │ C │ 0 │ 0 │ 0 │ 1 │  Row sum = 1  (C points TO 1 node)
  │ D │ 0 │ 0 │ 0 │ 0 │  Row sum = 0  (D points TO nobody)
  └───┴───┴───┴───┴───┘
        0   1   1   2   ← Column sums

  ┌──────────────────┬─────────────┬──────────────────┐
  │ Graph Type       │ Row Sum     │ Column Sum       │
  ├──────────────────┼─────────────┼──────────────────┤
  │ Undirected       │ DEGREE      │ DEGREE (same)    │
  │ Directed         │ OUT-DEGREE  │ IN-DEGREE        │
  └──────────────────┴─────────────┴──────────────────┘
```

---

## In Code

```python
matrix = [
#    A  B  C  D
    [0, 1, 1, 0],   # A
    [1, 0, 0, 1],   # B
    [1, 0, 0, 1],   # C
    [0, 1, 1, 0],   # D
]

# "Is A connected to B?"
print(matrix[0][1])   # → 1 → YES   (instant lookup!)

# "All neighbors of A?"
neighbors = [v for v in range(4) if matrix[0][v] == 1]
print(neighbors)      # → [1, 2] → B and C  (must scan full row)
```

---

## When to Use (and When Not To)

```
  ┌──────────────────────┬──────────────────────────────┐
  │       GREAT AT       │        BAD AT                │
  ├──────────────────────┼──────────────────────────────┤
  │ Edge lookup: O(1)    │ Space: O(V²) always          │
  │ "Does A→B exist?"    │ 1000 nodes = 1,000,000 cells │
  │ instant answer       │ even if only 10 edges exist  │
  ├──────────────────────┼──────────────────────────────┤
  │ Dense graphs         │ Sparse graphs                │
  │ (many edges)         │ (few edges = mostly zeros)   │
  ├──────────────────────┼──────────────────────────────┤
  │ Matrix math          │ Adding/removing vertices     │
  │ (ML, shortest paths) │ (must resize whole matrix)   │
  └──────────────────────┴──────────────────────────────┘
```
