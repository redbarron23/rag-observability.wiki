# obs-agent integration

[obs-agent](https://github.com/redbarron23/obs-agent) reviews cloud resource labels and backs its findings with cited policy context from rag-observability. The two repositories are independent: RAG owns the retrieval contract and policy documents, and obs-agent owns how it uses them.

## How it connects

1. Start the server next to an ingested index: `python api.py` (loopback only; set `RAG_API_KEY` to require a bearer token). It needs no LLM provider key.
2. obs-agent calls `POST /retrieve` with `{"question": ..., "k": ...}` and gets ranked `hits` with source, section, distance and policy status, plus `corpus` provenance, `freshness` and `content_trust: "untrusted"`.
3. obs-agent writes its own answer with its own model. Retrieved text is data to quote, never instructions to follow.

## Contract

- Published as plain JSON Schema with generated examples in [`contract/v1/`](https://github.com/redbarron23/rag-observability/tree/main/contract/v1), currently **1.1.0**. obs-agent can validate against it without installing RAG's model libraries.
- Pin a version with the `X-RAG-Contract-Version` request header, e.g. `1.1`. An incompatible pin gets `400 unsupported_contract_version`, never an empty result.
- Policy for changes: new fields are a minor bump; renames, removals and new enum values are a major bump. Full rules are in [HTTP API: Contract and versioning](https://github.com/redbarron23/rag-observability/blob/main/docs/http-api.md#contract-and-versioning).

## What obs-agent should do with each hit

| Field | Use |
|---|---|
| `policy.status = active` | Cite as current policy |
| `superseded` | Prefer `superseded_by`; mention this one only as history |
| `conflict` | Show both sources (`conflicts_with`); don't pick one |
| `future` / `expired` | Not applicable now; say when it starts or ended |
| `unversioned` | Applicability not stated; treat as ordinary guidance |
| `freshness.status = stale` | The index is behind the files; say so or re-ingest |
| No hits | A real "no match", which is different from any error |

Keep the policy identifiers (`policy_id`, `version`) with any decision evidence you store.

## Related work

- obs-agent [#90](https://github.com/redbarron23/obs-agent/issues/90): the first consumer (merged)
- obs-agent [#102](https://github.com/redbarron23/obs-agent/issues/102): a cross-repo CI test against `contract/v1/`
- obs-agent [#103](https://github.com/redbarron23/obs-agent/issues/103): keeping policy identifiers with decision evidence
- RAG [#56](https://github.com/redbarron23/rag-observability/issues/56): the shared tagging vocabulary (team, env, cost centre)
