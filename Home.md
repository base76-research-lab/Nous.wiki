# Home

<p align="center">
  <img src="https://raw.githubusercontent.com/base76-research-lab/NoUse/main/IMG/Nouse.png" width="180" alt="Nouse logo"/>
</p>

**Nouse** (νοῦς, Greek: *mind*) is a persistent, self-growing knowledge graph that attaches to any LLM as a domain memory substrate.

Works with any model — OpenAI, Anthropic, Groq, Cerebras, Ollama, or anything local.

---

## The result that motivated this

| Model | Memory | Score | Questions |
|-------|--------|------:|----------:|
| llama3.1-8b | — | 46% | 60 |
| llama-3.3-70b | — | 47% | 60 |
| **llama3.1-8b** | **✓ Nouse** | **96%** | **60** |

An 8B model with Nouse outperforms a 70B model without it.

The effect is not about retrieval. It is about **disambiguation** — a small, precise memory signal redirects the model's existing priors onto the correct frame. We call this the **Intent Disambiguation Effect**.

→ [[Benchmark]] — full methodology and how to reproduce

---

## Quick start

```bash
pip install nouse
```

```python
import nouse

brain = nouse.attach()
context = brain.query("your question").context_block()
# inject context into any LLM prompt
```

→ [[Getting Started]] — complete walkthrough including daemon setup

---

## Wiki pages

| Page | Description |
|------|-------------|
| [[Getting Started]] | Install, daemon setup, first query |
| [[Architecture]] | Knowledge graph, Hebbian learning, NightRun |
| [[Benchmark]] | Full results, methodology, how to reproduce |
| [[Intent Disambiguation Effect]] | The theory behind the results |
| [[Contributing]] | How to contribute domain question banks |
| [[FAQ]] | Common questions |

---

## Links

- **PyPI:** [pypi.org/project/nouse](https://pypi.org/project/nouse/)
- **GitHub:** [base76-research-lab/NoUse](https://github.com/base76-research-lab/NoUse)
- **License:** MIT — Björn Wikström / Base76 Research Lab

---

## Contact

| | |
|--|--|
| 𝕏 / Twitter | [@Q_for_qualia](https://x.com/Q_for_qualia) |
| LinkedIn | [bjornshomelab](https://www.linkedin.com/in/bjornshomelab/) |
| Email | bjorn@base76research.com |
| Issues | [GitHub Issues](https://github.com/base76-research-lab/NoUse/issues) |

