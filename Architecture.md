# Architecture

```mermaid
flowchart LR
    MD["Markdown docs<br/>data/"] --> ING["ingest.py<br/>chunk by heading,<br/>strip + validate<br/>policy front matter"]
    ING --> IDX[("Chroma index<br/>+ manifest:<br/>provenance, registry")]
    Q["Question"] --> RET["RAGEngine.retrieve<br/>vector or hybrid,<br/>cutoff + exact-term margin,<br/>split-section completion,<br/>policy status"]
    IDX --> RET
    RET --> GEN["Generation<br/>Claude (native citations)<br/>or DeepSeek"]
    RET --> API["api.py<br/>POST /retrieve<br/>contract 1.1"]
    GEN --> CLI["query.py / app.py"]
    API --> OA["obs-agent and<br/>other clients"]
```

| Component | File | What it does |
|---|---|---|
| Ingestion | [`ingest.py`](https://github.com/redbarron23/rag-observability/blob/main/ingest.py) | Splits Markdown into chunks by heading (never mid-paragraph), with a heading breadcrumb on each chunk, and embeds them locally with `all-MiniLM-L6-v2`. Only re-embeds changed files. Builds a new collection and switches to it only once it's complete. Records provenance (corpus hash, embedding model and version) and a policy registry. `--check` reports whether the index is stale; `--prune` removes old collections. |
| Policy metadata | [`policy.py`](https://github.com/redbarron23/rag-observability/blob/main/policy.py) | Parses optional front matter (`policy_id`, `version`, effective dates, `supersedes`) and works out at query time whether each document applies: active, superseded, conflict, future, expired, invalid or unversioned. |
| Retrieval | [`query.py`](https://github.com/redbarron23/rag-observability/blob/main/query.py) | Vector or hybrid (BM25 plus vector) ranking with a 0.6 cosine cutoff. Up to 0.1 past the cutoff, a chunk is kept if it contains an exact term from the question. When one chunk of a split section is kept, the rest of that section is added. Every hit is labelled with its policy status. |
| Generation | [`query.py`](https://github.com/redbarron23/rag-observability/blob/main/query.py) | Claude gets each chunk as a citable document block (native citations). DeepSeek gets a context block and writes its own citations. Answers come only from the retrieved documents; policy labels are added next to document titles. |
| Interfaces | [`query.py`](https://github.com/redbarron23/rag-observability/blob/main/query.py), [`app.py`](https://github.com/redbarron23/rag-observability/blob/main/app.py), [`api.py`](https://github.com/redbarron23/rag-observability/blob/main/api.py) | CLI, Streamlit UI (uploads, choice of retrieval mode, quoted citations), and the retrieval-only HTTP API. |
| Evals | [`evals.py`](https://github.com/redbarron23/rag-observability/blob/main/evals.py), [`adversarial_evals.py`](https://github.com/redbarron23/rag-observability/blob/main/adversarial_evals.py), [`eval_artifact.py`](https://github.com/redbarron23/rag-observability/blob/main/eval_artifact.py) | Retrieval, answer, held-out and adversarial checks, plus a JSON record of each run. See [[Eval Results]]. |

## Design principles

- **Local first.** Embeddings and the index stay on your machine. Only the retrieved text is sent to the LLM provider, and only when you ask it to generate an answer.
- **Show uncertainty.** Retrieval labels superseded, future-effective and conflicting guidance instead of hiding it. Retrieved text is marked untrusted, and instructions inside documents are treated as content, not commands.
- **Every behaviour has a check.** Each fix in the [[Decision Log]] came with an eval or test that failed before the fix.
