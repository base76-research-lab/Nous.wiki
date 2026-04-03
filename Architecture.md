# Architecture

Nouse is built around a single idea: **relations, not chunks**.

Most memory systems for LLMs retrieve text fragments. Nouse extracts typed, weighted, evidence-scored *connections* between concepts — and injects a compact structured context block at query time.

---

## Overview

```
Your files, conversations, research
               ↓
        nouse daemon
               ↓
     DeepDive extraction
     (concepts + relations)
               ↓
      KuzuDB knowledge graph
               ↓
      Hebbian weight update
               ↓
      NightRun consolidation
               ↓
    brain.query() → context_block()
               ↓
       Any LLM prompt
```

---

## Knowledge graph

The graph is stored in [KuzuDB](https://kuzudb.com/) — an embedded graph database with no external server required.

Each **node** is a concept (entity, idea, term) with:
- `name` — canonical label
- `weight` — current activation strength (Hebbian)
- `evidence_score` — how well-supported the node is
- `domain` — e.g. `machine_learning`, `biology`, `codebase`

Each **edge** is a typed relation between two concepts:
- `relation_type` — e.g. `USES`, `EXTENDS`, `CONTRADICTS`, `DEPENDS_ON`
- `weight` — edge strength, updated on each traversal
- `evidence` — source references

---

## Daemon

The daemon (`nouse daemon start`) runs as a background process (systemd service on Linux).

**Responsibilities:**
1. Watch configured sources (files, chat logs, browser bookmarks)
2. Trigger **DeepDive** extraction on new content
3. Run **Hebbian updates** as the graph is queried
4. Schedule **NightRun** consolidation (default: 02:00 local time)
5. Run **Ghost Q** to enrich weak nodes via LLM questioning

Source config: `~/.config/nouse/sources.yaml`

---

## DeepDive

When new content arrives, DeepDive runs a 5-step extraction pipeline:

1. **Segment** — split content into logical units
2. **Extract concepts** — identify named entities, ideas, terms
3. **Extract relations** — identify typed connections between concepts
4. **Resolve duplicates** — merge new nodes with existing graph nodes
5. **Score evidence** — assign initial weight and evidence score

DeepDive uses your configured LLM (local or API). It runs asynchronously — the daemon queues jobs and processes them in the background.

---

## Hebbian learning

> *"Neurons that fire together wire together."*

Every time a node or edge is traversed during a `brain.query()`, its weight increases. Weights decay over time if not reinforced. This means:

- Concepts you work with regularly stay prominent
- Forgotten concepts fade naturally
- No manual curation required

Weight update formula:

```
w_new = w_old + η · activation − λ · w_old
```

Where `η` is the learning rate and `λ` is the decay constant (both configurable).

---

## NightRun

NightRun is a 9-phase nightly consolidation job:

| Phase | Action |
|-------|--------|
| 1 | Prune edges below weight threshold |
| 2 | Merge near-duplicate nodes |
| 3 | Recompute evidence scores |
| 4 | Promote high-evidence edges to axioms |
| 5 | Demote stale axioms |
| 6 | Rebuild domain index |
| 7 | Compact graph storage |
| 8 | Generate graph stats |
| 9 | Write consolidation report |

---

## Ghost Q

Ghost Q runs after NightRun. It identifies nodes with low evidence scores and generates targeted questions to a configured LLM — then injects the answers back into the graph as new relations.

This means the graph actively seeks to fill its own gaps overnight.

---

## Knowledge Escalation

`brain.query()` runs a 3-level escalation:

| Level | Description |
|-------|-------------|
| 1 — Direct | Exact match on node name or alias |
| 2 — Semantic | Weighted neighbourhood traversal |
| 3 — Inferred | Cross-domain bridge via shared relations |

The result includes confidence score and the escalation level reached.

---

## Source layout

```
src/nouse/
├── inject.py              # Public API: attach(), NouseBrain, Axiom, QueryResult
├── field/
│   └── surface.py         # KuzuDB graph interface
├── daemon/
│   ├── main.py            # Autonomous learning loop
│   ├── nightrun.py        # Nightly consolidation (9 phases)
│   ├── node_deepdive.py   # 5-step concept extraction
│   └── ghost_q.py         # LLM-driven graph enrichment
└── search/
    └── escalator.py       # 3-level knowledge escalation
```

---

## Related

- [[Getting Started]] — run Nouse in 3 minutes
- [[Benchmark]] — quantified proof of the approach
- [[Intent Disambiguation Effect]] — the theory behind the results
