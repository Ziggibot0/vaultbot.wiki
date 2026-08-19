# Self-Improvement

VaultBot can edit its own source code, create new tools, and roll back
broken changes. Every self-edit goes through a multi-stage verification
gate and auto-rolls-back on failure.

This is **off by default**. Safe Mode (the default) disables all
self-modification tools. Developer Mode unlocks them. See
[[Safety-and-Security]].

## The tools

| Tool | What it does |
|------|--------------|
| `code_read` | Read a file from the backend |
| `code_write` | Write a file (goes through `safe_write`) |
| `code_run` | Run code in a sandboxed subprocess before writing it to disk |
| `tool_create` | Write a new tool in `custom_tools/` — hot-loads on next call |
| `git_rollback` | Restore from git HEAD |

## The safe_write gate

`safe_writer.py` runs a 4-stage gate before any backend `.py` file is
written:

1. **AST syntax check** — the new file must parse as valid Python.
2. **Import-graph verification** — `code_verify.py` imports `main.py` in
   a subprocess with the new file. If the import graph breaks, the write
   is rejected.
3. **Pytest gate** — the test suite must pass.
4. **Auto-rollback** — if any stage fails, the file is restored from git
   HEAD. The user sees a `Diagnosis` card explaining what failed.

`js_safe_write` applies the same pattern to JS files (the Obsidian
plugin): `node --check` + `require()` load test.

## The verification subprocess

`code_verify.py` runs verification in a **separate subprocess** with a
scrubbed environment (`subprocess_utils.scrubbed_env()` strips API keys).
This means a broken edit can't poison the running backend — the
subprocess crashes, the main process stays alive, and the rollback fires.

## Custom tools

`custom_tools/` is where agent-authored tools live. Each is a
self-contained `.py` file with:

- A `SCHEMA` dict (the tool's JSON schema for the LLM)
- A `run(args: dict) -> dict` function

They hot-load — no backend restart needed. New tools appear in the
agent's tool list on the next call.

If you add a new backend module, add it to `_CORE_FILES` in
`self_improver.py` so `safe_write` knows to verify the import graph when
it's edited.

## The agentic workflow for code changes

VaultBot follows this protocol when editing its own code (and you should
too — see [[Contributing]]):

1. **`preflight_safety_check`** — confirm git is clean, so you can roll
   back.
2. **Test with `code_run` first** — run the new code in the sandbox
   subprocess before writing it to disk.
3. **`safe_write`** — write through the gate. Never use a raw overwrite
   on core modules.
4. **If something breaks, `git_rollback`** — restore from HEAD.

## Key files

| File | Role |
|------|------|
| `self_improver.py` | `code_read`/`code_write`/`code_run`, `tool_create`, `git_rollback` |
| `safe_writer.py` | `safe_write` + `js_safe_write` with AST + import checks |
| `code_verify.py` | Subprocess import/pytest/startup verification |
| `subprocess_utils.py` | Console-free subprocess + secret scrubbing |
| `custom_tools/` | Agent-authored tools (auto-loaded) |