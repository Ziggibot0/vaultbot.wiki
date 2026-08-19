# Configuration

All config lives in `.env` (copy from `.env.example`). After editing
`.env`, restart the backend (one-click button in the plugin settings, or
close and reopen Obsidian) for changes to take effect.

## Full variable reference

| Variable | What it does | Default |
|----------|-------------|---------|
| `VAULTBOT_OWNER` | Your name. VaultBot addresses you by this. | (empty — it calls you "the user" until it learns) |
| `OLLAMA_LLM_MODEL` | Local LLM for synthesis (only used when `LLM_BACKEND=ollama`; the installer can pull it for you, or manually `ollama pull` it) | `qwen3:latest` |
| `OLLAMA_EMBED_MODEL` | The embedding model (auto-pulled by the installer, ~270 MB) | `nomic-embed-text` |
| `LLM_BACKEND` | `ollama` (local, free, **default — zero-config**) or `openai` (cloud, any OpenAI-compatible API — recommended for laptops) | `ollama` |
| `LLM_API_KEY` | Cloud API key (leave blank for local-only; if `LLM_BACKEND=openai` but this is empty, the backend fails with a clear error — set the key to use the cloud backend) | (empty) |
| `LLM_BASE_URL` | Cloud API base URL (OpenAI, OpenRouter, LM Studio, vLLM, etc.) | `https://api.openai.com` |
| `LLM_MODEL` | Cloud model name (only used when `LLM_BACKEND=openai`) | `gpt-4o-mini` |
| `VAULTBOT_RESEARCH_BACKEND` | `freesearch` (keyless) or `tavily` (API key) | `freesearch` |
| `TAVILY_API_KEY` | Tavily search API key (only if using `tavily`) | (empty) |
| `SEARXNG_PORT` | Port for the optional self-hosted SearXNG container | `8080` |
| `OLLAMA_HOST` | Ollama server host (only used when `LLM_BACKEND=ollama`) | `http://localhost:11434` |
| `VISION_MODEL` | Vision-capable model for textbook pages with figures/equations (can be local or cloud) | (empty — falls back to chat model) |
| `SMALL_MODEL` | Tiny local-only Ollama model for cheap classification/routing (auto-pulled by installer, ~1 GB) | `qwen3.5:0.8b` |
| `VAULTBOT_OLLAMA_KEEP_ALIVE` | How long Ollama keeps models resident after last request (`30m`, `2h`, `-1` forever, `0` evict) | `30m` |
| `VAULTBOT_PRELOAD_ON_STARTUP` | Preload models when the backend starts to reduce first-chat latency (`1`/`0`) | `1` |
| `VAULTBOT_PRELOAD_ON_CONNECT` | Preload when a chat WebSocket opens (`1`/`0`) | `1` |

## Common setups

### Free local-only (default, zero-config)

```env
LLM_BACKEND=ollama
OLLAMA_LLM_MODEL=qwen3:latest
OLLAMA_EMBED_MODEL=nomic-embed-text
```

Nothing else needed. Embeddings and chat both run on Ollama. Works on any
machine that can run the model.

### Free cloud chat (recommended for laptops)

```env
LLM_BACKEND=openai
LLM_API_KEY=sk-or-v1-your-openrouter-key
LLM_BASE_URL=https://openrouter.ai/api/v1
LLM_MODEL=qwen/qwen3-235b-a22b:free
OLLAMA_EMBED_MODEL=nomic-embed-text
```

Embeddings stay local on Ollama. Chat runs on a free cloud model. Zero
local compute for the chat loop.

### OpenAI

```env
LLM_BACKEND=openai
LLM_API_KEY=sk-your-openai-key
LLM_BASE_URL=https://api.openai.com
LLM_MODEL=gpt-4o-mini
```

### Self-hosted SearXNG research (no API key, full coverage)

```env
VAULTBOT_RESEARCH_BACKEND=freesearch
SEARXNG_PORT=8080
```

Requires Docker. The setup script automatically starts a SearXNG
container if Docker is present, giving the research feature full web
coverage (Google, Brave, etc.) without any API key.

### Tavily research (API key, fast)

```env
VAULTBOT_RESEARCH_BACKEND=tavily
TAVILY_API_KEY=tvly-your-key
```

## Switching backends live

You can switch between cloud and local back and forth live from the
plugin settings panel without editing `.env` — the changes persist for
you. The Provider Registry (see [[Provider-Registry]]) backs this.

## Notes

- If you set `LLM_BACKEND=openai` but forget the API key, the backend
  fails with a clear error — set the key to actually use the cloud
  backend.
- `OLLAMA_EMBED_MODEL` is **always** Ollama, regardless of
  `LLM_BACKEND`. Embeddings never leave your machine.
- `SMALL_MODEL` is **always** local-only Ollama. The small model
  cartridge handles cheap classification/routing and never runs in the
  cloud. See [[Procedures]] for how the cartridge routes work.