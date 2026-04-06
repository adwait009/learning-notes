# Adjacency List

**Book section:** Chapter 3 — Graph-Like Data Models
**Topic:** Storing graphs — Adjacency List representation

---

## What Is It?

Each vertex keeps a **list of its neighbors** (the vertices it connects to).

```
  Graph:

      A ────── B
      │        │
      │        │
      C ────── D ────── E


  Adjacency List:

  ┌────────┬──────────────────┐
  │ Vertex │ Neighbors        │
  ├────────┼──────────────────┤
  │   A    │  [ B, C ]        │
  │   B    │  [ A, D ]        │
  │   C    │  [ A, D ]        │
  │   D    │  [ B, C, E ]     │
  │   E    │  [ D ]           │
  └────────┴──────────────────┘
```

---

## Directed Graph Version

When edges have direction, only the **outgoing** neighbors are listed:

```
      A ──────▶ B
      │         │
      ▼         ▼
      C ──────▶ D ──────▶ E


  ┌────────┬──────────────────┐
  │ Vertex │ Points to →      │
  ├────────┼──────────────────┤
  │   A    │  [ B, C ]        │
  │   B    │  [ D ]           │
  │   C    │  [ D ]           │
  │   D    │  [ E ]           │
  │   E    │  [ ]             │  ← no outgoing edges
  └────────┴──────────────────┘
```

---

## In Code

```python
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['B', 'C', 'E'],
    'E': ['D']
}

# "Who are A's neighbors?"
print(graph['A'])        # → ['B', 'C']

# "Is there an edge A → D?"
print('D' in graph['A']) # → False
```

---

## Why Adjacency List is Great for Traversals (BFS/DFS)

Traversals repeatedly ask: **"What are the neighbors of THIS node?"**

```
  Graph:    A ─── B
            │     │
            │     │
            C ─── D ─── E


  ADJACENCY LIST — "Neighbors of A?"

  A → [ B, C ]       ← just read this list. DONE.

  Cost: O(2) — you only read 2 items because A has 2 neighbors.
```

Compare with matrix approach for the same question:

```
  ADJACENCY MATRIX — "Neighbors of A?"

       A   B   C   D   E
  A [  0   1   1   0   0  ]  ← must scan ALL 5 cells

  Cost: O(5) — check every vertex even if most are 0
```

### The difference at scale:

```
  Graph with 1000 nodes.
  Node A has only 3 friends.

  LIST approach:
  ┌────────────────────────────────────┐
  │  A → [ X, Y, Z ]                  │
  │        ↑  ↑  ↑                     │
  │        3 lookups. Done.            │
  │        Cost: O(3)                  │
  └────────────────────────────────────┘

  MATRIX approach:
  ┌────────────────────────────────────┐
  │  A → [ 0 0 0 1 0 0 0 ... 0 1 0 1] │
  │        ↑ ↑ ↑ ↑ ↑ ↑ ↑     ↑ ↑ ↑ ↑  │
  │        scan ALL 1000 cells          │
  │        just to find 3 ones          │
  │        Cost: O(1000)               │
  └────────────────────────────────────┘
```

### BFS full traversal comparison:

```
  BFS from A visiting every node:

  ADJACENCY LIST                    ADJACENCY MATRIX

  Visit A → read [B,C]             Visit A → scan [0,1,1,0,0]
       2 lookups                         5 lookups

  Visit B → read [A,D]             Visit B → scan [1,0,0,1,0]
       2 lookups                         5 lookups

  Visit C → read [A,D]             Visit C → scan [1,0,0,1,0]
       2 lookups                         5 lookups

  Visit D → read [B,C,E]           Visit D → scan [0,1,1,0,1]
       3 lookups                         5 lookups

  Visit E → read [D]               Visit E → scan [0,0,0,1,0]
       1 lookup                          5 lookups
  ─────────────                     ─────────────
  Total: 10 lookups                 Total: 25 lookups
         O(V + E)                          O(V²)
```

---

## Key Takeaway

```
  List cost  = O(number of actual neighbors)
               you ONLY read what exists

  Matrix cost = O(total number of vertices)
               you scan EVERYTHING, even blanks
```
