# Knowledge Graphs

**Book section:** Chapter 3 — Graph-Like Data Models
**Topic:** How search engines use knowledge graphs, Wikidata

---

## What Is a Knowledge Graph?

A giant graph of real-world facts used by search engines (Google, Bing) to power info boxes in search results.

```
  Entities = vertices (Tesla, Elon Musk, Austin)
  Facts    = edges    (FOUNDED_BY, HQ_IN, BORN_IN)

  Q478214 (Tesla) ──founded_by──▶ Q317521 (Elon Musk)
                   ──headquarters──▶ Q30116 (Austin)
                   ──country──▶ Q30 (USA)
```

---

## Where Does the Data Come From?

```
  ┌────────────────────┬──────────────────────┬────────────────────┐
  │                    │ Crawling websites    │ Wikidata           │
  ├────────────────────┼──────────────────────┼────────────────────┤
  │ Data format        │ Raw text (messy)     │ Structured (clean) │
  │ Extraction         │ AI/NLP needed        │ Direct import      │
  │ Scale              │ Billions of pages    │ ~100M entities     │
  │ Accuracy           │ Can have errors      │ Community-verified │
  └────────────────────┴──────────────────────┴────────────────────┘
```

---

## How Wikidata Works

Wikidata is **not automated** — volunteers enter facts via structured forms. The graph emerges naturally because items link to other items.

```
  ┌───────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────┐
  │ Volunteers│     │  Wikidata    │     │  Published   │     │  Google  │
  │ enter     │────▶│  stores as   │────▶│  as JSON /   │────▶│  imports │
  │ facts via │     │  items +     │     │  SPARQL /    │     │  into its│
  │ forms     │     │  properties  │     │  data dumps  │     │  Knowledge│
  │           │     │  (links =    │     │              │     │  Graph   │
  │           │     │   edges)     │     │              │     │          │
  └───────────┘     └──────────────┘     └──────────────┘     └──────────┘
```

---

## Wikidata Reliability

```
  ┌──────────────────┬──────────────────────────────┐
  │ Strength         │ Weakness                     │
  ├──────────────────┼──────────────────────────────┤
  │ Community-edited │ Anyone can edit (vandalism)   │
  │ References exist │ Many facts still unsourced    │
  │ Bots check rules │ Bots can't verify truth       │
  │ Edit history     │ Less-known entities = less    │
  │ (reversible)     │ reliable                      │
  └──────────────────┴──────────────────────────────┘
```

Google cross-checks Wikidata with its own web crawling to verify facts from multiple sources.
