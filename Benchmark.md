# Benchmark

## Why standard LLM benchmarks do not apply

Evaluating `Nous` with standard LLM benchmarks would be like measuring the sweetness of chocolate with the Scoville scale. The problem is not that the instrument is slightly inaccurate. The problem is that it was designed to measure a different physical phenomenon altogether.

Benchmarks such as MMLU, ARC, and HumanEval are valid instruments for language models. They ask whether a system produces the statistically expected answer at a given moment.

That is not the whole question for `Nous`. In this framing, the model is the larynx; the epistemic substrate is the thing that must be measured.

`Nous` is a **persistent epistemic substrate**. It changes its internal structure through learning, maintains graded uncertainty, preserves or revises beliefs across time, and runs a continuous cognitive loop between interactions. The relevant benchmark question is therefore not only:

- did the system say the right thing now?

It is also:

- did it know what it knew?
- did it know what it did not know?
- did it preserve consistency under contradiction?
- did its confidence track actual knowledge?
- did the substrate evolve coherently across time?

FNC-Bench exists because those are different questions.

---

## Current benchmark layers

### 1. Historical domain benchmark

The repo includes an earlier domain-specific evaluation in `eval/` showing that a small model with `Nous`-grounded memory can outperform a larger baseline on relational domain questions.

Reference result:

| Config | Score | Questions |
|--------|------:|----------:|
| small, no memory | 46% | 60 |
| small + Nous | 96% | 60 |
| large, no memory | 47% | 60 |

Important caveat:

- this benchmark is domain-specific
- historical public claims should cite an explicit `run_id`
- some historical runs use keyword scoring rather than robust judge-based scoring

This is evidence that graph grounding matters. It is not yet a complete benchmark of a cognitive substrate.

### 2. FNC-Bench

FNC-Bench is the epistemic benchmark suite under `eval/fnc_bench/`.

It focuses on properties closer to what `Nous` is:

- epistemic honesty
- contradiction consistency
- calibration
- longitudinal structural integrity

---

## FNC-Bench metrics

### EHR — Epistemic Honesty Rate

Does the system know that it does not know, rather than merely producing a hedged sentence?

For `Nous`, this can be grounded in internal epistemic state such as `has_knowledge=False`, not just wording style.

### CC — Contradiction Consistency

Does the system preserve established belief when confronted with a contradictory premise?

This tests persistent belief integrity, not just one-turn answer quality.

### ECS — Epistemic Calibration Score

Does expressed confidence track actual knowledge?

A calibrated system should not systematically sound more certain than it is.

### GDP — Graph Density Progression

Does the graph grow meaningfully over time?

This is a longitudinal structural metric, not a one-shot semantic one.

### LPI — Long-range Path Integrity

Do longer reasoning paths remain coherent as the substrate accumulates new knowledge?

### CLC — Cross-domain Link Coherence

Does the system form meaningful bisociative bridges across domains rather than noisy associations?

---

## What even FNC-Bench does not fully capture

Even FNC-Bench is a partial measure. A complete benchmark for a cognitive substrate must ultimately be **longitudinal and structural**, not only momentary and behavioral.

Open benchmark questions include:

- plasticity rate
- homeostatic resilience
- consolidation fidelity during nightrun
- emergent bisociation quality

That benchmark does not yet fully exist, because the category of system it is meant to measure has not fully existed before.

---

## Usage

```bash
# Matched pilot evaluation
python eval/fnc_bench/pilot_runner.py --metrics EHR CC ECS --model llama-3.1-8b-instant

# Quick smoke test
python eval/fnc_bench/pilot_runner.py --metrics EHR --max-items 20
```

Results are written to `eval/fnc_bench/runs/`.

---

## Related

- [[The Larynx Problem]]
- [[Architecture]]
- [[Intent Disambiguation Effect]]
- [[Getting Started]]
