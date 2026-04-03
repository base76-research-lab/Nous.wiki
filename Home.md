# Welcome to the Nouse Wiki

![alt](https://github.com/base76-research-lab/NoUse/blob/main/IMG/Nouse.png)

Nouse (νοῦς, Greek: mind) is a persistent, self-growing knowledge graph that attaches to any LLM as a domain memory substrate.
It works with any model — @OpenAI, @Anthropic, @Groq, @Cerebras, @Ollama, or anything local.

# Why Nouse exists
LLMs are powerful but stateless. Every conversation starts from zero. Nouse solves this by maintaining a typed, weighted knowledge graph that grows continuously from your documents, conversations, and research — and injects structured context into any LLM prompt at query time.

The effect is not about retrieval. It is about disambiguation — a small, precise memory signal redirects the model's existing priors onto the correct frame.

We call this the Intent Disambiguation Effect.

# The result that motivated this: 

## Model	Memory	Score
llama3.1-8b	> ✗	46%
llama-3.3-70b	✗	47%
llama3.1-8b	✓ Nouse	96%

60 domain-specific questions. Same prompt. The only variable was memory.

→ See [[https://github.com/base76-research-lab/NoUse/blob/main/eval/RESULTS.md]] for full methodology and results.

# Quick start

import nouse
brain = nouse.attach()

context = brain.query("your question").context_block()
# inject context into your LLM prompt

→ See [[[getting strated](https://github.com/base76-research-lab/NoUse?tab=readme-ov-file)]] for a complete walkthrough.


# Links
PyPI: [pypi.org/project/nouse](vscode-file://vscode-app/snap/code/230/usr/share/code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

GitHub: [base76-research-lab/NoUse](vscode-file://vscode-app/snap/code/230/usr/share/code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

License: MIT — Björn Wikström / Base76 Research Lab

