# Welcome to the VaultBot Wiki

> A retrieval-augmented research assistant that lives inside your
> [Obsidian](https://obsidian.md) vault. It searches your notes, researches
> the web when the vault is thin, and writes sourced knowledge — your vault
> and embeddings stay on your machine; the chat model can run locally or via
> a free-tier cloud API.

VaultBot is **not a chatbot**. It's a personal research assistant that
treats your Obsidian vault as its knowledge base. The LLM is swappable
plumbing; the vault — your notes, your links, your shared history — is
what it actually knows. It researches gaps, writes sourced notes, builds
its own tools, and adapts its retrieval as you use it.

## Project Mission

**The goal: sustainable AI inference with provenance.**

VaultBot exists to prove a single thesis: **you don't need a frontier
cloud model for everyday AI tasks.** A small local model + well-engineered
procedures + a vault of sourced knowledge can match a 70B cloud model for
most workloads — at a fraction of the energy cost, with every claim
traceable to its source.

Two pillars:

1. **Sustainable inference** — every query that runs on a ~4B local model
   instead of a 70B cloud model uses a fraction of the energy. Every
   procedure that migrates from the big model to the small model is a
   *permanent* energy saving. The vault compounds: knowledge stored once,
   used forever, zero re-computation.
2. **Provenance** — every knowledge claim in the vault is sourced and
   traceable. The vault is the knowledge base, not the model's training
   data. If it isn't in the vault with a citation, it doesn't exist.

> **This is the goal — not the current state.** VaultBot is a work in
> progress. The architecture is in place, but the longitudinal proof
> (small-model + procedures matching a frontier model on real workloads
> over time) does not exist yet. The mission is the direction; the work is
> getting there.

## Feature highlights

- **Answers from your vault** — fused retrieval (vector + lexical BM25 +
  wikilink graph + backlinks) pulls a connected subgraph, not just keyword
  matches.
- **Researches the web** — when the vault is thin, it digs multiple
  sources, corroborates them, and writes a permanent sourced note.
  Keyless by default; optional Tavily/SearXNG backends.
- **Scans for knowledge gaps** — dangling wikilinks and thin notes are
  ranked by a curriculum and researched in the background.
- **Self-modifies safely** — every code self-edit is verified
  (syntax + import-graph + pytest) and auto-rolled-back on failure.
- **Plan-first execution** — multi-step tasks are decomposed into
  concrete, verifiable steps before execution.
- **Small model cartridge** — a tiny local model handles cheap
  classification, tagging, and routing so the large model is only used
  for reasoning.
- **Provider/Model Registry** — mix and match Ollama, OpenRouter, Gemini,
  etc. through one interchangeable "pot".
- **MCP Server** — external MCP-compatible clients can query your vault's
  knowledge graph through a standard protocol.
- **Model preloading** — models are preloaded into GPU memory on startup,
  eliminating cold-start latency.

## Start here

| Page | What you'll learn |
|------|-------------------|
| [[Installation]] | One-command setup on Windows, macOS, or Linux |
| [[Configuration]] | Every `.env` variable and what it does |
| [[Architecture]] | How the two processes, agentic loop, and subsystems fit together |
| [[Retrieval]] | Fused vector + lexical + graph retrieval, context budgeting, calibration |
| [[Research-Engine]] | Multi-round keyless web research, source corroboration |
| [[Self-Improvement]] | Safe code editing, tool creation, rollback |
| [[Procedures]] | The procedure engine, cartridge routing, and library |
| [[Provider-Registry]] | The interchangeable LLM backend system |
| [[Safety-and-Security]] | Defense in depth, Safe Mode, audit trail |
| [[Troubleshooting]] | Common problems and their fixes |
| [[Contributing]] | How to develop, commit, and PR safely |
| [[Directives]] | How to shape VaultBot's behavior |

## Project links

- **Source code:** [ziggibot-uni/vaultbot](https://github.com/ziggibot-uni/vaultbot)
- **Issues:** [GitHub Issues](https://github.com/ziggibot-uni/vaultbot/issues)
- **Discussions:** [GitHub Discussions](https://github.com/ziggibot-uni/vaultbot/discussions)
- **License:** MIT — see [LICENSE](https://github.com/ziggibot-uni/vaultbot/blob/main/LICENSE)
- **Security:** see [[Safety-and-Security]] and [SECURITY.md](https://github.com/ziggibot-uni/vaultbot/blob/main/vaultbot/SECURITY.md)

## Project founder & custodian

**ziggibot-uni** is the project founder and custodian, and the sole merge
authority for this repository. Final say on project direction and what
ships. No copyright assignment is required from contributors — see
[[Contributing]].