# AGENTS.md — Chat LangChain

## Project overview

LangChain docs assistant agent (LangGraph) + Next.js chat UI. The agent answers questions about LangChain/LangGraph/LangSmith by searching docs (Mintlify), support KB (Pylon), and pricing.

## Developer commands

### Backend (Python 3.11+)

```bash
# Install deps
uv sync

# Start dev server (opens LangGraph Studio at http://127.0.0.1:2024)
uv run langgraph dev

# Run tests
uv run pytest

# Run a single test
uv run pytest tests/unit/test_auth_hooks.py -k test_something

# Lint
uv run ruff check .

# Type check
uv run mypy src
```

### Frontend (Next.js 16, Tailwind v4)

```bash
cd frontend

# Install deps
npm ci

# Dev against local backend
npm run dev:local

# Lint
npm run lint
```

## Architecture (what agents get wrong)

- **Single agent, not multi-node graph.** Despite being a LangGraph project, there is one agent — `src/agent/docs_graph.py` uses `create_agent`, not `StateGraph`. The agent holds 5 tools and 5 middleware layers.
- **Prompts are pulled from LangSmith Prompt Hub at runtime**, not from local files. Local prompts in `src/prompts/` are fallbacks. Use `USE_LOCAL_PROMPTS=true` to force local. Production pulls from `public-chat-langchain-test:production`, staging from `public-chat-langchain-test:staging`. Push scripts in `scripts/` update hub content.
- **`with_config` strips tools/middleware — then reattaches them manually** at `src/agent/docs_graph.py:~127`. A LangGraph quirk.
- **`RedisCache` is NOT Redis.** It is an in-memory dict with TTL, no network. Per-replica. `src/tools/redis.py`.
- **`mcp_tools.py` runs `asyncio.run()` at module import time** to load MCP tools from `https://docs.langchain.com/mcp`. If the MCP server is down, import blocks/hangs.
- **`pylon_tools.py` has global module-level caches** — articles and collections fetched once at startup, never expire until restart.
- **`CHAT_LANGCHAIN_LANGSMITH_API_KEY`** (not `LANGSMITH_API_KEY`) is used in `src/api/langsmith_routes.py` to avoid conflicting with LangGraph Cloud's reserved env var.

## Middleware order

Applied top-to-bottom (each wraps the next):
1. `guardrails_middleware` — LLM classifier blocks off-topic queries
2. `context_summary_middleware` — summarizes at 130K tokens, keeps 30K
3. `tool_retry_middleware` — retries HTTP 429/5xx and timeouts (3 tries)
4. `model_retry_middleware` — retries on `MALFORMED_FUNCTION_CALL` (Gemini quirk, 2 tries)
5. `model_fallback_middleware` — GPT-5.4 Nano → Claude Haiku 4.5 fallback

## Environment setup

- Copy `.env.example` to `.env` in repo root (backend).
- Copy `frontend/.env.local.example` to `frontend/.env.local`.
- `uv.lock` is gitignored — dependencies resolved at install time.
- `frontend/.next/` and `frontend/node_modules/` are gitignored.

## Auth (3-tier, in `src/api/auth.py`)

1. Guest tokens (HMAC-signed `guest.<payload>.<signature>`)
2. Supabase tokens (validated per-region: us/eu/apac/aws)
3. Legacy raw user IDs (can be disabled via `ALLOW_LEGACY_USER_ID_AUTH=false`)

## Model defaults (`src/agent/config.py`)

- Default model: Gemini Flash Lite
- Guardrails model: GPT-5.4 Nano
- Fallback chain: GPT-5.4 Nano → Claude Haiku 4.5
- `summarization_model` uses retry + fallback; `default_model` only retries, fallback comes from middleware.

## Frontend quirks

- Uses `npm` (not pnpm/yarn). Lockfile is `package-lock.json`.
- Tailwind v4 via PostCSS plugin (`@tailwindcss/postcss`), not the traditional config file approach.
- Next.js `console.*` stripping in production (keeps `error` and `warn`).
- Same auth secret (`GUEST_AUTH_SECRET`) must match between frontend and backend.

## Deployment

Deploys to LangGraph Cloud — configured via `langgraph.json`. No CI workflows in the repo.
