# Autonomous Coding Agent

A small autonomous coding agent you chat with from the terminal. You point it at a project folder, ask a question or give it a task, and it reads, searches and (if you allow it) edits the code, runs the tests, and shows every step live.

Built as a college minor project, so the code is kept deliberately simple: plain functions, a hand-written agent loop, and about 1,000 lines of Python in total.

## Features

- **Agent loop written from scratch** – the model decides which tool to call next; the loop runs it, feeds the result back, and stops after `AGENT_MAX_STEPS` rounds.
- **Live streaming** – a FastAPI server streams every action, observation and the final answer to the terminal as Server-Sent Events.
- **Safe file tools** – list, read, search, create, write and edit files, with a colored diff after every change. Every path is checked so the agent can never leave the target folder or read secret files like `.env` or `*.key`.
- **Changes only with permission** – write tools and `run_tests` are not even shown to the model unless you turn on `/apply`. There is no delete or shell tool.
- **Runs your tests** – after changing code the agent can run a fixed test command (never one chosen by the model) and fix its own mistakes.
- **Documentation search (RAG)** – files in the project's `docs/` folder are split into chunks, embedded, and stored in ChromaDB, so the agent can search docs by meaning.
- **Repository map** – a Python AST summary of files, imports and functions is given to the model on the first message.
- **Chat memory** – conversations are saved in SQLite, so follow-up questions remember earlier messages.
- **MCP support** – connect extra tools from any MCP server (a demo server is included).
- **Any model via OpenRouter** – works with any OpenRouter model that supports tool calling.

## How it works

```text
client.py (terminal chat)
   │  POST /run  (message, folder, session id, apply_changes)
   ▼
app/main.py (FastAPI)  ── loads/saves chat ──► app/memory.py (SQLite)
   │
   ▼
app/agent.py (the agent loop) ◄──► OpenRouter model
   │
   ├── app/tools.py         list / read / search / create / write / edit / run_tests
   ├── app/rag.py           docs search with ChromaDB
   ├── app/repo_summary.py  AST map of the project
   └── app/mcp_client.py    tools from MCP servers
```

1. The client sends your message to the server.
2. The agent sends the conversation and the list of allowed tools to the model.
3. If the model asks for a tool, the agent runs it and sends the result back; this repeats.
4. When the model replies with plain text, that is the final answer.
5. Every step is streamed back to the terminal while it happens.

## Project structure

| File | What it does |
| --- | --- |
| `app/config.py` | Settings from environment variables / `.env` |
| `app/agent.py` | The agent loop |
| `app/tools.py` | All tools and the path-safety checks |
| `app/rag.py` | Documentation search (chunks → embeddings → ChromaDB) |
| `app/repo_summary.py` | AST map of the project's Python files |
| `app/memory.py` | Save and load chats in SQLite |
| `app/mcp_client.py` | Start MCP servers and call their tools |
| `app/main.py` | FastAPI server with the `POST /run` endpoint |
| `client.py` | Terminal chat client (Rich) |
| `examples/demo_mcp_server.py` | Demo MCP server with a `current_time` tool |
| `tests/` | One test file per module; the model is faked, so no API key is needed |

## Setup

Requires Python 3.11 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

Copy `.env.example` to `.env` and add your [OpenRouter API key](https://openrouter.ai/keys):

```bash
cp .env.example .env
```

## Usage

Start the server:

```bash
python -m uvicorn app.main:app --reload
```

In a second terminal, start chatting about any project folder:

```bash
python client.py --repo /path/to/your/project
```

Example messages:

- `What does this project do?`
- `Where is the login function defined?`
- `/apply` then `Add a test for the add() function and run the tests`

### Chat commands

| Command | Effect |
| --- | --- |
| `/apply` | Turn file changes on or off |
| `/repo <path>` | Switch to another project (starts a new chat) |
| `/new` | Start a new chat |
| `/help` | Show the commands |
| `/quit` | Exit |

## Configuration

All settings are optional except the API key. See `.env.example`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | – | Your OpenRouter key (required) |
| `AGENT_MODEL` | `deepseek/deepseek-v4-flash` | Any OpenRouter model with tool calling |
| `AGENT_MAX_STEPS` | `10` | Max model calls per message |
| `AGENT_MEMORY_DB` | `data/memory.sqlite3` | Where chats are saved |
| `AGENT_DOCS_FOLDER` | `docs` | Folder in the target project used for docs search |
| `AGENT_EMBEDDING_MODEL` | `openai/text-embedding-3-small` | Embedding model for docs search |
| `AGENT_VECTOR_DB` | `data/vector_db` | Where ChromaDB stores embeddings |
| `AGENT_TEST_COMMAND` | `python -m pytest -q` | Command `run_tests` runs in the target project |
| `AGENT_MCP_SERVERS` | `[]` | JSON list of MCP servers to start |

Example MCP setting, using the included demo server:

```bash
AGENT_MCP_SERVERS=[{"name": "demo", "command": "python", "args": ["examples/demo_mcp_server.py"]}]
```

## Running the tests

```bash
python -m pytest tests -q
python -m ruff check app tests client.py examples
```

The tests use a fake model, so they run offline and need no API key.

## Safety

- Every path from the model goes through `safe_path()`: no `..` tricks or symlinks outside the project, and no secret files (`.env`, `*.pem`, `*.key`, SSH keys).
- `create`, `write`, `edit` and `run_tests` exist only when changes are allowed.
- No delete tool and no shell tool.
- `run_tests` runs only the configured command, without a shell, with a timeout.
- File reads, search results, diffs, test output, the repo map, MCP tool lists and chat memory are all size-limited.

## Limitations

- The repository map understands Python files only.
- MCP servers are started again for every message.
- No per-action confirmation: `/apply` turns all changes on for the chat.
