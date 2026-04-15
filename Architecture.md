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

## Brain Atlas — Spatial Organization

The knowledge graph is organized as a brain. Each domain is classified into one
of 11 brain regions with 3D spatial coordinates. This is not decoration — distance
between regions attenuates signals (volume transmission), prevents hub formation,
and creates the conditions for bisociation.

```
Prefrontal cortex    [0, 25, 105]   — Metacognition, synthesis
Frontal lobe         [0, 0, 85]     — Logic, decision-making
Parietal lobe        [0, 65, 40]    — Integration, spatial reasoning
Temporal lobe (L)    [-85, 0, 0]    — Language, semantics
Temporal lobe (R)    [85, 0, 0]     — Creativity, music
Occipital lobe       [0, 0, -85]    — Pattern recognition
Hippocampus          [0, -40, 10]   — Memory, new connections
Amygdala             [32, -52, 12]  — Emotional weighting, risk
Cerebellum           [0, -82, -55]  — Procedural, automatic
Brainstem            [0, -105, 0]   — Axioms, fundamentals
Corpus callosum      [0, 0, 0]      — Cross-domain bridges
```

Signal concentration attenuates with distance: `concentration = source × e^(-d/λ)`.
Near regions receive strong signal (reliable inference). Far regions receive
attenuated signal (exploratory, not overwhelming). Bridge regions at intermediate
distance receive just enough for bisociation.

### Slagsida (Lopsidedness)

A critical diagnostic: the distribution of concepts across brain regions. Current
state shows 88% in Parietal + Brainstem, with Frontal, Hippocampus, and Amygdala
critically underrepresented. This structural imbalance is the root cause of
missing bisociation — the system can classify but cannot decide, remember, or
assess risk.

### Sweet Spot Calibration

Each nervbana (domain pair) has an optimal axion density for bisociation:

- **k < k_min**: isolation — no cross-domain signal propagation
- **k_min ≤ k ≤ k_sweet**: sweet spot — bisociation emerges
- **k > k_sweet**: rigidity — overfitting, lockup

where k_min = ln(max(|A|,|B|)) and k_sweet = c × k_min (c ≈ 2.5). This is a
Yerkes-Dodson curve for knowledge graphs: creativity is not a monotonic function
of connectivity.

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
