# Contributing

Thank you for your interest in contributing to Nouse.

The most valuable contribution right now is **domain-specific question banks** — the benchmark needs to be validated across many domains before the Intent Disambiguation Effect can be considered well-established.

---

## What we need most

### Domain question banks

A question bank is a set of questions designed to test relational knowledge in a specific domain. Examples:

- Molecular biology (gene → protein → pathway relations)
- Legal (statute → case → precedent relations)
- Software architecture (component → dependency → interface relations)
- Medicine (symptom → diagnosis → treatment relations)

A good question requires knowing *how* two concepts relate, not just *what* they are. General knowledge answers should fail. Graph-grounded answers should succeed.

**Format** (`eval/questions.json`):

```json
{
  "id": "q001",
  "question": "What is the relationship between X and Y?",
  "expected_keywords": ["relation_type", "key_term_1", "key_term_2"],
  "domain": "your_domain",
  "difficulty": "medium"
}
```

---

## How to contribute

### 1. Fork the repository

```bash
git clone https://github.com/base76-research-lab/NoUse
cd NoUse
pip install -e ".[dev]"
```

### 2. Add your question bank

Create a file in `eval/domains/`:

```bash
eval/domains/your_domain_questions.json
```

Use the same format as `eval/questions.json`.

### 3. Run the benchmark on your questions

```bash
python eval/run_eval.py \
  --questions eval/domains/your_domain_questions.json \
  --small cerebras/llama3.1-8b \
  --large groq/llama-3.3-70b-versatile \
  --n 30
```

### 4. Submit a pull request

Include your results in `eval/RESULTS.md` and open a PR. We review all contributions.

---

## Other contributions

### Bug reports

Open an issue at [github.com/base76-research-lab/NoUse/issues](https://github.com/base76-research-lab/NoUse/issues).

Include:
- Python version
- OS
- Steps to reproduce
- Expected vs actual behaviour

### Code contributions

Before opening a PR for a significant change, open an issue first to discuss the approach.

Run existing tests before submitting:

```bash
pytest tests/
```

### Documentation

Improvements to this wiki or the main README are welcome. Open a PR against the wiki repo:

```
https://github.com/base76-research-lab/NoUse.wiki.git
```

---

## Contact

Questions, ideas, or just want to talk about the project?

| | |
|--|--|
| 𝕏 / Twitter | [@Q_for_qualia](https://x.com/Q_for_qualia) |
| LinkedIn | [bjornshomelab](https://www.linkedin.com/in/bjornshomelab/) |
| Email | bjorn@base76research.com |
| Issues | [GitHub Issues](https://github.com/base76-research-lab/NoUse/issues) |

---

## Code of conduct

Be direct and constructive. This is a research project — disagreement about methodology is expected and welcome. Personal attacks are not.

---

## License

All contributions are made under the [MIT License](https://github.com/base76-research-lab/NoUse/blob/main/LICENSE).
