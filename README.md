# 🦜️🔗 ChatLangChain

## What We Cannot Say

- `certifies_zero_unknowns: false`
- **Fork provenance (not Atlas3DSS original work):** `Atlas3DSS/chat-langchain` is a public fork of [`langchain-ai/chat-langchain`](https://github.com/langchain-ai/chat-langchain) snapshotted on branch `master` at upstream commit `ba456378e04125ccbdc7715f5be17114df2ee2e1` (2023-03-08; 506 commits behind upstream `master` commit `46f626aaf9b925b310daf532d4eea7d1ae614d68` as of 2026-12-10 UTC). All non-README code/assets match upstream commit `ba456378e04125ccbdc7715f5be17114df2ee2e1` (`0` non-README code commits ahead of `ba456378e04125ccbdc7715f5be17114df2ee2e1`); the sole Atlas3DSS addition is this README-only epistemic header.
- **No Atlas3DSS execution, reproduction, or audit:** Atlas3DSS has not installed `requirements.txt`, run `ingest.sh` or `ingest.py`, launched `make start` (`uvicorn main:app`), tested multi-user concurrency, or audited upstream answer quality, latency, or correctness.
- **Stale 2023 dependencies and external APIs:** `requirements.txt` lists 13 unpinned packages (`openai`, `fastapi`, `black`, `isort`, `websockets`, `pydantic`, `langchain`, `uvicorn`, `jinja2`, `faiss-cpu`, `bs4`, `unstructured`, `libmagic`). Source files import early-2023 APIs (`langchain.chains.ChatVectorDBChain`, `AsyncCallbackManager`, `LangChainTracer`, `ReadTheDocsLoader`, `OpenAIEmbeddings`, `langchain.llms.OpenAI`, Pydantic v1 `@validator`/`.dict()`, FastAPI `@app.on_event("startup")`). We cannot say that `pip install -r requirements.txt` resolves cleanly or runs against current PyPI releases, current OpenAI models/APIs, or live HTML at `langchain.readthedocs.io/en/latest/`.
- **Undocumented prerequisites, tests, security, and license gaps:** The repository contains no automated test suite, CI workflow, or bundled `LICENSE` file at `ba456378e04125ccbdc7715f5be17114df2ee2e1` (upstream `langchain-ai/chat-langchain` added an MIT `LICENSE` file in later commits). Ingestion and Q&A require an undocumented `OPENAI_API_KEY` and `wget`. Comments in `ingest.sh` and `ingest.py` still reference Weaviate while `ingest.py` serializes a FAISS index to `vectorstore.pkl`. We make no security or liveness guarantee for `pickle.load` (`main.py`), unescaped WebSocket `innerHTML` insertion (`templates/index.html`), `0.0.0.0:9000` binding (`main.py`), or external links in the upstream documentation below.

## What We Can Falsify

| Claim | Binary Kill Condition | Status |
|---|---|---|
| Every non-README tracked file on `master` (`Makefile`, `requirements.txt`, `ingest.sh`, `ingest.py`, `main.py`, `query_data.py`, `callback.py`, `schemas.py`, `.gitignore`, `templates/index.html`, `assets/images/Chat_Your_Data.gif`, `archive/*`) matches upstream `langchain-ai/chat-langchain` commit `ba456378e04125ccbdc7715f5be17114df2ee2e1` (`0` non-README code commits ahead of `ba456378e04125ccbdc7715f5be17114df2ee2e1`). | `git diff ba456378e04125ccbdc7715f5be17114df2ee2e1..HEAD -- . ':!README.md'` produces any non-empty output. | not yet falsified |
| Static tree inspection shows FastAPI + `/chat` WebSocket (`main.py`), `uvicorn main:app --reload --port 9000` (`Makefile`), FAISS `vectorstore.pkl` serialization (`ingest.py`), `ChatVectorDBChain` + `OpenAI` (`query_data.py`), 13 unpinned packages (`requirements.txt`), and zero `LICENSE` or test files. | Inspecting the listed files or repository tree contradicts any stated symbol, package count, or absence of `LICENSE`/tests. | not yet falsified |
| In a clean Python environment with `wget` and a valid `OPENAI_API_KEY`, `pip install -r requirements.txt` followed by `bash ingest.sh` exits 0 and writes a loadable `vectorstore.pkl`. | Dependency installation fails, `ingest.sh` exits non-zero, or `ingest.py` raises an import, runtime, or API error without producing `vectorstore.pkl`. | untested |
| With a generated `vectorstore.pkl` and valid `OPENAI_API_KEY`, `make start` serves `templates/index.html` on `http://localhost:9000` and completes a `/chat` WebSocket exchange emitting `ChatResponse` frames (`start`, `stream`, `end`) per `schemas.py`. | `uvicorn` fails startup, `GET /` returns non-200, or `/chat` raises an exception or fails to emit a valid `type="end"` frame. | untested |
| Concurrent `/chat` WebSocket clients receive real-time streamed updates without server errors or cross-session message leakage (upstream multi-user claim). | Two or more simultaneous `/chat` WebSocket clients trigger an unhandled exception, `type="error"` frame, dropped socket, or cross-client state leak. | untested |

## What We Cannot Falsify

Chosen human commitments (zero weight inside formal or empirical verdicts):

- **Historical fork retention:** Keeping `Atlas3DSS/chat-langchain` frozen at upstream commit `ba456378e04125ccbdc7715f5be17114df2ee2e1` without syncing later upstream commits or migrating to current LangChain/OpenAI SDKs is a scope decision.
- **README-only epistemic annotation:** Adding this epistemic header while preserving the upstream README verbatim below is an Atlas3DSS documentation standard choice.
- **Upstream stack choices:** Upstream selection of FastAPI, WebSockets, FAISS + `pickle`, OpenAI embeddings/LLMs, and ReadTheDocs HTML scraping reflects author preference, not an empirical optimality proof.
- **Licensing posture:** Whether downstream consumers rely on upstream `langchain-ai/chat-langchain`'s later MIT `LICENSE` or treat this pre-`LICENSE` snapshot as unlicensed is a legal and governance decision outside empirical testing.

---

> **Upstream documentation (preserved verbatim from [`langchain-ai/chat-langchain`](https://github.com/langchain-ai/chat-langchain) @ `ba456378e04125ccbdc7715f5be17114df2ee2e1`):**

This repo is an implementation of a locally hosted chatbot specifically focused on question answering over the [LangChain documentation](https://langchain.readthedocs.io/en/latest/).
Built with [LangChain](https://github.com/hwchase17/langchain/) and [FastAPI](https://fastapi.tiangolo.com/).

The app leverages LangChain's streaming support and async API to update the page in real time for multiple users.

## ✅ Running locally
1. Install dependencies: `pip install -r requirements.txt`
1. Run `ingest.sh` to ingest LangChain docs data into the vectorstore (only needs to be done once).
   1. You can use other [Document Loaders](https://langchain.readthedocs.io/en/latest/modules/document_loaders.html) to load your own data into the vectorstore.
1. Run the app: `make start`
   1. To enable tracing, make sure `langchain-server` is running locally and pass `tracing=True` to `get_chain` in `main.py`. You can find more documentation [here](https://langchain.readthedocs.io/en/latest/tracing.html).
1. Open [localhost:9000](http://localhost:9000) in your browser.

## 🚀 Important Links

Deployed version (to be updated soon): [chat.langchain.dev](https://chat.langchain.dev)

Hugging Face Space (to be updated soon): [huggingface.co/spaces/hwchase17/chat-langchain](https://huggingface.co/spaces/hwchase17/chat-langchain)

Blog Posts: 
* [Initial Launch](https://blog.langchain.dev/langchain-chat/)
* [Streaming Support](https://blog.langchain.dev/streaming-support-in-langchain/)

## 📚 Technical description

There are two components: ingestion and question-answering.

Ingestion has the following steps:

1. Pull html from documentation site
2. Load html with LangChain's [ReadTheDocs Loader](https://langchain.readthedocs.io/en/latest/modules/document_loaders/examples/readthedocs_documentation.html)
3. Split documents with LangChain's [TextSplitter](https://langchain.readthedocs.io/en/latest/reference/modules/text_splitter.html)
4. Create a vectorstore of embeddings, using LangChain's [vectorstore wrapper](https://langchain.readthedocs.io/en/latest/reference/modules/vectorstore.html) (with OpenAI's embeddings and FAISS vectorstore).

Question-Answering has the following steps, all handled by [ChatVectorDBChain](https://langchain.readthedocs.io/en/latest/modules/indexes/chain_examples/chat_vector_db.html):

1. Given the chat history and new user input, determine what a standalone question would be (using GPT-3).
2. Given that standalone question, look up relevant documents from the vectorstore.
3. Pass the standalone question and relevant documents to GPT-3 to generate a final answer.
