# Provider Registry

The Provider/Model Registry is a single interchangeable "pot" for all
LLM backends. Mix and match: Ollama for embeddings, OpenRouter for chat,
Gemini for vision — all through the same picker UI. No more scattered
env vars for each provider.

## The model

Instead of one LLM backend, VaultBot has **roles**, and each role can be
served by any provider:

| Role | What it does | Typical provider |
|------|--------------|------------------|
| **big** | Main chat / synthesis / reasoning | Ollama (local) or OpenAI / OpenRouter (cloud) |
| **small** | Cheap classification, routing, proceduralized work | Ollama (always local, ~1 GB) |
| **vision** | Textbook pages with figures/equations | Ollama (llava) or Gemini / OpenAI vision |
| **embed** | Vector embeddings for retrieval | Ollama (`nomic-embed-text`, always local) |

The registry maps each role to a (provider, model) pair. You can swap
any role independently — switch the big model from local to cloud
without touching embeddings, or point vision at a cloud model while
keeping chat local.

## Persistence

The registry is persisted to `providers.json` (gitignored). On first
run, it auto-migrates from legacy `.env` vars — so existing setups keep
working without changes.

## The picker UI

The Obsidian plugin settings panel has a model picker for each role. You
can switch between cloud and local back and forth **live** — no `.env`
edit, no backend restart. The changes persist to `providers.json`.

This is the recommended way to change models day-to-day. Edit `.env`
only for the initial setup; use the picker for everything after.

## Legacy `.env` compatibility

The registry reads these `.env` vars on first run and migrates them:

- `LLM_BACKEND`, `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL` → the **big** role
- `OLLAMA_LLM_MODEL` → the **big** role (Ollama provider)
- `OLLAMA_EMBED_MODEL` → the **embed** role
- `SMALL_MODEL` → the **small** role
- `VISION_MODEL` → the **vision** role

After migration, `providers.json` is the source of truth. The `.env`
vars are kept as a fallback for headless / fresh-clone setups.

## Key files

| File | Role |
|------|------|
| `providers.py` | The registry — role → (provider, model) mapping, persistence, migration |
| `.obsidian/plugins/vaultbot/main.js` | The picker UI in settings |
| `providers.json` | Persisted registry (gitignored) |