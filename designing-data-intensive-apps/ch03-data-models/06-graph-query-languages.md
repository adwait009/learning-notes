# Graph Query Languages — Overview

**Book section:** Chapter 3 — Graph-Like Data Models
**Topic:** The four query languages covered in the book + SQL

---

## Why Only 4 Languages?

Many graph query languages exist, but the book picks a **representative sample** — a small selection that covers the variety of the whole group.

```
  ┌─────────────┬──────────────────────────────────┐
  │ Language    │ Represents                       │
  ├─────────────┼──────────────────────────────────┤
  │ Cypher      │ pattern-matching style            │
  │ SPARQL      │ triple-store / RDF style          │
  │ Datalog     │ logic / rule-based style          │
  │ GraphQL     │ API query style                   │
  │ SQL         │ "can relational do it too?"        │
  └─────────────┴──────────────────────────────────┘
```

Learning these covers the major categories. Others (like Gremlin) are similar enough to one of these that you'd recognize the patterns.
