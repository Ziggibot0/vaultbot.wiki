# Architecture

A high-level map of how VaultBot works, for contributors who want to
understand the system before reading the code.

## Overview

VaultBot is a **personal AI research agent** that lives inside an Obsidian
vault. It's not a chatbot — it's a system that treats the vault as its
long-term memory, researches knowledge gaps autonomously, writes permanent
sourced notes, and can improve its own code.

```
┌─────────────────────────────────────────────────────────┐
│                    Obsidian Vault                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │
│  │  User/   │  │ Knowledge│  │  vaultbot/           │  │
│  │  (notes) │  │  /Research│  │  ┌────────────────┐  │  │
│  └──────────┘  └──────────┘  │  │ vaultbot_backend│  │  │
│                               │  │  (Python)       │  │  │
│  ┌──────────────────────────┐ │  └────────────────┘  │  │
│  │  .obsidian/plugins/      │ │  ┌────────────────┐  │  │
│  │  vaultbot/ (JS plugin)   │ │  │ Memory/Chat/    │  │  │
│  └──────────────────────────┘ │  │ System/         │  │  │
│                               │  └────────────────┘  │  │
└─────────────────────────────────────────────────────────┘
```

## The Two Processes

VaultBot runs as **two processes** that communicate over a local WebSocket:

### 1. Obsidian Plugin (`main.js`)
- Lives in `.obsidian/plugins/vaultbot/`
- Spawns and manages the Python backend
- Renders the chat UI in Obsidian's sidebar
- Handles model download, settings, self-update
- Starts an MCP server so external tools (VS Code Copilot, Claude) can use
  VaultBot's research tool

The plugin is a single ~4,000-line hand-written CommonJS file. It uses
`require()` / `module.exports` with no bundler, no `package.json`, no
build step — Obsidian loads it directly. Splitting it would require
introducing a JS bundler (esbuild or rollup) and ideally TypeScript, which
is a Python-first project with zero JS build tooling. The file is large
but works and ships.

### 2. Python Backend (`vaultbot_backend/`)
- FastAPI server on `127.0.0.1:8000`
- Agentic chat loop with tool-calling (Ollama/OpenAI-compatible)
- FAISS vector index for vault search
- Autonomous background researcher
- Self-improvement engine (code editing, tool creation)

## Data Flow: A Chat Turn

```
User types in Obsidian sidebar
        │
        ▼
Plugin sends JSON over WebSocket to /ws
        │
        ▼
chat_handler.handle_chat()
  ├─ Fused retrieval: vector search + wikilink graph walk
  ├─ Build system prompt (identity + procedures + vault context)
  ├─ Agentic loop:
  │   ├─ Send to LLM (Ollama or cloud API)
  │   ├─ LLM returns text or tool_call
  │   ├─ If tool_call: execute tool, feed result back
  │   └─ Repeat until LLM emits final answer
  ├─ Stream answer chunks to plugin via WebSocket
  └─ Post-turn: regenerate self-model, run QA worker
```

## Key Subsystems

| Subsystem | Key files | Role |
|-----------|-----------|------|
| Retrieval | `fused_retrieval.py`, `vault_indexer.py`, `vault_graph.py` | FAISS vector index + wikilink graph + backlinks, fused into connected context |
| Research engine | `research_engine.py`, `free_search.py` | Multi-engine keyless web research (DuckDuckGo, Marginalia, arXiv), multi-round dig, sourced synthesis |
| Autonomous researcher | `autonomous_researcher.py` | Background thread scanning for knowledge gaps; Voyager-style curriculum; checkpointed |
| Self-improvement | `self_improver.py`, `safe_writer.py`, `code_verify.py` | `code_read`/`code_write`/`code_run`, `safe_write` with AST + import-graph + pytest gate, auto-rollback |
| Identity | `identity.py` | `IDENTITY.md` (stable) + `SELF_MODEL.md` (regenerated each turn, ≤3000 tokens) |
| Provider registry | `providers.py` | Single interchangeable "pot" for all LLM backends; auto-migrates from legacy `.env` vars |
| Plan gate | `plan_gate.py` | Plan-first execution — decomposes multi-step work into verifiable steps |
| Procedure engine | `procedure_compiler.py` | Runs procedures (code steps + LLM steps), routes by model cartridge |
| Context budget | `context_budgeter.py`, `chat_context.py` | Token-aware context management, tool-result aging, history sanitization |

## Safety Layers

- **`vault_guard.py`**: blocks writes to sacred journals (date-only
  filenames) and LOCKED notes
- **`safe_mode.py`**: Safe Mode (default) disables self-modification
  tools; Developer Mode unlocks them
- **`auth.py`**: shared-secret token between plugin and backend prevents
  other local processes from hijacking the API
- **`rate_limit.py`**: token-bucket rate limiter on all endpoints
- **`subprocess_utils.py`**: `scrubbed_env()` strips API keys from any
  subprocess the agent spawns
- **`session_logger.py`**: append-only JSONL audit trail with automatic
  secret redaction

See [[Safety-and-Security]] for the full defense-in-depth model.

## Repository Architecture: The Baseline Membrane

VaultBot lives in a **single repo** that serves two roles: it's the public
baseline anyone downloads, AND it's each user's personal vault that grows
with them. The `.gitignore` keeps personal data out of git, and a
`baseline` frontmatter field draws the line for the gray zone.

```
┌──────────────────────────────────────────────────────────┐
│                 A User's Working Vault                     │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  COMMITTED (shipped to everyone)                   │   │
│  │  • vaultbot_backend/*.py    (all backend code)     │   │
│  │  • System/**/*.md           (baseline: true only)  │   │
│  │  • .obsidian/plugins/       (plugin source)        │   │
│  │  • baseline/                (directive templates)   │   │
│  │  • Root docs                (README, LICENSE, etc) │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  LOCAL ONLY (gitignored or baseline: false)       │   │
│  │  • Knowledge/, Memory/, User/    (personal notes) │   │
│  │  • identity/, sessions/, .env   (personal data)   │   │
│  │  • System/Procedures/My-Workflow.md  (bespoke)    │   │
│  │  • System/Identity/Sean-*.md    (personal)        │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

The membrane is enforced at three layers:

1. **Pre-commit hook** (`check_baseline_markers.py`) — blocks commits of
   `System/` `.md` files that lack `baseline: true`.
2. **`submit_contribution` tool** — filters changed files to baseline-only
   before creating a PR.
3. **`review_contributions` tool** — flags missing markers during PR
   review as a safety net.

Backend `.py` files are always baseline — no marker needed. The membrane
only applies to `vaultbot/System/` `.md` files.

## How it thinks — biomimetic cortical hierarchy

```
L2 (bird's-eye)   MOC notes — cluster-level orientation, ~500 chars
L1 (highway)      Concept cards — terse, hop-able summaries of each note
L0 (drill-down)   Full raw content of the single most-relevant note
```

When you ask a question, VaultBot retrieves a connected subgraph and
builds a multi-resolution context: the MOC orients it, the L1 cards are
the thought-highway it reasons over, and the L0 drill-down gives it the
full detail of the one note that matters most. No truncation, no context
flood.

The vault **is** the knowledge base. The model is a cartridge you can
swap without losing anything — your identity and self-model live in the
vault and are boot-injected every session.

## Directory map

```
vaultbot_backend/
├── main.py              # FastAPI app, lifespan, startup
├── chat_handler.py      # Agentic chat loop entry point (thin orchestrator)
├── chat_context.py      # Token cap, tool-result aging, history sanitization
├── chat_preflight.py    # Trivial-turn shortcut, procedure routing hints
├── chat_tool_dispatch.py # Tool execution switch (vault_search, code_read, etc.)
├── chat_helpers.py      # Progress events, notifications, heartbeat, truncation
├── agent_tools.py       # Tool definitions + system prompt
├── self_improver.py     # Code read/write/run, tool_create, git_rollback
├── code_verify.py       # Subprocess import/pytest/startup verification
├── safe_writer.py       # safe_write + js_safe_write with AST + import checks
├── vault_indexer.py     # FAISS index management
├── vault_graph.py       # Wikilink graph
├── fused_retrieval.py   # Combined vector + graph retrieval
├── research_engine.py   # Multi-round web research orchestration
├── text_scoring.py      # Pure text scoring (keyterms, sentence scoring)
├── source_classification.py # URL classification (blocked, academic, relevance)
├── autonomous_researcher.py  # Background gap-filling
├── identity.py          # IDENTITY.md + SELF_MODEL.md management
├── providers.py         # Provider/model registry
├── session_logger.py    # JSONL audit trail
├── vault_guard.py       # Sacred/locked note protection
├── safe_mode.py         # Safe Mode / Developer Mode gate
├── auth.py              # Plugin-backend shared-secret auth
├── rate_limit.py        # Token-bucket rate limiter
├── subprocess_utils.py  # Console-free subprocess + secret scrubbing
├── config.py            # All tunable constants (TUNABLES singleton)
├── services.py          # Services dataclass for DI
├── app_state.py         # FastAPI dependency injection
├── custom_tools/        # Agent-authored tools (auto-loaded)
│   └── parsers/         # HTML/PDF/markdown/text parsers
├── routers/             # FastAPI route handlers
├── tests/               # pytest suite (40+ test files)
├── sessions/            # JSONL session logs (gitignored)
├── checkpoints/         # Research cycle checkpoints (gitignored)
└── trash/               # Backups before overwrite/delete (gitignored)
```

## Design principles

1. **The vault is the mind.** The LLM is swappable plumbing. Notes, links,
   and shared history are what the system actually knows.
2. **Fail loud.** No silent fallbacks. If something breaks, it breaks
   visibly. Every `except` block must justify itself.
3. **Deterministic where possible.** Search, fetch, clean, and
   verification are deterministic. The LLM is only used for synthesis and
   reasoning.
4. **Defense in depth.** File writes, code edits, subprocess execution,
   and network access all have multiple independent safety layers.
5. **Token economy.** The small model handles classification/routing.
   Procedures shift repeat work from expensive models to cheap ones.
   Context is aggressively budgeted.