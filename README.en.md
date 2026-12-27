# RAG Scholar · Studying with verifiable PDF references

[Français](README.md) · [Setup](#run-locally) · [API and configuration](rag-learning-assistant/README.md)

## How can a student find the explanation their course actually uses?

The night before an exam, a student remembers a diagram about document search but cannot remember the chapter. A keyword search returns dozens of pages. One slide calls the technique “retrieval” and another describes it in terms of similarity.

A useful study tool should let the student ask in their own words, find relevant passages, check the explanation against the original and practice the same concept.

## One topic, three study tasks

RAG Scholar searches local course material before asking a language model to compose an answer. This is retrieval-augmented generation (RAG). Try these example requests with a course that covers document retrieval.

| Goal | Sample request | How to check the result |
| --- | --- | --- |
| Understand | “Why retrieve passages before writing the answer?” | Compare each claim with the cited PDF pages. |
| Summarize | “Explain the difference between indexing and retrieval.” | Look for both steps and identify omissions. |
| Practice | “Create five multiple-choice questions on vector search.” | Try the [quiz](rag-learning-assistant/docs/images/quiz-mode.png) and check the explanations against the course. |

![RAG Scholar answering a question about retrieval-augmented generation from uploaded course PDFs](rag-learning-assistant/docs/images/rag-answer.png)

## What happens before and after a question?

**At upload time**, the application reads the text and splits it into overlapping passages. Ollama runs `nomic-embed-text` to produce a numeric representation of each passage. ChromaDB stores those vectors locally alongside the text, filename and starting page. [See the indexing example](rag-learning-assistant/docs/images/pdf-indexing.png).

**At question time**, the router distinguishes a document request from general conversation. In document mode, the system embeds the question, retrieves similar passages and supplies them to `llama3.2:3b` through Ollama. The application groups repeated references by file and page. Conversation history helps with follow-up questions.

## A practical way to evaluate an answer

1. Find a definition on a known page and upload the text-based PDF.
2. Ask a question using different wording. Check whether the right page appears.
3. Compare the claims against the cited passage. Check the following page when necessary because a passage can span page boundaries and carries its starting page.
4. Ask something outside the course. Check whether the model acknowledges insufficient evidence or makes an unsupported claim.

References identify retrieved material. They do not guarantee that every claim follows from it. Summaries depend on the selected passages and may miss chapters. Image-only scans require optical character recognition before import.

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