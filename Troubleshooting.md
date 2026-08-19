# Troubleshooting

## "The backend didn't start" / VaultBot isn't responding in chat

1. **Check Ollama is running** (icon in system tray / menu bar). If not,
   open the Ollama app once to start the service.
2. In Obsidian: click the **Diagnose** button in the VaultBot sidebar.
   VaultBot checks for common problems (Ollama not running, missing
   model, port conflict) and shows plain-English fixes — no log file
   needed.
3. If Diagnose finds nothing, click **Restart** in the sidebar. If it
   still doesn't come back, Diagnose runs automatically and shows you
   why.
4. If the venv was never created (the installer didn't finish), re-run
   the one-liner install command — it picks up where it left off.

## "VaultBot needs setup" message in Obsidian

The plugin can't find the Python environment. The setup wizard shows
exactly what's missing (Python, Ollama, or the environment) with
download buttons. Or re-run the one-liner install command to finish
setup.

- Windows: `irm https://github.com/ziggibot-uni/vaultbot/raw/main/vaultbot/setup.ps1 | iex`
- macOS / Linux: `curl -fsSL https://github.com/ziggibot-uni/vaultbot/raw/main/vaultbot/setup.sh | bash`

## Model download is slow or fails

`ollama pull` can be flaky on slow connections. Just re-run the same
`ollama pull` command — it resumes where it left off.

> **Note:** the installer only auto-pulls the embedding model
> (`nomic-embed-text`, ~270 MB). If you chose local LLM mode
> (`LLM_BACKEND=ollama`), you'll need to `ollama pull` your chat model
> manually.

## FAISS / numpy ABI error

Make sure you installed `faiss-cpu>=1.11` (it's pinned in
`requirements.txt`). If you upgraded numpy separately, reinstall:

```bash
pip install --force-reinstall faiss-cpu>=1.11
```

## Port 8000 already in use

Click **Diagnose** in the sidebar — it detects port conflicts and offers
a one-click **Restart** to clear the stale process.

## First chat takes forever (cold start)

Large local models can take minutes to load into GPU memory on first
call. VaultBot preloads models on startup and on WebSocket connect to
eliminate this — make sure `VAULTBOT_PRELOAD_ON_STARTUP=1` and
`VAULTBOT_PRELOAD_ON_CONNECT=1` in `.env`.

If you're on a laptop without a GPU, consider switching the **big** role
to a free cloud model (see [[Configuration]]). Embeddings stay local
either way.

## Model "stops after a few tool calls" (Ollama)

Some local models (notably GLM via Ollama's tool-calling protocol) return
empty responses when the conversation history contains `tool_calls` or
`tool` role messages. VaultBot sanitizes the history before sending to
Ollama — if you hit this, make sure you're on the latest backend
version. The fix lives in `chat_context.py`'s history sanitization.

## Cloud model "fails with a clear error"

If you set `LLM_BACKEND=openai` but forget the API key, the backend
fails with a clear error — set `LLM_API_KEY` in `.env` to actually use
the cloud backend. The error tells you exactly what's missing.

## Diagnose finds nothing but it's still broken

1. Check the session log: `vaultbot/vaultbot_backend/sessions/` has
   append-only JSONL logs of every agent action. The most recent file is
   your current session.
2. Check stderr: if you started the backend manually, the terminal shows
   tracebacks. If the plugin started it, the log is in the plugin's
   settings panel.
3. File an issue with the session log attached (redacted automatically).
   See [[Contributing]] for what's safe to share.

## Still stuck

Open a [GitHub Issue](https://github.com/ziggibot-uni/vaultbot/issues)
with:
- What you expected
- What happened
- The Diagnose output (if any)
- The session log (redacted automatically — but double-check for
  personal content before pasting)