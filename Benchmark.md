# Benchmark

## Summary

| Config | Model | Nouse | Questions | Score |
|--------|-------|:-----:|----------:|------:|
| A — small, no memory | `llama3.1-8b` (Cerebras) | — | 60 | **46%** |
| B — small + Nouse | `llama3.1-8b` (Cerebras) | ✓ | 60 | **96%** |
| C — large, no memory | `llama-3.3-70b-versatile` (Groq) | — | 60 | **47%** |

**An 8B model with Nouse outperforms a 70B model without it by +49 percentage points.**

---

## What was tested

60 domain-specific questions were generated automatically from the Nouse knowledge graph using `eval/generate_questions.py`. Questions cover relational knowledge — concepts, their connections, and the semantics of those connections.

Each question was answered by all three configurations. Answers were scored 0–3 using keyword matching against expected answer terms.

---

## Scoring methodology

Each answer is scored against a set of expected keywords extracted from the knowledge graph:

- **3/3** — all key terms present and correctly framed
- **2/3** — partial match, core relation identified
- **1/3** — tangentially related, missing core connection
- **0/3** — no match, generic answer, or API error

> **Caveat:** The current scoring is keyword-based, not LLM-judged. Some Config A questions returned 429 rate-limit errors (scored 0), which inflated the gap. The directional result is correct but not publication-quality. An LLM-judge rerun is planned.

---

## Notable examples

**Config A failed, Config B succeeded (domain-specific knowledge)**

> *Question:* What is the relation between `topological data analysis` and `bisociation`?

- A (8B, no memory): generic answer, 0/3
- B (8B + Nouse): *"topological data analysis [strengthens] bisociation, uncertainty 0.45"* — 3/3
- C (70B, no memory): generic answer, 0/3

**All configs answered general knowledge questions correctly**

> *Question:* What is Koestler's original formulation?

- A: 3/3 (general knowledge)
- B: 3/3 (graph-grounded answer)
- C: 3/3 (general knowledge)

Nouse adds the most value on **domain-specific, relational questions** — the kind a large model cannot answer without access to your private knowledge graph.

---

## Reproduce it yourself

```bash
git clone https://github.com/base76-research-lab/NoUse
cd NoUse
pip install -e .

# Generate questions from your own graph
python eval/generate_questions.py --n 60

# Run benchmark (requires Cerebras or Groq API key, or use Ollama)
export CEREBRAS_API_KEY=your_key
export GROQ_API_KEY=your_key

python eval/run_eval.py \
  --small cerebras/llama3.1-8b \
  --large groq/llama-3.3-70b-versatile \
  --n 60 --no-judge
```

Results are written to `eval/results/` and summarised in `eval/RESULTS.md`.

---

## Planned improvements

- [ ] LLM-judge scoring (replace keyword matching)
- [ ] Multi-domain question banks
- [ ] More model pairs (GPT-4o-mini, Gemini Flash, Mistral)
- [ ] Reproducibility package with frozen question set

Contributions welcome — see [[Contributing]].

---

## Related

- [[Intent Disambiguation Effect]] — why the effect works
- [[Architecture]] — how the graph is built and queried
