# Koroku: Core Architecture Guide

This document breaks down the systems and pipelines that make up the core workflow,
so you can understand the inner workings end-to-end and edit the implementation for
your own use case in the shortest time possible.

## System Overview

The codebase builds a **Gemini-powered coding agent** in 4 progressive phases:

```
Phase 1 (It's Alive)   → Core agent loop + tool system
Phase 2 (Phone Home)   → Hook/event system + HTTP + Telegram
Phase 3 (Total Recall)  → SQLite persistence + compaction + guardrails
Phase 4 (Cloud Atlas)   → Modal deployment with sandboxed execution
```

Each phase is self-contained in its own directory and can be run independently.

---

## Phase 1 — The Core Agent Loop

**Files:** `1 - It's Alive/agent_tools.py`, `agent_tool_extend.py`, `agent_tool_factory.py`

### The Fundamental Loop

Every phase reuses this pattern:

```
User input → LLM call → check for function_calls in response
  ├─ No function_calls → print text, DONE (base case)
  └─ Has function_calls → execute each tool → return results as
     function_response → append to conversation → LOOP BACK to LLM
```

### Tool System Design (`agent_tools.py`)

- **`AgentTool`** — abstract Pydantic `BaseModel` with an `execute(context) -> ToolResult` method.
  Each tool is a Pydantic model whose fields *are* the tool's parameters.
- **`ToolResult`** — `{error: bool, name: str, response: dict}` with `.to_genai_message()`
  that converts to Gemini's `Part.from_function_response`.
- **`AgentTool.to_genai_schema()`** — auto-generates the Gemini `FunctionDeclaration` from
  the Pydantic JSON schema. Define fields on a class → the LLM gets the right parameter schema.
- **`AgentContext`** — empty base class in Phase 1, extended later to carry sandbox/Telegram state.
- **Built-in tools:** `ReadFile`, `Write`, `Edit`, `Bash` — registered via `TOOLS = [...]`.

### Hot-Reload (`agent_tool_extend.py`)

- Tracks `st_mtime` of `agent_tools.py`. On every `get_tools()` call, if the file changed,
  `importlib.reload()` re-imports it.
- The agent can `Write` a new tool class into `agent_tools.py` and use it on the next iteration.

---

## Phase 2 — Hooks + HTTP + Telegram

**Files:** `2 - Phone Home/agent_hooks.py`, `server.py`, `telegram_reply_server.py`

### Hook/Event System (`agent_hooks.py`)

The `Agent` class gains 3 event hooks:
- `on_model_response(message, context)` — fires after every LLM response
- `on_tool_call(call, context)` — fires before each tool execution
- `on_tool_result(result, call_name, call_args, context)` — fires after each tool execution

Registered via `agent.on("on_model_response", my_handler)`. Handlers are async callables.
This decouples I/O (printing, Telegram messages) from the core loop.

### HTTP Server (`server.py`)

- FastAPI `POST /chat` accepting `{"message": "..."}`.
- Drives the same `while True: agent.run(conversation)` loop.
- In-memory conversation list (not persisted).

### Telegram Integration (`telegram_reply_server.py`)

- `TelegramContext` extends `AgentContext` with `telegram_client` and `chat_id`.
- Hook callbacks call `context.send_message()` to reply in Telegram.
- Webhook receives `TelegramUpdate`, creates agent per request, runs the loop, replies inline.

---

## Phase 3 — Persistence + Memory + Guardrails

**Files:** `3 - Total Recall/agent_session.py` (basic), `agent_compaction.py` (full)

### Session Persistence (`agent_session.py`)

- **`SessionEvent`** — serializes Gemini `Content` objects (text, function calls, function responses)
  into JSON, preserving `thought_signature` bytes via base64.
- **`SessionManager`** — SQLite-backed store (`agent.db`). Table: `messages(id, event_json, created_at)`.
- `agent.run()` flow: save user message → load full history from DB → send to LLM → save response → save tool responses.
- On startup, `agent.initialize(replay_handler=...)` loads and replays history.

### Compaction (`agent_compaction.py`)

- `should_summarise()` triggers when events exceed threshold (30–50).
- `generate_summary()` maps events to text, sends to `gemini-3-pro-preview` with a summarization prompt.
- Summary is saved as a `CompactionEvent` in the DB and appended to `memory/DD-MM-YYYY.md`.
- `load_messages()` only loads from the latest compaction forward (`WHERE id >= latest_compaction_id`).

### Guardrails

- `AGENT_SYSTEM_INSTRUCTION` — agent identity and memory awareness.
- `max_tool_calls_per_turn` — counts events since last real user message. When exceeded,
  tools are removed and a guardrail instruction is injected.

---

## Phase 4 — Modal Cloud Deployment

**Files:** `4 - Cloud Atlas/worker.py`, `server.py`, `agent_tools.py`

### Architecture

Two separate Modal apps communicating via a `modal.Queue`:

```
Telegram → Webhook (server.py) → modal.Queue → Worker (worker.py) → Agent → Sandbox
```

### Webhook Server (`server.py`)

- Minimal Modal function with FastAPI endpoint.
- Receives `TelegramUpdate`, pushes to `modal.Queue`, spawns `Worker.process_queue`.

### Worker (`worker.py`)

- `max_containers=1`, `scaledown_window=300s`.
- `@modal.enter()`: creates or restores `modal.Sandbox` from snapshot.
- `@modal.exit()`: snapshots sandbox, saves ID to `modal.Dict`.
- `process_queue()`: drains queue, creates agent with context + session manager on `modal.Volume`, runs agent loop.
- Between iterations, re-checks queue for new messages or `/stop`/`/clear` commands.

### Sandboxed Tools (`agent_tools.py` in Phase 4)

- `AgentContext` holds `sandbox: modal.Sandbox`, `telegram_bot_token`, `telegram_chat_id`.
- All tools execute inside `_context.sandbox.exec.aio(...)` instead of local OS calls.
- New tool: `SaveEnvironment` — snapshots sandbox filesystem for package persistence.

---

## Quick-Start Edit Guide

| What you want to change | File(s) to edit | What to do |
|---|---|---|
| **LLM provider** | Every `agent.py` | Replace `google.genai.Client` + `generate_content` with your SDK |
| **Add/remove tools** | `agent_tools.py` | Add a Pydantic class extending `AgentTool`, add to `TOOLS` list |
| **Agent personality** | `agent_compaction.py` | Edit `AGENT_SYSTEM_INSTRUCTION` |
| **Chat interface** | `server.py` / `telegram_server.py` | Replace endpoint / Telegram with your channel |
| **Storage backend** | `agent_session.py` / `agent_compaction.py` | Replace SQLite in `SessionManager` |
| **Deployment** | `worker.py` | Replace Modal with your infra |
| **Memory/compaction** | `agent_compaction.py` | Tune `generate_summary()` prompt and `should_summarise()` threshold |
| **Runaway protection** | `agent_compaction.py` | Change `max_tool_calls_per_turn` |

**Fastest path:** Start from `3 - Total Recall/`, swap the model, edit `AGENT_SYSTEM_INSTRUCTION`, and customize the tools.
