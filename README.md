# AI Consult

A command-line RAG prototype for SaaS support. Ask a troubleshooting question and get a Russian-language answer with IDs for the knowledge-base passages it used. Run search mode to inspect the retrieved documents and their distances directly.

The indexer embeds each [sample Markdown document](data/docs/) and stores it in PostgreSQL with pgvector. At query time, `main.py` retrieves up to five documents by cosine distance and passes them to the chat model through LangChain. The prompt asks the model to say when the knowledge base has no answer.

## Run locally

Requires Python 3.12, Docker, and an OpenAI-compatible provider that supports chat and 768-dimensional embeddings. This example uses Tokenator.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
docker run -d --name ai-consult-db \
  -e POSTGRES_USER=course \
  -e POSTGRES_PASSWORD=course \
  -e POSTGRES_DB=ai_course \
  -p 127.0.0.1:55433:5432 \
  -v ai-consult-data:/var/lib/postgresql/data \
  pgvector/pgvector:pg17
```

Create `.env` next to `main.py`.

```dotenv
CHAT_MODEL_API_KEY=your_tokenator_key
OPENAI_BASE_URL=https://api.tokenator.top/v1
CHAT_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=768
DATABASE_URL=postgresql://course:course@127.0.0.1:55433/ai_course
```

When PostgreSQL is ready, index the documents once and open the CLI.

```bash
python main.py index
python main.py
```

Try «Как восстановить пароль?» or «Какие лимиты у API?». To inspect the retrieved context, run `python main.py search`. Press **Ctrl+C** to exit. Indexing the same documents again creates duplicate rows.

For a service implementation with streaming, tool calls, and request routing, see [AI Assistant](https://github.com/hertzxq/AI-Assistant).
