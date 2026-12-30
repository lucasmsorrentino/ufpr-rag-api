# UFPR RAG API

[![tests](https://github.com/lucasmsorrentino/ufpr-rag-api/actions/workflows/tests.yml/badge.svg)](https://github.com/lucasmsorrentino/ufpr-rag-api/actions/workflows/tests.yml)
&nbsp;·&nbsp; [Leia em português](README.pt-BR.md)

Question answering over the official regulations of the Federal University of Paraná (UFPR), served as a public API and chatbot on two Oracle Cloud VMs. **35,359 chunks** from about **3,400 public documents** (council resolutions, minutes, internal rules), semantic search with `multilingual-e5-large` and LanceDB, and an LLM answer that must **cite its source**.

**Live:** <https://ufpr-rag.tail9f5159.ts.net> · [API docs](https://ufpr-rag.tail9f5159.ts.net/docs)

Final project of the Deploy course, Specialization in Generative AI, UFPR.

## Architecture: the model has no door to the internet

```mermaid
flowchart LR
  U([User]) -->|HTTPS via Tailscale Funnel,<br/>no open port| F
  subgraph Public VM x86
    F[FastAPI + chat UI<br/>orchestrates, rate limit]
  end
  subgraph Model VM ARM · private network only
    R[FastAPI /buscar /perguntar] --> V[(LanceDB<br/>35,359 chunks)]
    R --> E[multilingual-e5-large]
  end
  F -->|private VCN| R
  F -->|retrieved chunks + question| N[[NVIDIA NIM<br/>gpt-oss-120b]]
  N -->|answer with citations| F
```

- The **model VM is unreachable from the internet**: its port is bound to the private IP and the cloud firewall only accepts the private subnet. Checked from outside.
- The **public VM opens no port for the app**: it is published through a Tailscale Funnel tunnel with a real Let's Encrypt certificate. After hardening, the cloud firewall went from 13 to 5 ingress rules; an external scan of the public VM shows only SSH.

## Two ways to ask, to tell retrieval errors from generation errors

| | Answer with AI | Direct search |
| --- | --- | --- |
| Endpoint | `POST /perguntar` | `GET /buscar` |
| Returns | A written answer citing its sources | The original chunks, by similarity |
| Typical latency | ~7 s | ~1 s |
| Hallucination risk | Mitigated by the prompt | None, nothing is rewritten |

If an AI answer looks wrong, direct search shows exactly what was retrieved. That separates a **retrieval failure** (the right chunk was not found) from a **generation failure** (it was there and the model misread it), and it keeps working if the LLM API goes down.

## What a vector store cannot know

These regulations overlap: the same rule appears over the years in a resolution, an amendment, a consolidation and the act that revokes it. The texts are nearly identical; what differs is **which one is in force**. That hurts both ends of RAG: the top results fill up with versions of the same rule, and a revoked chunk does not say it was revoked, so the model can cite a dead rule with a correct citation.

**Validity is not a property of the text, it is a relation between documents.** That is why this store is designed to work next to a Neo4j graph (amends, revokes, consolidated in, issued by) in its successor, [UFPR GraphRAG](https://github.com/lucasmsorrentino/ufpr-graphrag), which keeps both halves in Neo4j. This API exposes only the vector half, with that limitation visible on purpose.

## Security and privacy

- **Whitelisted filters**: `conselho`, `tipo` and `orgao` are checked against closed sets before becoming a `WHERE` clause, so user input is never interpolated into a query.
- **Personal data removed before publishing**: [`scripts/filter_store.py`](scripts/filter_store.py) rebuilds the table without the 9 documents that contained personal data (a soft delete would leave them in old fragments) and fails the build if any valid CPF remains. CPF masking on output is a second layer, with check-digit validation so budget codes that look like CPFs are not masked.
- **Rate limit and `top_k` cap** on both layers. The limit is global by design: behind Docker NAT and the Funnel relay the visitor's IP is not visible, and the README in Portuguese explains how that was measured.
- **No secrets in the repo**, and upstream errors do not leak internal addresses.

## Model choice, measured

The free NVIDIA tier gives no latency guarantee. Same 20-token prompt, measured from the VM:

| Model | Time |
| --- | --- |
| `meta/llama-3.3-70b-instruct` | 67.1 s |
| `meta/llama-3.1-70b-instruct` | 11.5 s |
| `openai/gpt-oss-120b` | **0.7 s** |
| `meta/llama-3.1-8b-instruct` | 0.6 s (fallback) |

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r rag_api/requirements.txt
RAG_STORE_DIR=./store uvicorn main:app --app-dir rag_api --port 8100

# in another terminal
pip install -r front/requirements.txt
cp front/.env.example front/.env      # set NVIDIA_API_KEY
RAG_API_URL=http://localhost:8100 uvicorn main:app --app-dir front --port 8000
```

The vector store (~171 MB) is derived data and is not versioned.

## Tests

```bash
pip install pytest && pytest -q    # 22 tests, no model, no store, no network
```

They cover SQL injection attempts on the three filters, separation between whitelists, CPF masking (including look-alike codes that must not be masked) and the rate limiter, including when `X-Forwarded-For` is trusted and when it is ignored. They run in GitHub Actions on every push.

## Stack

Python 3.11 · FastAPI · LanceDB · sentence-transformers (`intfloat/multilingual-e5-large`) · NVIDIA NIM · Docker · Oracle Cloud (Always Free) · Tailscale Funnel

Sources: [soc.ufpr.br](https://soc.ufpr.br) and UFPR institutional portals.
