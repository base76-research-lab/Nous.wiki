# Getting Started

## Requirements

- Python 3.13+
- Linux or macOS (Windows via WSL)

---

## Install

```bash
pip install nouse
```

---

## Start the daemon

The Nous daemon runs in the background, watching your files and continuously growing the knowledge graph.

```bash
nouse daemon start
```

Check that it is running:

```bash
nouse status
```

The graph is stored at `~/.local/share/nouse/field.sqlite`.

To have the daemon start automatically on boot (Linux):

```bash
systemctl --user enable nouse-daemon
systemctl --user start nouse-daemon
```

---

## First query

```python
import nouse

brain = nouse.attach()
result = brain.query("transformer attention mechanism")

print(result.context_block())   # structured context — inject into your LLM prompt
print(result.confidence)        # 0.0 – 1.0
print(result.strong_axioms())   # high-evidence relations only
```

---

## Inject into any LLM

Nous is provider-agnostic. You handle the LLM call — Nous handles the memory.

**OpenAI**
```python
import openai, nouse

brain = nouse.attach()
context = brain.query(user_question).context_block()

response = openai.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": context},
        {"role": "user",   "content": user_question},
    ]
)
```

**Anthropic**
```python
import anthropic, nouse

brain = nouse.attach()
context = brain.query(user_question).context_block()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-3-haiku-20240307",
    system=context,
    messages=[{"role": "user", "content": user_question}],
    max_tokens=1024,
)
```

**Ollama (local)**
```python
import requests, nouse

brain = nouse.attach()
context = brain.query(user_question).context_block()

response = requests.post("http://localhost:11434/api/chat", json={
    "model": "llama3.1",
    "messages": [
        {"role": "system", "content": context},
        {"role": "user",   "content": user_question},
    ]
})
```

---

## Interactive REPL

```bash
nouse run
```

Opens an interactive session with memory fully loaded.

---

## Next steps

- [[Architecture]] — how the knowledge graph works
- [[Benchmark]] — the evaluation protocol and current evidence status
- [[Contributing]] — add your own domain question bank
