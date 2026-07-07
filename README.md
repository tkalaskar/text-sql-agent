# Text-to-SQL Agent for Chinook

A notebook-based LangChain agent that turns plain English questions into SQL, runs them against a local SQLite music-store database, and explains the result in natural language.

## Problem Statement

SQL is powerful, but it creates a barrier for people who understand the business question better than the database structure. In a music-store database like Chinook, a user might know they want "tracks by Audioslave" or "10 albums by artist ID 1", but they still need to remember table names, joins, column names, and query syntax.

I built this project as a practical bridge between natural language and relational data. The goal was not just to generate a SQL string, but to create a small workflow where a user can ask a question, let the system inspect the database schema, execute the query locally, and receive a readable answer.

## My Approach & Reasoning

I chose a notebook-first implementation because this project is exploratory by nature. A Jupyter notebook makes it easy to inspect the schema, test prompt changes, view generated SQL, and debug each stage of the chain without hiding the reasoning behind a web UI too early.

The architecture uses LangChain runnables instead of one large procedural function. That made the flow easier to compose:

1. Load the database schema.
2. Ask the LLM to write SQL from the user question.
3. Execute that SQL against SQLite.
4. Ask the LLM to convert the SQL result into a concise answer.

SQLite was the right database choice because the project is meant to be portable and easy to run locally. The Chinook database gives the agent realistic relational structure without requiring a separate database server.

Groq is used as the default LLM provider because it offers fast hosted inference and works cleanly through `langchain_groq`. I also kept a Hugging Face pathway in the notebook because local or open-model experimentation is useful for learning and cost control, even though the Groq path is the main working path.

## System Design Overview

```mermaid
flowchart LR
    A["User asks a natural language question"] --> B["LangChain prompt with database schema"]
    B --> C["Groq LLM generates SQL"]
    C --> D["SQLDatabase runs query on chinook.db"]
    D --> E["Query result is passed back to the LLM"]
    E --> F["Final natural language answer"]
```

Key components:

- `agent.ipynb`: main notebook containing the complete text-to-SQL workflow.
- `chinook.db`: local SQLite database with artists, albums, tracks, customers, invoices, playlists, genres, and employees.
- `.env`: local environment file expected to contain `GROQ_API_KEY`.
- `requirements.txt`: Python dependencies for the notebook, LangChain integrations, Groq, Hugging Face integration, and the notebook kernel.

Key tradeoffs:

- Notebook over API: faster iteration and easier debugging, but not production-ready.
- SQLite over Postgres/MySQL: simple local setup, but less representative of production database access control and concurrency.
- LLM-generated SQL: flexible for natural language input, but should be guarded before use on sensitive or write-enabled databases.

## Features

- Ask database questions in plain English instead of writing SQL manually.
- Automatically includes the current SQLite schema in the SQL-generation prompt.
- Runs generated SQL against the local Chinook database.
- Converts raw SQL results into a concise natural language answer.
- Includes sample query ideas directly in the notebook.
- Uses project-root-aware paths so `chinook.db` and `.env` load reliably.
- Supports Groq as the default hosted LLM path, with a Hugging Face experiment path left available for future work.

## Tech Stack & Why

- Python: the core language for notebook experimentation and LangChain workflows.
- Jupyter Notebook: chosen for step-by-step development, schema inspection, and visible debugging.
- LangChain Core: provides composable prompt, parser, and runnable primitives.
- LangChain Community `SQLDatabase`: wraps SQLite schema inspection and query execution in a clean interface.
- LangChain Groq: connects the chain to Groq-hosted chat models with minimal provider-specific code.
- Groq `llama-3.1-8b-instant`: fast hosted model used for SQL generation and answer synthesis.
- SQLite: keeps the database local, portable, and easy to clone with the repo.
- Chinook sample database: provides a realistic relational music-store schema without external setup.
- `python-dotenv`: loads `GROQ_API_KEY` from a local `.env` file.
- LangChain Hugging Face integration: included for future local/open-model experimentation.

## Challenges & How I Solved Them

- Prompt message formatting: `ChatPromptTemplate.from_messages()` expects role/content tuples, not Python sets. Fixing that made the prompt compatible with LangChain's chat template parser.
- Runnable callable signatures: `RunnablePassthrough.assign()` passes the current input into assigned callables. I made `get_schema` accept an ignored optional argument so it works both when called directly and inside the chain.
- Environment loading: relying on `load_dotenv()` without a path can fail in some notebook or script execution contexts. I changed the notebook to discover the project root and load `.env` explicitly.
- Database path reliability: `sqlite:///chinook.db` depends on the current working directory. The notebook now builds the SQLite URI from the resolved project root.
- Groq API parameters: chat completions use `max_tokens`, not `max_length`. Updating the model configuration prevented unsupported-parameter errors.
- Model drift: the original Groq model name was outdated. I switched the default to `llama-3.1-8b-instant`, a Groq production model configured in the notebook.

## What I'd Do Differently

- Move the notebook logic into a small Python package with separate modules for configuration, schema loading, SQL generation, execution, and response formatting.
- Add a CLI or Streamlit/FastAPI interface so users do not need to run notebook cells manually.
- Add SQL safety checks before execution, especially to block destructive statements like `DROP`, `DELETE`, or `UPDATE`.
- Add tests with a fake chat model so the chain can be validated without making live LLM calls.
- Pin dependency versions more strictly for reproducible installs.
- Provide an `.env.example` and keep real API keys out of version control.
- Add evaluation cases that compare generated SQL against expected SQL for common Chinook questions.

## Setup & Usage

### 1. Clone or open the project

```bash
cd /path/to/text_to_sql
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt notebook
```

### 4. Add your Groq API key

Create a local `.env` file in the project root:

```bash
printf "GROQ_API_KEY=your_groq_api_key_here\n" > .env
```

### 5. Start Jupyter

```bash
jupyter notebook agent.ipynb
```

Run the notebook cells from top to bottom. The final cell currently asks:

```python
query = "Give me some Tracks by the artist name Audioslave"
response = answer_user_query(get_llm(load_from_hugging_face=False), query)
print(response.content)
```

You can replace the `query` value with another natural language question, such as:

- `Give me the name of 10 artists`
- `Give me the name and artist ID of 10 artists`
- `Give me 10 albums by the artist with ArtistId 1`

### 6. Optional database smoke check

```bash
sqlite3 chinook.db ".tables"
```

You should see tables such as `Artist`, `Album`, `Track`, `Customer`, `Invoice`, and `Playlist`.
