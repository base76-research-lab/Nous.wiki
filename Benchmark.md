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

## Evidence ledger

The current, honest state of every saved run — status, model, summary, and
what's missing before it counts as a citable claim — lives in
[`eval/RESULTS_INDEX.md`](https://github.com/base76-research-lab/Nous/blob/main/eval/RESULTS_INDEX.md)
in the main repo. That file is the source of truth for numbers; this page
describes the protocol, not results.

**Run lifecycle:** a run starts *exploratory* the moment it finishes. It only
becomes *citable* after a human reviews it and adds a line to
`RESULTS_INDEX.md` recording: commit SHA and package version, dataset
identifier and hash, model/provider/prompts/sampling/seed, isolated graph
state, raw model and judge responses, scorer version, and invalid-record
count. `eval/run_eval.py` prints a results table but does not write that line
itself — review is a manual, deliberate step.

**Rule:** no numeric claim about Nous's effect, anywhere (this wiki, the
README, a social post), without a run ID present in `RESULTS_INDEX.md`.

### FNC-Bench

FNC-Bench is the epistemic benchmark suite under `eval/fnc_bench/`. Two of
the six metrics described below have working scorer code today (GDP, LPI);
the rest (EHR, CC, ECS, CLC) are designed but not yet implemented — this page
previously implied all six were equally real, which wasn't accurate.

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

No established benchmark measures longitudinal epistemic state directly;
FNC-Bench and TruthfulQA are partial proxies, not a complete answer.

---

## Usage

```bash
python eval/generate_questions.py --n 60
python eval/run_eval.py --small cerebras/llama3.1-8b --large groq/llama-3.3-70b-versatile --n 60 --no-judge
```

See [`eval/RESULTS_INDEX.md`](https://github.com/base76-research-lab/Nous/blob/main/eval/RESULTS_INDEX.md)
for what to do with the output before citing it anywhere.

---

## Related

- [[The Larynx Problem]]
- [[Architecture]]
- [[Getting Started]]
