# Architecture

`Nous` is built around a simple but category-shifting idea:

**relations, evidence, and uncertainty should persist outside the transient output surface of a language model.**

---

## High-level structure

```text
files, notes, chats, research
            ↓
       extraction loop
            ↓
 typed relations + evidence + uncertainty
            ↓
   local epistemic graph substrate
            ↓
  query / contradiction / calibration layer
            ↓
   grounded context for any LLM
```

---

## What Nous is not

`Nous` is not just:

- a vector store
- a chunk retriever
- a session transcript cache
- a wrapper that decorates answers after the fact

It is a persistent substrate that changes with use.

---

## Core properties

### 1. Typed relational memory

The basic unit is not a document chunk. It is a relation between concepts, with support for:

- evidence
- uncertainty
- revision
- contradiction handling

### 2. Persistent epistemic state

`Nous` does not only answer. It maintains an internal state that can distinguish between:

- grounded knowledge
- weak indications
- unresolved gaps
- contradictory claims

### 3. Continuous cognitive loop

The system is designed to live between interactions, not only during them. It can ingest, consolidate, revise, and prepare future structure asynchronously.

### 4. Plasticity

The substrate is intended to change as it learns. Benchmarking it therefore requires attention to how the structure evolves over time, not only to what a single answer looks like.

### 5. Bisociation

An important capability target is coherent bridge formation across domains: not only retrieving what is nearby, but discovering what becomes meaningful when distant structures connect.

---

## Runtime orientation

The current repo is local-first and graph-centered.

In practical terms, that means:

- the public Python package remains `nouse`
- the runtime graph layer is local
- the substrate can ground multiple model providers
- benchmark work increasingly depends on internal epistemic signals, not just response text

---

## Why the architecture matters for evaluation

If a system's identity lies partly in how it preserves belief, consolidates memory, revises uncertainty, and changes structure across time, then a single-turn benchmark cannot fully describe it.

That is why architecture and benchmark philosophy are linked so tightly in `Nous`.

---

## Related

- [[The Larynx Problem]]
- [[Benchmark]]
- [[Getting Started]]
- [[Intent Disambiguation Effect]]
