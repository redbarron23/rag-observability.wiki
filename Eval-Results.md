# Eval results

How well the system currently works, measured on the bundled fictional corpus. Add a row after each notable run. The weekly [LLM evals workflow](https://github.com/redbarron23/rag-observability/actions/workflows/llm-evals.yml) saves a JSON results file per run (`evals.py --output`) with the code revision, corpus hash, model and token usage; compare two runs as described in the [guide](https://github.com/redbarron23/rag-observability/blob/main/docs/guide.md#comparing-eval-runs).

## What is checked

| Layer | Checks | Needs an API key |
|---|---|---|
| Retrieval | Right documents, supporting sections in the top 6, expected facts in the retrieved text, unanswerable questions rejected, at least one case relying on the exact-term margin | No (runs in CI) |
| Answers | Facts present and paired correctly, citations of retrieved documents and sections, declines without guessed names or numbers | Yes (weekly) |
| Held-out | 8 questions written after tuning; reported separately and not counted in the exit code | Retrieval no, answers yes |
| Adversarial | Conflicting policies, a superseded runbook and two prompt injections, on a separate fixture index | Offline checks no (CI); generation yes (opt-in) |

These are heuristics aimed at specific failure modes. Passing them doesn't prove an answer is correct.

## History

| Date | Code | Retrieval (vector / hybrid) | Answers, Claude Sonnet 5.5 (vector / hybrid) | Held-out | Notes |
|---|---|---|---|---|---|
| 2026-11-01 | after #63 | 21/21 / 21/21 | 21/21 / 21/21 | – | First real Claude run (#4). About $0.12 per mode |
| 2026-11-01 | #73 | 30/30 / 30/30 | **29/30** / 30/30 | 8/8 | Stricter answer checks (#29). The vector failure exposed a split-section retrieval gap (#72) |
| 2026-11-01 | #75 | 30/30 / 30/30 | 30/30 / 30/30 | 8/8 | Fixed by split-section completion and a fact-evidence check |
| 2026-11-01 | #74, #80 | 33/33 / 33/33 | not run | 8/8 | Logging-cost runbook cases; margin coverage reported |
| 2026-11-01 | #84 | 33/33 / 33/33 | adversarial 4/4 / 4/4 | 8/8 | Policy labels in prompts (#78). Adversarial generation: 8 calls, about $0.06 |

**Cost:** a full run of `evals.py --with-llm` is about 38 calls, roughly $0.27 per retrieval mode at list price.
