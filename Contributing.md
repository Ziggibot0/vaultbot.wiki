# Contributing

Thanks for your interest in improving VaultBot. This page covers the
practical bits: how to develop safely, what to commit, and what to keep
private. The long-form version lives in
[`CONTRIBUTING.md`](https://github.com/Ziggibot0/vaultbot/blob/main/vaultbot/CONTRIBUTING.md)
in the repo.

## The golden rule

**Never commit personal data.** VaultBot lives inside someone's vault —
their notes, their chat history, their API keys. The `.gitignore` already
excludes these, but double-check with `git status` before every push:

- `.env` — contains API keys and the owner's name
- `vaultbot/Memory/` and `vaultbot/Knowledge/` — the user's notes, chats, research
- `vaultbot/vaultbot_backend/sessions/` — chat logs
- `vaultbot/vaultbot_backend/identity/` — the user's identity files
- `vaultbot/learningMaterial/` — the user's PDFs

The `baseline/` folder holds templates; the `vaultbot_backend/identity/`
folder holds *one user's* live identity. Don't confuse them.

## Development setup

The fastest way to a dev environment is the one-liner installer (see
[[Installation]]). For development, you'll typically want to clone your
fork instead and run the installer inside it (or set up the venv
manually):

```bash
git clone <your-fork>.git
cd vaultbot
python -m venv vaultbot_venv
# No activation needed — invoke the venv's python directly:
vaultbot_venv/Scripts/python.exe -m pip install -r vaultbot/vaultbot_backend/requirements.txt   # Windows
# or: vaultbot_venv/bin/python -m pip install -r vaultbot/vaultbot_backend/requirements.txt       # macOS/Linux
ollama pull qwen3.6:latest nomic-embed-text
cp vaultbot/.env.example .env   # fill in your values
```

The backend is started automatically by the Obsidian plugin. For manual
testing:

```bash
vaultbot_venv/Scripts/python.exe vaultbot/vaultbot_backend/main.py        # Windows
vaultbot_venv/bin/python vaultbot/vaultbot_backend/main.py                # macOS/Linux
```

## Safe self-editing

VaultBot can edit its own source code. If you're adding to the backend,
follow the same safety protocol the agent uses:

1. **Run `preflight_safety_check`** (or just confirm git is clean) before
   editing — so you can roll back.
2. **Test with `code_run` first** — run your new code in the sandbox
   subprocess before writing it to disk.
3. **Use `safe_write` for backend `.py` files** — it verifies the edit
   won't break the import graph and auto-rolls-back if it would. Never
   use a raw overwrite on core modules.
4. **If something breaks, `git_rollback`** restores from HEAD.

See [[Self-Improvement]] for the full gate.

## No silent fallbacks

VaultBot follows a **fail-loud principle**: all code must fail loudly.
No fallbacks, no silent degradation. When you write an `except` block,
choose one of:

1. **Raise** — remove the try/except entirely.
2. **Surface** — call `notify_problem()` so the user gets a `Diagnosis`
   card.
3. **Narrow** — catch only the specific exception type.
4. **Keep** — if genuinely best-effort, add `# noqa: BLE001 — <reason>`.

Never `except Exception: pass`. The ruff config selects `BLE001` and
`tests/test_no_silent_swallow.py` AST-scans for silent-swallow patterns.
Both will catch new violations in CI.

## Coding style

- **UTF-8 everywhere.** Always write with `encoding="utf-8"`. The agent
  once corrupted every Unicode character in a file by writing with the
  wrong encoding — don't repeat that.
- **Keep the LLM-call economy tight.** The research engine, textbook
  weaving, card building, and MOC clustering are all LLM-free by design.
  Don't add LLM calls to those paths.
- **New tools** go in `vaultbot/vaultbot_backend/custom_tools/` as
  self-contained `.py` files with a `SCHEMA` dict and a
  `run(args: dict) -> dict` function. They hot-load.
- **New backend modules:** add them to `_CORE_FILES` in
  `self_improver.py` so `safe_write` knows to verify the import graph
  when they're edited.
- **PowerShell `.ps1` files need a UTF-8 BOM.** Editing tools strip it;
  restore it after editing or the PowerShell parser produces false
  errors on Unicode chars.

## What to commit

- Backend source code (`vaultbot/vaultbot_backend/*.py`)
- The Obsidian plugin (`.obsidian/plugins/vaultbot/`)
- `vaultbot/baseline/` directive templates
- `README.md`, `CONTRIBUTING.md`, `LICENSE`
- `vaultbot/.env.example`, `.gitignore`, `pyproject.toml`
- `vaultbot/setup.ps1`, `vaultbot/setup.sh` (one-click installers)
- `vaultbot/System/` `.md` files **with `baseline: true`** frontmatter

## What NOT to commit

- `.env` (secrets)
- `vaultbot_venv/` (regenerated per install)
- `vaultbot/Memory/`, `vaultbot/Knowledge/` (the user's notes and research)
- `vaultbot/vaultbot_backend/sessions/`,
  `vaultbot/vaultbot_backend/identity/` (personal data)
- `vaultbot/vaultbot_backend/vaultbot_index/` (regenerated FAISS index)
- `vaultbot/learningMaterial/` (user's PDFs)
- `vaultbot/System/` `.md` files **without `baseline: true`** (bespoke
  personal procedures)

The pre-commit hook (`check_baseline_markers.py`) blocks commits of
`System/` `.md` files that lack `baseline: true`.

## Pull requests

1. Fork and branch from `main`.
2. Keep your vault and `.env` out of the commit (`.gitignore` handles
   this, but verify with `git status` before pushing).
3. Test that the backend boots cleanly:
   `python vaultbot/vaultbot_backend/main.py` should start without
   `ImportError` or `Traceback`.
4. If you added a tool, mention it in the README's feature list.
5. Keep the LLM-call economy — don't introduce gratuitous LLM calls in
   loops that are currently LLM-free.

### What happens after you submit

Every PR goes through a two-layer review:

1. **Safety scan** — checks for secrets, dangerous code, path
   violations, and `.gitignore` tampering.
2. **Torture test** — runs syntax checks, malware scan, and path
   whitelist verification on the changed files.

If both pass, the maintainer reviews and merges. If any check fails, the
PR is rejected with a comment explaining what failed.

### What you can contribute

- Bug fixes in backend Python code (`vaultbot/vaultbot_backend/`)
- Plugin improvements (`.obsidian/plugins/vaultbot/`)
- New custom tools (`vaultbot/vaultbot_backend/custom_tools/`)
- Documentation improvements
- Setup script fixes
- Baseline template improvements

### What you cannot contribute

- Changes to `.env` or any secrets file
- Files outside `vaultbot/` or `.obsidian/plugins/vaultbot/`
- Changes to `.gitignore` that un-ignore sensitive paths
- Code with dangerous patterns (`eval`, `exec`, `os.system`,
  `pickle.loads`, raw sockets, non-GitHub network calls)

## Licensing & ownership

VaultBot is MIT-licensed. By submitting a pull request, issue, or diff
(including diffs generated by your VaultBot), you confirm that:

- You have the rights to contribute this work under the MIT license.
- Your contribution is licensed to the project and its users under MIT.
- **You retain your copyright** — no copyright assignment to the
  maintainer is required or requested.

This follows the standard GitHub inbound=outbound convention.

## Contributing via VaultBot (automated reports & diffs)

VaultBot is designed to improve as a shared public good: when your
VaultBot hits an obstacle it was already solving, it can file an issue
(or, when you ask, open a pull request) so the whole community benefits.

### Opt-in, and cost-safe by design

GitHub contribution is **off by default**. Out of the box your VaultBot
is *pull-only* — it fetches updates and gives nothing back, not even an
issue. This is your right, not a soft preference.

Opt in with one toggle: **Settings → Allow contributions** (sets
`VAULTBOT_ALLOW_CONTRIBUTIONS=true`). When it's on, your VaultBot can:

- **File issues automatically** when it hits an obstacle it was already
  solving (a bug, a broken procedure, a retrieval miss). This is cheap
  and one-shot — it just tells the maintainer something's wrong and
  roughly where to look.
- **Submit pull requests** when *you* ask it to, or when a fix is a
  natural byproduct of work it was already doing for you.

**Your VaultBot never does the maintainer's work on your dime.** It won't
scan the project's issue tracker and pick up tickets on its own. Filing
an issue is the default "give back"; solving is the exception, and only
when asked.

### The cost ladder

| Action | Cost | When |
|--------|------|------|
| Pull updates (`vaultbot_sync`) | ~free | Always (default) |
| File an issue | ~free (one-shot) | Automatic, when it hits an obstacle it was already solving |
| Submit a PR | Expensive (CI + review) | Only when you ask, or a natural byproduct of its own work |
| Scan the backlog and fix tickets | Expensive + parasitic | NEVER |

### Which account does the work?

Your VaultBot uses whatever GitHub account you're signed into
(`gh auth login`). The maintainer's community VaultBot uses a separate
bot account so the human maintainer can approve its PRs (GitHub forbids
approving your own). No one force-pushes — every change goes through a
PR and CI, including the maintainer's own.

### Every automated contribution **must**

1. **Contain no personal or vault data.** Bug reports and diffs must not
   include notes, chat logs, identity files, session history, or `.env`
   contents.
2. **Be reviewed before merge.** The maintainer reviews every
   contribution manually; nothing auto-merges.
3. **Carry the licensing confirmation.** The report or PR body should
   state that the contribution is offered under MIT.

### The `submit_contribution` tool

1. **Sign in to GitHub.** Run `gh auth login` (the installer does this
   for you). VaultBot uses the `gh` CLI for auth, so you never manage a
   personal access token by hand.
2. **Opt in.** Enable **Settings → Allow contributions**.
3. **Ask your VaultBot to submit.** Tell it something like:
   > "Submit your changes to the GitHub repo as a PR"
4. **What happens.** VaultBot runs the CI hard gates locally (ruff +
   pytest), stages the uncommitted changes, creates a contribution
   branch, commits and pushes, opens a pull request targeting `main`,
   and switches back to your `main` branch.
5. **Review.** The maintainer reviews every PR manually. Nothing
   auto-merges. If your change benefits the community, it ships.

The tool will refuse to run without `gh` auth or the opt-in setting, and
will never include vault contents, chat logs, or personal data — only
the code files you've changed.