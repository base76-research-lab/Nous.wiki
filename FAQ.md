# FAQ

## General

**Is Nouse a RAG system?**

No. RAG (Retrieval-Augmented Generation) retrieves text chunks from a vector store and appends them to the prompt. Nouse extracts *typed relational structure* from your content — concepts, the connections between them, and the evidence strength of each connection. The injected context block is compact, structured, and semantically precise. It is not a chunk of text.

---

**Does it work offline?**

Yes. Nouse itself runs entirely locally — the graph is stored on your machine at `~/.local/share/nouse/field.kuzu`. The daemon can use a local LLM (via Ollama) for extraction and enrichment. You only need an internet connection if you configure a cloud provider like Groq or Cerebras.

---

**Does it work with any LLM?**

Yes. Nouse is provider-agnostic. It injects a context string — you handle the LLM call. Any model that accepts a system prompt works: OpenAI, Anthropic, Mistral, Groq, Cerebras, Ollama, LM Studio, or a raw HTTP endpoint.

---

**Can it compete with NumPy in performance?**

Nouse is not a numerical computing library — it is a memory substrate for LLMs. It does not compete with NumPy any more than a database competes with NumPy. The comparison does not apply.

---

## Technical

**What database does Nouse use?**

[KuzuDB](https://kuzudb.com/) — an embedded graph database written in C++. No external server required. The graph is a single directory on disk.

**Important:** KuzuDB uses an exclusive write lock. Only one process can write to the graph at a time. Stop the daemon before running direct graph operations:

```bash
systemctl --user stop nouse-daemon
```

---

**How much disk space does the graph use?**

Depends on how much you feed it. A typical knowledge graph for a single software project or research domain uses 50–200 MB. KuzuDB compresses well; NightRun prunes weak edges nightly to keep the graph lean.

---

**Can I have multiple graphs?**

Not yet in the current version. Multiple graph support is planned. For now you can set a custom graph path:

```python
brain = nouse.attach(path="/custom/path/to/field.kuzu")
```

---

**What happens when the daemon is not running?**

`brain.query()` still works — it opens the graph in read-only mode. You just won't get new content extracted or Hebbian updates applied until the daemon is running again.

---

**Does Nouse store my data anywhere external?**

No. The graph is local. If you configure a cloud LLM provider (OpenAI, Groq, etc.) for extraction, your content is sent to that provider's API during the extraction step — the same as any LLM call you would make manually. Nouse does not add any additional telemetry or external storage.

---

## Benchmark

**The 96% result seems too good. What's the catch?**

A few important caveats:

1. The questions were generated *from the same graph* that was used to answer them. This tests whether the model can use the graph correctly — not whether the graph contains true knowledge.
2. Scoring is keyword-based, not LLM-judged. Some Config A answers scored 0 due to API rate-limit errors, which inflated the gap slightly.
3. The domain is Björn's own research graph — domain specificity is high, which is exactly where Nouse helps most.

The result is directionally correct and reproducible. It is not a general claim that Nouse makes every 8B model beat every 70B model on every task.

→ See [[Benchmark]] for full methodology.

---

**Can I run the benchmark on my own domain?**

Yes — that's encouraged. See [[Contributing]] for how to add your own question bank and submit results.

---

## About

**Who built this?**

Nouse is built by Björn Wikström at [Base76 Research Lab](https://github.com/base76-research-lab).

**What does "Nouse" mean?**

νοῦς (*nous*) is the ancient Greek word for mind, intellect, or reason. Aristotle used it to describe the faculty that apprehends first principles directly. It felt like the right name for a persistent domain mind.

**Is this production-ready?**

Not yet. Nouse is research-grade software. The core API is stable enough to use, but the daemon, NightRun, and Ghost Q components are still maturing. Use it, break it, report what you find.
