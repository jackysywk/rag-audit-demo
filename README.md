# RAG Audit Trail — Demonstration

A simulated Retrieval-Augmented Generation (RAG) system built to accompany the paper *"Rethinking Audit Trails for Agentic Retrieval Systems and Existing Regulatory Frameworks."*

This demo illustrates two structural gaps that agentic AI systems create for traditional audit logging:
1. **Log Explosion** — a single user query triggers a cascade of internal retrieval calls, each generating log entries with no recorded causal chain.
2. **Responsibility Attribution** — the agent autonomously decides what to retrieve, potentially accessing data the user never asked for and never sees.

All data, documents, queries, and responses are entirely fictional. No real data is stored or transmitted. No AI model is called.

## Try It

Open `index.html` in a browser, or visit the live version at:

```
https://jackysywk.github.io/rag-audit-demo/
```

## Modes

| Mode | Description |
|------|-------------|
| **Simple** | Pure LLM without access to company data — the AI cannot answer. |
| **RAG** | Single-step document retrieval — shows which chunks were retrieved, used, and logged. |
| **Agentic** | Autonomous multi-step retrieval — the agent decides what to search and when, illustrating log explosion and attribution gaps. |

## Structure

- `index.html` — self-contained demo (HTML + CSS + JS)
- `data.json` — mock corpus of 7 fictional company documents with sensitivity labels
