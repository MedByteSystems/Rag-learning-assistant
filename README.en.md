# RAG Scholar

[Français](README.md)

**A local study assistant that answers questions about course PDFs and shows which pages it used.**

A student can check an answer against the original text, request a summary or practice with a five-question quiz. FastAPI serves the application, Ollama runs chat and embedding models locally, and ChromaDB retrieves passages from the uploaded documents.

[Setup](#run-locally) · [API and configuration](rag-learning-assistant/README.md) · [Quiz example](rag-learning-assistant/docs/images/quiz-mode.png) · [Indexing example](rag-learning-assistant/docs/images/pdf-indexing.png)

![RAG Scholar answering a question about retrieval-augmented generation from uploaded course PDFs](rag-learning-assistant/docs/images/rag-answer.png)

## Try a question you can verify

1. Upload a text-based PDF that you can share, then wait for indexing to finish.
2. Pick a definition on a known page. Ask the assistant to explain the concept in two sentences.
3. Open the cited page. Check whether it supports each part of the answer.
4. Switch to quiz mode and ask for five questions on the same topic.

The source list shows what the retriever found. An answer can still contain claims that the source does not support. A scanned page without a text layer needs OCR before ingestion.

## Follow a request through the code

| Stage | Implementation | What to inspect |
| --- | --- | --- |
| Ingestion | [PDF processor](rag-learning-assistant/backend/core/pdf_processor.py) | PyMuPDF extracts text page by page. Overlapping chunks retain the filename and page number. |
| Routing | [Router](rag-learning-assistant/backend/agents/router.py) | Rules classify common requests. An LLM handles ambiguous intent. |
| Retrieval | [Vector store](rag-learning-assistant/backend/core/vector_store.py) | Local embeddings support a similarity search over the indexed passages. |
| Generation | [RAG agent](rag-learning-assistant/backend/agents/rag_agent.py) | The agent builds context, generates an answer, summary or quiz, and returns source references. |
| Web API | [FastAPI application](rag-learning-assistant/backend/main.py) | Inspect document uploads, chat, health checks and conversation memory. |

The [default settings](rag-learning-assistant/backend/config.py) use 512-word chunks, a 64-word overlap and five retrieved passages per query.

## Run locally

Install Python 3.11, Git and Ollama. Start the Ollama application or run `ollama serve` in a separate terminal if the service is not already running.

```bash
git clone https://github.com/MedByteSystems/Rag-learning-assistant.git
cd Rag-learning-assistant/rag-learning-assistant
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in a POSIX shell. Then run the following commands from the same directory.

```bash
python -m pip install -r requirements.txt
ollama pull llama3.2:3b
ollama pull nomic-embed-text
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open the [web interface](http://127.0.0.1:8000), [health endpoint](http://127.0.0.1:8000/health) or [interactive API documentation](http://127.0.0.1:8000/docs). Model downloads require an internet connection. Uploaded PDFs and the vector index are stored locally.

[Project documentation and architecture](rag-learning-assistant/README.md) · [Interface overview](rag-learning-assistant/docs/images/ui_overview.png)
