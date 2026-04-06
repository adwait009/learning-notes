# Graph Data Models

**Book section:** Chapter 3 — Data Models and Query Languages
**Topic:** Graph-Like Data Models

---

## Core Building Blocks

A graph has two fundamental pieces:

```
    ┌──────────────┐                         ┌──────────────┐
    │              │     ───── EDGE ─────▶   │              │
    │   VERTEX     │     (relationship)      │   VERTEX     │
    │   (node)     │                         │   (node)     │
    │              │     ◀── EDGE ──────     │              │
    └──────────────┘                         └──────────────┘

         "thing"            "connection"          "thing"
```

---

## Vocabulary

```
   ┌────────────────────────────────────────────┐
   │  VERTEX  =  node  =  entity  =  "a thing" │
   │  EDGE    =  arc   =  relation = "a link"   │
   │  LABEL   =  type of edge (FOLLOWS, etc.)   │
   │  PROPERTY = key:value on vertex or edge     │
   │  DEGREE  =  # of edges connected to vertex │
   │  PATH    =  sequence of vertices via edges  │
   └────────────────────────────────────────────┘
```

---

## Example: Social Network

```
              ┌──────────┐
              │  Alice   │
              │ age: 28  │
              └──────────┘
              ╱            ╲
    FOLLOWS  ╱              ╲  WORKS_AT
            ▼                ▼
    ┌──────────┐       ┌───────────┐
    │   Bob    │       │  Google   │
    │ age: 32  │       │ type: co  │
    └──────────┘       └───────────┘
            │                ▲
    LIVES_IN│                │ LOCATED_IN
            ▼                │
    ┌──────────┐       ┌───────────┐
    │  London  │       │    USA    │
    │ type:city│       │type:country│
    └──────────┘       └───────────┘
```

| | Vertices | Edges |
|---|---|---|
| **What** | Alice, Bob, Google, London, USA | FOLLOWS, WORKS_AT, LIVES_IN, LOCATED_IN |
| **Have** | Properties (age, type) | Direction + label |
| **Key idea** | Different types coexist in one graph | Different relationship types too |

---

## Homogeneous vs Heterogeneous Data

```
  Homogeneous (relational):  all rows same columns — Users table
  Heterogeneous (graph):     vertices can be people, companies, cities — all mixed
```

Graphs naturally handle heterogeneous data. Relational tables expect every row to look the same.

---

## Why Graphs? vs Relational

```
   RELATIONAL (tables)              GRAPH (flexible)

   ┌────┬────┬────┐
   │ id │name│ .. │                 Alice ──FOLLOWS──▶ Bob
   ├────┼────┼────┤                   │
   │ 1  │Ali │    │                WORKS_AT
   │ 2  │Bob │    │                   │
   └────┴────┴────┘                   ▼
   + JOIN table                    Google
   + JOIN table
   + JOIN table                    One hop = one edge
   = many JOINs                    No JOINs needed!
```

| Scenario | Relational | Graph |
|----------|-----------|-------|
| "Friends of friends of friends" | 3 nested JOINs | Traverse 3 edges |
| Add new relationship type | New table + schema change | Just add an edge |
| Mixed entity types | Multiple tables | All vertices in one place |
