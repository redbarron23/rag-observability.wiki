# rag-observability

**Find answers in your observability documentation and see the supporting sources.**

rag-observability is a local retrieval-augmented generation (RAG) pipeline. It indexes Markdown documents, retrieves the relevant sections, and asks Claude (default) or DeepSeek to answer with document and section citations. Other tools such as [obs-agent](https://github.com/redbarron23/obs-agent) can use its retrieval through a small, versioned HTTP API.

It's built to be checked, not just demonstrated. Every retrieval and answer behaviour has an eval, and evals run in CI on every change and with Claude every week.

## Start here

| If you want to… | Go to |
|---|---|
| Install it and ask a question | [README](https://github.com/redbarron23/rag-observability#quick-start) |
| Understand every option and check | [Usage guide](https://github.com/redbarron23/rag-observability/blob/main/docs/guide.md) |
| See how the pieces fit together | [[Architecture]] |
| Call it from another tool | [[obs-agent Integration]] and the [HTTP API docs](https://github.com/redbarron23/rag-observability/blob/main/docs/http-api.md) |
| See how well it currently works | [[Eval Results]] |
| Know why it works the way it does | [[Decision Log]] |

## About this wiki

The wiki explains the design and keeps history: eval results over time, and the decisions behind the design. Usage instructions live in the repository under [`docs/`](https://github.com/redbarron23/rag-observability/tree/main/docs), versioned with the code; wiki pages link there instead of copying them, so they don't drift.

The sample corpus and every fixture are **fictional**. No customer data is used anywhere.
