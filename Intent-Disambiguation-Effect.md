# Intent Disambiguation Effect

## The core observation

In our benchmark, an 8-billion parameter model with Nouse memory scored **96%** on domain-specific questions. A 70-billion parameter model without memory scored **47%**. Same questions. Same prompt format. The only variable was whether structured relational context was injected.

This is not a retrieval result. It is a **disambiguation result**.

---

## What disambiguation means here

A large language model already contains vast amounts of general knowledge. When you ask it a domain-specific question, it does not lack knowledge about the topic in general — it lacks knowledge about *which frame to apply* given your specific context.

**Example:**

> *"What is the relation between NightRun and hippocampal replay?"*

A 70B model gives a reasonable neuroscience answer about memory consolidation during sleep. This is not wrong — it is drawing on real knowledge about hippocampal replay.

But in the Nouse graph, `NightRun` is a specific software component — a nightly consolidation job that is *designed by analogy with* hippocampal replay. The model's general knowledge activates the wrong frame.

With Nouse context injected:

> *"NightRun is analogous to hippocampal replay (uncertainty=0.55). NightRun modifies consolidation."*

The model immediately locks onto the correct frame and answers precisely.

---

## The mechanism

```
User question
      ↓
Nouse graph traversal
      ↓
Structured context block:
  "X [relation_type] Y (evidence=0.81)"
  "A [is_analogous_to] B (uncertainty=0.45)"
      ↓
LLM receives context + question
      ↓
Model's existing priors redirected
onto the domain-specific frame
      ↓
Correct answer
```

The context block does not need to contain the answer. It needs to contain enough relational signal to suppress competing interpretations and activate the correct one.

---

## Why small models benefit more

Large models are better at holding competing interpretations in balance — which is exactly the capability that makes them fail on disambiguation tasks. They are more likely to generate a fluent, plausible answer grounded in the *wrong* frame.

Small models have weaker priors overall. A precise context block overrides their uncertainty more completely. Given the right frame, they answer correctly and concisely.

This explains why the 8B + Nouse result is not just better than 8B alone — it is better than 70B alone by a wide margin.

---

## Implications

1. **Domain specificity is the bottleneck** — not model size. A 70B model trained on the internet does not know about your codebase, your research, your terminology. No amount of scale fixes private knowledge.

2. **RAG is not the solution** — RAG retrieves text chunks. Chunks carry too much noise and too little structure to reliably trigger frame selection. Typed, weighted, evidence-scored relations are more efficient signals.

3. **Memory compounds** — because Nouse uses Hebbian learning, the graph strengthens around the concepts you actually use. Over time, the disambiguation signal gets more precise, not less.

---

## The hypothesis

```
small model + Nouse[domain]  >  large model without Nouse
```

We have initial evidence for this in our benchmark. It needs to be tested across:

- More domains (biology, law, medicine, engineering)
- More model pairs
- With LLM-judge scoring instead of keyword matching
- With frozen, published question sets for reproducibility

This is an open research question. Contributions are welcome.

---

## Related

- [[Benchmark]] — the data behind this theory
- [[Architecture]] — how the knowledge graph produces relational context
- [[Contributing]] — how to contribute domain question banks to test the hypothesis further
