# Installation

VaultBot can run **entirely on your own computer**, but most people should
use a free-tier cloud API key (e.g.
[OpenRouter](https://openrouter.ai)) for the chat model — running a
capable local LLM needs real hardware. Either way, your vault,
embeddings, and search index always stay on your machine.

## Prerequisites

You need two things installed first — both are free, one-click downloads:

1. **[Python 3.11+](https://www.python.org/downloads)** — during install,
   **check the box that says "Add Python to PATH"** (it's on the first
   screen). Without this, the installer can't find Python.
2. **[Ollama](https://ollama.com)** — just download and run it. It
   installs a small background service. You'll know it's working when you
   see the Ollama icon in your system tray / menu bar.

> **Optional:** [Docker](https://www.docker.com) — only if you want to
> run the self-hosted SearXNG search backend. Skip it for a first install.

## One-command install

Open a terminal and paste **one line**:

### Windows (PowerShell)

```powershell
irm https://github.com/ziggibot-uni/vaultbot/raw/main/vaultbot/setup.ps1 | iex
```

> **Don't know how to open PowerShell?** Press the Windows key, type
> `powershell`, press Enter. A blue window opens. Paste the line above,
> press Enter. That's it.

### macOS / Linux

```bash
curl -fsSL https://github.com/ziggibot-uni/vaultbot/raw/main/vaultbot/setup.sh | bash
```

## What the installer does

The installer asks for your name, downloads the VaultBot files, creates a
Python environment, installs all dependencies, pulls the lightweight
embedding model (~270 MB, always local), and asks whether you want a
local or cloud chat model.

- If you pick **cloud** (recommended for most users — a free OpenRouter
  key works), you'll add your API key to `.env` after setup (the
  installer tells you exactly what to write).
- If you pick **local**, the installer pulls a local chat model for you —
  but note that a capable LLM for the agentic loop needs real hardware
  (see [Local vs. cloud](#local-vs-cloud-what-do-i-need) below).

Either way, the backend starts automatically when you open Obsidian — no
terminal needed.

If Python or Ollama aren't installed yet, the installer tells you and
opens the download page for you. Install them, then run the command again.
It picks up where it left off — it remembers which steps already
completed.

## After the installer finishes

Obsidian opens automatically. If it doesn't, open it manually and choose
**Open folder as vault** → select the `VaultBot` folder the installer
created.

In Obsidian:

1. **Settings** (gear icon, bottom-left) → **Community plugins**
2. Turn **off** Restricted mode (Obsidian requires this to run any plugin)
3. Find **VaultBot** → toggle it **on**
4. Click the 🤖 robot icon in the left sidebar
5. Say hi

VaultBot already knows your name. **You never need to touch a terminal
again after that one paste.**

> ⚠️ **Don't put your vault in OneDrive or Dropbox** — syncing services
> can corrupt the database files VaultBot creates.

## Local vs. cloud — what do I need?

| Path | Hardware needed | Cost | Setup |
|------|-----------------|------|------|
| **Cloud (recommended)** | Any laptop | Free tier of OpenRouter / OpenAI | Add API key to `.env` |
| **Local LLM** | 16 GB+ RAM, ideally 8 GB+ VRAM | Free | `ollama pull` a model; installer can do it |
| **Embeddings only local** | Any machine | Free | Always local (~270 MB) |

Embeddings **always** run locally on Ollama regardless of which chat path
you pick. The chat model is the only thing that's swappable.

## Day-to-day use

After the one-time setup, your daily routine is just:

1. **Make sure Ollama is running.** It usually starts automatically on
   boot (check for the Ollama icon in your system tray). If not, open the
   Ollama app once to start the service.
2. **Open Obsidian.** Open your `MyVault` vault.
3. **Click the VaultBot icon** in the left sidebar and start chatting.

The plugin handles starting/stopping the backend for you — it launches
when you open Obsidian and stops it cleanly when you quit. You never need
to touch a terminal again.

If VaultBot ever seems "stuck" or not responding, use the **Restart
backend** button in the VaultBot settings panel
(Settings → Community plugins → VaultBot → gear icon).

## Manual install (developers)

If you'd rather set up manually — typically because you cloned a fork:

```bash
git clone https://github.com/ziggibot-uni/vaultbot.git
cd vaultbot
python -m venv vaultbot_venv
# No activation needed — invoke the venv's python directly:
vaultbot_venv/Scripts/python.exe -m pip install -r vaultbot/vaultbot_backend/requirements.txt   # Windows
# or: vaultbot_venv/bin/python -m pip install -r vaultbot/vaultbot_backend/requirements.txt       # macOS/Linux
ollama pull nomic-embed-text
cp vaultbot/.env.example .env   # fill in your values
```

The backend is started automatically by the Obsidian plugin. For manual
testing:

```bash
vaultbot_venv/Scripts/python.exe vaultbot/vaultbot_backend/main.py        # Windows
vaultbot_venv/bin/python vaultbot/vaultbot_backend/main.py                # macOS/Linux
```

See [[Contributing]] for the development workflow.