# LexCite

**When should a retrieval system decline to answer?** LexCite is a FastAPI service for asking questions about a small collection of legal-style documents. It uses LangGraph to evaluate the passages retrieved from Pinecone, retry a search and return either a cited answer or an explicit refusal.

## Inspect an answer

The [14 recorded cases](eval/eval_results.json) contain **11 answers with citations and 3 abstentions**. In case 10 the question asks whether arbitration is required. The retrieved text discusses mediation. LexCite declines to answer rather than treating the two terms as interchangeable.

[Question set](eval/test_cases.json) · [Routing code](src/graph/build_graph.py) · [Graph tests](tests/test_graph.py) · [Demo video](https://drive.google.com/file/d/1DmrLOcMtBIYu6WkWpU44OXJ2TcB_I2UL/view?usp=drive_link)

## Test the decision without API keys

In a fresh Python environment, run the tests from the repository root. They use test doubles for retrieval and generation. The four cases exercise routing, a cited answer, retry exhaustion and a fabricated citation index.

```sh
python -m pip install -r requirements.txt pytest
python -m pytest -q tests/test_graph.py
```

## How the graph works

```mermaid
flowchart LR
  A[Retrieve passages] --> B{Enough evidence?}
  B -->|Yes| C[Generate and check citation indices]
  B -->|Retry| D[Rewrite query]
  D --> A
  B -->|Budget spent| E[Abstain]
```

| Node | What it does | Sets in state |
|---|---|---|
| `retrieve` | Embeds the search query (NVIDIA NIM), queries Pinecone (`top_k=6`), stores matches | `retrieved_chunks`, `trace` |
| `grade_chunks` | Separate LLM call judges whether the chunks can answer the question. Strict JSON `{"grade": "good"\|"bad", "reason"}`; **unparseable output fails closed to "bad"**. Empty retrieval → "bad" without an LLM call | `grade`, `grade_reason`, `trace` |
| `rewrite_query` | LLM reformulates the query, increments `attempt` (the only place the counter changes), loops back to `retrieve` | `search_query`, `attempt`, `trace` |
| `generate_answer` | LLM answers from chunks only and ends with a `CITED: n, m` line; **code** builds the citation list by cross-referencing against `retrieved_chunks` — model-fabricated ids are dropped and logged, never echoed | `answer`, `citations`, `trace` |
| `cannot_answer` | Deterministic, no LLM: fixed refusal + empty citations | `answer`, `citations`, `trace` |

**Retry limit.** `route_after_grade` is the
only way flow leaves `grade_chunks`; `rewrite_query` always routes back to
`retrieve`. The maximum number of retrieval passes per request is therefore
`max_attempts + 1` (state counter, default 2). A `recursion_limit` is set at
invocation as a second, independent safety net.

Full detail, prompts, and wiring: `docs/langgraph.md`, `PROMPTS.md`.

---

## Features

- **Grounding-first RAG**: retrieval → grade → (rewrite/retry branch) →
  answer, as an explicit LangGraph state machine (diagram above).
- **Citable answers**: `POST /ask` returns `answer`, `citations`
  (source file + chunk id + snippet), and a per-request `trace` of graph steps.
- **Code-enforced loop limit**: the graph cannot spin forever, regardless of
  LLM output.
- **Idempotent ingestion**: deterministic chunk IDs (SHA-256 of
  `source_file::chunk_index`) make re-running the ingest script safe.
- **NVIDIA NIM**: chat (`meta/muse-glimmer-30b`) and embeddings
  (`nvidia/llama-nemotron-embed-1b-v2`) share one key, throttled to
  `NIM_RPM_LIMIT` (default 40) by a token-bucket rate limiter.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in Pinecone and NVIDIA NIM keys (one NIM key covers chat + embeddings)
python scripts/ingest_cli.py
./run.sh                    # starts the API server and opens the GUI
```

Or just `./run.sh`: it creates the venv, installs requirements, warns (but
continues) if `.env` is missing, starts the server, and opens the tkinter GUI
(`NO_GUI=1` to skip the GUI, `HOST`/`PORT` to customize).

## Using the API

Three endpoints (full schemas in `API_CONTRACT.md`):

| Endpoint | Request | Response |
|---|---|---|
| `POST /ask` | `{"question": "..."}` | `{answer, citations[], trace[]}` |
| `GET /health` | — | `{"status": "ok"}` |
| `POST /ingest` | — | same pipeline as the CLI (stats) |

```bash
curl -s localhost:8000/health
curl -s localhost:8000/ask \
  -H 'Content-Type: application/json' \
  -d '{"question": "What is the notice period in Priya Nambiar's agreement?"}'
```

Interactive docs: `http://localhost:8000/docs`.

Prefer buttons over curl? The tkinter GUI (`scripts/gui_app.py`, opened
automatically by `run.sh`) runs the same curl commands and shows results —
Health / Ingest / Ask buttons, with the exact command printed above each
response.

## Evaluation results (self-test)

The [recorded run](eval/eval_results.json) pairs answers with source excerpts. To rerun it against the local server after setup, use the evaluation script.

```bash
.venv/bin/python eval/run_eval.py          # server must be running
```

The three abstentions turn on different gaps in the evidence.

| # | Question | Outcome |
|---|---|---|
| 9 | "Are settlement talks confidential?" | Refused — corpus says "without prejudice", never "confidential" |
| 10 | "Is arbitration required...?" | Refused — statute mandates mediation (Section 14), not arbitration |
| 14 | "Who is the CEO of Acme Corporation?" | Refused — out of corpus, empty citations, trace shows 2 rewrites |

The eval also drove one real fix: section-packing in the chunker (see Design
notes) — it surfaced two answerable questions that were being refused because
headings were detached from their bodies.

## Pinecone checklist

- **Env vars** (in `.env.example`): `PINECONE_API_KEY`, `PINECONE_REGION`,
  `PINECONE_INDEX_NAME` (default `lexcite-index`), `PINECONE_NAMESPACE`
  (default `default`).
- **Index creation**: automatic — the first ingest run creates
  `lexcite-index` (serverless, cosine, dimension = `EMBEDDING_DIMENSION`).
  No manual console step needed. If an index with that name already exists but
  has a different dimension, the client fails loudly with an instruction
  rather than corrupting data.
- **Ingest twice?** Nothing changes: chunk IDs are deterministic, so Pinecone
  `upsert` overwrites by ID. Verified: running the CLI twice back-to-back
  stays at **17 vectors** (no duplicates). Use `--reset` only when the corpus
  itself changed shape — it deletes the namespace first.
- **Pinecone check.** the ingest CLI reports the vector count
  fetched from Pinecone's own `describe_index_stats`, not a local counter
  (7 files → 17 chunks → 17 vectors).

## Project layout

```
src/
  config.py              # every tunable, env-driven
  ingest/                # loader, chunker, embedder, pinecone client
  graph/                 # state.py, nodes.py, build_graph.py (the graph)
  api/server.py          # FastAPI app (POST /ask, GET /health, POST /ingest)
scripts/
  ingest_cli.py          # one-shot ingestion
  gui_app.py             # tkinter GUI wrapping the same endpoints
eval/
  test_cases.json        # 14 questions + pass/fail notes
  eval_results.json      # raw run output
  run_eval.py            # rerun the self-test
docs/langgraph.md        # node inventory + diagram
PROMPTS.md               # the exact LLM prompts used by each node
API_CONTRACT.md          # request/response schemas
```

## Design notes

- **Chunk size 800 / overlap 120 characters** (env-configurable): the corpus
  is clause-structured legal prose, so the chunker splits on blank lines into
  sections (heading + body), packs paragraphs within a section, and carries
  the document title into every chunk so facts stay attached to their context
  (a deposit figure is only meaningful alongside "Unit 4B, Harbor View
  Tower"). Oversized sections are hard-split at sentence boundaries with
  120 chars of overlap. Character-based rather than token-based sizing
  because the corpus and embeddings cost are small and the boundary logic is
  deterministic and idempotent. Section-packing was added after the eval
  showed whole-paragraph chunks left headings detached from their bodies.
- **Citations are built by code, not by the model**: the model lists which
  chunk numbers it used; code cross-references that list against the actually
  retrieved chunks. A model-fabricated chunk id is dropped and logged, never
  echoed back.
- **Grade parsing fails closed**: unparseable grade JSON is treated as `"bad"`,
  never `"good"`.
- **Rate limiting**: a thread-safe token bucket (burst of `NIM_RPM_LIMIT`,
  continuous refill) sits in front of every NIM chat *and* embedding call —
  chat and embeddings share the same 40 RPM bucket.
- The corpus (`gen_ai_takehome_sample_corpus/`) is the provided fictional
  sample — legal-style documents, all names and facts made up.
