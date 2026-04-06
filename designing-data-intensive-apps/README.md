# Designing Data-Intensive Applications (2nd Edition) — Reading Notes

**Author:** Martin Kleppmann, Chris Riccomini

---

## Progress

| Chapter | Topic | Status |
|---------|-------|--------|
| Ch 1 | Trade-Offs in Data Systems Architecture | |
| Ch 2 | Defining Nonfunctional Requirements | |
| Ch 3 | Data Models and Query Languages | In Progress |
| Ch 4 | Storage and Retrieval | |
| Ch 5 | Encoding and Evolution | |
| Ch 6 | Replication | |
| Ch 7 | Sharding | |
| Ch 8 | Transactions | |
| Ch 9 | The Trouble with Distributed Systems | |
| Ch 10 | Consistency and Consensus | |
| Ch 11 | Batch Processing | |
| Ch 12 | Stream Processing | |
| Ch 13 | A Philosophy of Streaming Systems | |

---

## Chapter 3 Notes

- [Graph Data Models](ch03-data-models/01-graph-data-models.md) — vertices, edges, properties, and when to use graphs over relational
- [Adjacency List](ch03-data-models/02-adjacency-list.md) — storing graphs as neighbor lists, why good for traversals
- [Adjacency Matrix](ch03-data-models/03-adjacency-matrix.md) — storing graphs as 2D grids, directed/undirected, weighted, degree
- [List vs Matrix](ch03-data-models/04-list-vs-matrix.md) — why list for traversals (CPU), why matrix for ML (GPU)
- [Knowledge Graphs](ch03-data-models/05-knowledge-graphs.md) — how search engines use graphs, Wikidata pipeline and reliability
- [Graph Query Languages](ch03-data-models/06-graph-query-languages.md) — overview of Cypher, SPARQL, Datalog, GraphQL, SQL
