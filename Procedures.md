# Procedures

Procedures are the core mechanism for **migrating work from the big
model to the small model** — the heart of VaultBot's sustainable
inference mission.

## What is a procedure?

A procedure is a markdown note in `vaultbot/System/Procedures/` with
frontmatter that tells the procedure engine how to run it. It's a
repeatable, verifiable workflow — a sequence of **code steps** and
**LLM steps** that the engine executes mechanically.

The key insight: **a procedure captures the reasoning once, then runs
it on a cheap model forever after.** Every task that gets
proceduralized is a permanent energy saving for every future
invocation.

## Anatomy of a procedure

```yaml
---
type: procedure
status: active
baseline: true            # ship to all users (vs. bespoke)
model_cartridge: small    # which model runs this — small | big | vision
created: 2026-08-06
description: "..."
when_to_use: "When the user says..."
allowed_tools:
  - run_procedure
  - vault_safe_write
  - code_read
provides:                 # sub-procedures this one composes
  - Verify-Procedure-Args
  - Test-Procedure-Until-Pass
task: "..."
summary: Build-Procedure
tags:
  - procedure
---
```

The body is the procedure itself — numbered steps, each marked as a
**code step** or **LLM step**.

### Code steps vs. LLM steps

- **Code steps** run in a subprocess. They do file I/O, call sub-procedures
  via `run_procedure`, and call `llm_generate` for any LLM work. They
  never pollute the main process's stdout.
- **LLM steps** run in the main process with the cartridge model. They
  handle the heavy cognitive work (drafting, reviewing). They have no
  subprocess pollution.

This split is deliberate — calling `llm_generate` inside a code step's
subprocess pollutes stdout and breaks parsing.

## The model cartridge

Every procedure declares a `model_cartridge`: **small**, **big**, or
**vision**. The procedure engine routes the procedure to the right model:

- **small** — the tiny local model (~1 GB, always Ollama). Handles
  classification, tagging, routing, and simple proceduralized work.
- **big** — the main chat model (local or cloud). Used for reasoning and
  non-proceduralized work.
- **vision** — a vision-capable model for textbook pages with
  figures/equations.

The small model is **always local-only Ollama** — it never runs in the
cloud. This is the cheap workhorse that makes the sustainable-inference
thesis work.

## The procedure engine

`procedure_compiler.py` is the engine. It:

1. Parses the procedure markdown + frontmatter.
2. Resolves the model cartridge.
3. Executes steps in order — code steps in a subprocess, LLM steps in
   the main process.
4. Feeds each step's output to the next step.
5. Returns the final result.

A procedure can compose other procedures via `run_procedure` — this is
how the library scales. `Build-Procedure`, for example, composes
`Verify-Procedure-Args`, `Test-Procedure-Until-Pass`, and `vault_lint`.

## The library

The procedure library lives in `vaultbot/System/Procedures/`. It covers
a wide surface — research, code auditing, note quality, session
analysis, self-improvement, autonomous research, and more. A sample:

| Procedure | Role |
|-----------|------|
| `Autonomous-Research-Cycle` | Decision logic for the background researcher |
| `Build-Procedure` | One-shot procedure factory — drafts, reviews, writes, tests, lints |
| `Create-New-Procedure` | Manual procedure creation workflow |
| `Verify-Procedure-Args` | Static checks on a procedure's frontmatter |
| `Test-Procedure-Until-Pass` | Dynamic test→fix→retest loop |
| `Code-Run` | Run code in the sandbox subprocess |
| `Code-Audit-Senior-Review` | Big-model senior review of code changes |
| `Code-Audit-Architecture` | Architecture-level code audit |
| `Condense-Note` | Condense a verbose note (lazy condensing) |
| `Cite-Provenance` | Ensure claims carry citations |
| `Backend-Restart` | Restart the backend from inside a chat |
| `Analyze-Session-Log` | Diagnose a session from its JSONL log |
| `Analyze-Failure-Log` | Diagnose a failure from stderr |

The full list is in `vaultbot/System/Procedures/` in the repo.

## Adding procedures (as the agent)

Use `Build-Procedure` — it's the one-shot factory. Give it a task
description, get back a working, tested, verified procedure on disk:

```
OLD: draft → review → write → test → fail → fix → retest → lint → done
NEW: Build-Procedure(task="...") → done
```

`Build-Procedure` composes drafting, big-model quality review,
`vault_safe_write`, `Verify-Procedure-Args`, `vault_lint`, and
`Test-Procedure-Until-Pass`. The result is a procedure that has been
drafted, reviewed, written, statically verified, dynamically tested,
auto-fixed if broken, and linted.

## Adding procedures (as a human contributor)

See [[Contributing]]. The short version: procedures are markdown notes
in `vaultbot/System/Procedures/`. Add `baseline: true` to ship it to all
users; omit it (or set `false`) for a bespoke personal procedure. The
pre-commit hook blocks commits of `System/` `.md` files that lack
`baseline: true`.

## Deterministic procedure hints

`chat_preflight.py` can route a chat turn directly to a procedure
without firing the big model — a "deterministic procedure hint." This
is the cheapest possible path: the small model classifies the turn, the
procedure runs mechanically, the answer comes back with zero big-model
tokens. This is the long-term direction for most repeat work.

## Key files

| File | Role |
|------|------|
| `procedure_compiler.py` | The procedure execution engine |
| `chat_preflight.py` | Trivial-turn shortcut, procedure routing hints |
| `config.py` | `TUNABLES` singleton — all tunable constants |
| `vaultbot/System/Procedures/` | The procedure library |