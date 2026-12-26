# mongo-db-certification-code

MongoDB-backed AI agent for answering questions about MongoDB documentation and summarizing documentation pages. It uses LangGraph for tool routing and conversation checkpoints, OpenAI for chat completions, and Voyage AI for query embeddings.

## Requirements

- Python 3.12 or newer
- A MongoDB deployment with Atlas Vector Search configured
- OpenAI and Voyage AI API keys

Install the packages declared in `project.toml`:

```bash
python -m pip install langchain langchain-openai langgraph voyageai pymongo langgraph-checkpoint-mongodb
```

`main.py` imports a local `key_param` module. Provide these values in that module before running the script:

```python
mongodb_uri = "<MongoDB connection string>"
openai_api_key = "<OpenAI API key>"
voyage_api_key = "<Voyage AI API key>"
```

Keep real credentials out of source control.

## MongoDB data

The agent connects to the `ai_agents` database and expects:

- `chunked_docs`: documents with `body` and `embedding` fields, plus a Vector Search index named `vector_index` on `embedding`.
- `full_docs`: documentation documents with `title` and `body` fields.

The vector search tool retrieves up to five relevant chunks. The summarization tool finds a full document by its exact `title`.

## Run

```bash
python main.py
```

The script asks for MongoDB backup best practices, then asks what it just asked using the same thread ID to demonstrate checkpointed conversation memory.