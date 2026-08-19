# Retrieval

VaultBot's retrieval is **fused** — it combines three signals to pull a
connected subgraph of your notes, not just keyword matches.

## The three signals

### 1. Vector search (FAISS)

`vault_indexer.py` builds a FAISS index over every note in your vault.
Notes are chunked and embedded with `nomic-embed-text` (always local,
~270 MB). The index is queried with cosine similarity to find the
chunks most semantically related to your question.

> **Current scale:** FAISS uses brute-force search (`IndexFlatL2`), which
> is fine up to ~50k notes. IVF or HNSW indexing would be needed beyond
> that. See the [limitations](Home#feature-highlights).

### 2. Wikilink graph

`vault_graph.py` treats Obsidian's `[[wikilinks]]` as a directed graph.
When retrieval finds a relevant note, it walks the graph to pull
connected context — the notes your relevant note *links to*, and the
notes that *link back to it* (backlinks). This is what makes VaultBot
"know" things that are connected but not keyword-similar.

### 3. Backlinks

Backlinks (which notes point at a given note) are a strong signal of
topical relevance. They're folded into the graph walk above.

## Multi-resolution context (the cortical hierarchy)

VaultBot builds context at three resolutions, modeled on a cortical
hierarchy:

```
L2 (bird's-eye)   MOC notes — cluster-level orientation, ~500 chars
L1 (highway)      Concept cards — terse, hop-able summaries of each note
L0 (drill-down)   Full raw content of the single most-relevant note
```

- The **MOC** (Map of Content) orients the model at the cluster level.
- **L1 cards** are the thought-highway — terse summaries of each note in
  the subgraph that the model reasons over.
- **L0 drill-down** is the full raw content of the single most-relevant
  note — no truncation.

This means the model always sees the most relevant subgraph **without
context flood**. MOC and L1 cards are compact; only the one note that
matters most gets full detail.

## Context budgeting

`context_budgeter.py` and `chat_context.py` keep the vault usable as it
grows:

- **Token cap** — the total context budget is capped; notes are
  compacted, truncated, and prioritized so the model always sees the
  most relevant subgraph.
- **Tool-result aging** — old tool results in the conversation history
  are aged out (summarized or dropped) so they don't eat the budget
  forever.
- **History sanitization** — tool-call / tool-role messages are
  converted to system messages before being sent to Ollama (some local
  models break on tool-role history).

## Adaptation

Two adaptation loops are architecturally in place (no longitudinal
benchmark yet — building that measurement is a top goal):

- **Embedding drift** — re-ranks results based on what you found useful
  over time.
- **Lazy condensing** — verbose notes are condensed as they're used, so
  the vault gets denser and more hop-able as you use it.

## Calibration

`calibration.py` tracks retrieval quality and feeds improvements back
into the index. The retrieval golden-set is currently ~30–50
hand-curated queries — expanding it to a statistically meaningful size
with inter-annotator agreement is an active priority.

## Key files

| File | Role |
|------|------|
| `vault_indexer.py` | FAISS index management, chunked embeddings |
| `vault_graph.py` | Wikilink graph, context builder |
| `fused_retrieval.py` | Combines vector + graph + backlinks |
| `context_budgeter.py` | Token-aware context management |
| `calibration.py` | Retrieval quality tracking and improvement |
| `chat_context.py` | Token cap, tool-result aging, history sanitization |