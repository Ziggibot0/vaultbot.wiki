# Research Engine

When the vault is thin, VaultBot digs the web. The research engine is
**LLM-free for the mechanical work** (search, fetch, clean, score) — the
LLM is only used for synthesis at the end. This is the reason VaultBot
can run on a free local model.

## Keyless by default

The default `freesearch` backend needs **no API keys**. It composes three
free engines:

- **DuckDuckGo Lite** — general web
- **Marginalia** — long-text, non-commercial pages
- **arXiv** — academic preprints

Optional backends for fuller coverage:

- **SearXNG** — self-hosted aggregator (Docker). The setup script
  auto-starts a SearXNG container if Docker is present, giving full web
  coverage (Google, Brave, etc.) with no API key.
- **Tavily** — paid API, fast and high-quality. Set
  `VAULTBOT_RESEARCH_BACKEND=tavily` and `TAVILY_API_KEY`.

## The research loop

`research_engine.py` orchestrates a **multi-round dig**:

```
1. Generate initial queries from the gap
2. For each round (up to the budget):
   a. Search all configured engines in parallel
   b. Classify URLs (blocked, academic, relevance)
   c. Fetch and clean the top pages
   d. Detect gaps in the gathered material
   e. Generate follow-up queries to fill the gaps
3. LLM synthesis of all sources into a single sourced note
4. Write the note to the vault, re-index
```

Gap detection is the key — the engine doesn't just grab the first page
and stop. It reads what it gathered, notices what's missing, and runs
follow-up queries to fill the gaps.

## Source classification

`source_classification.py` classifies every URL before fetching:

- **Blocked** — Wikipedia is blocked at every layer per operator
  directive (see [[Directives]]). Other domains can be blocked via
  configuration.
- **Academic** — arXiv, DOI resolvers, university domains. Preferenced
  in scoring.
- **Relevance** — a text-similarity score against the original query.

`text_scoring.py` does pure text scoring (keyterms, sentence scoring)
— no LLM calls. This keeps the research loop cheap.

## Provenance

Every claim in the resulting note carries a citation. The vault is the
knowledge base — if it isn't in the vault with a citation, it doesn't
exist. The synthesis step is the only place the LLM touches the research
loop, and it's instructed to preserve source attributions.

See [[Safety-and-Security]] for the no-hallucinated-sources enforcement.

## Autonomous researcher

`autonomous_researcher.py` runs the research engine in the background:

- Scans for **knowledge gaps** — dangling wikilinks (notes that don't
  exist yet) and thin notes (notes below a quality threshold)
- Ranks gaps with a **Voyager-style curriculum** — learning value, not
  just frequency
- Researches gaps autonomously, writes notes, re-indexes
- **Checkpointed** — survives crashes and resumes mid-cycle
- Yields to active chat turns — never competes with you for the LLM

The decision logic for each cycle lives in a **procedure**,
`Autonomous-Research-Cycle.md` — see [[Procedures]]. The Python class is
a thin executor; all gap filtering, prioritization, and budgeting logic
lives in the procedure note and can be edited without a backend restart.

## Key files

| File | Role |
|------|------|
| `research_engine.py` | Multi-round web research orchestration |
| `free_search.py` | Keyless search backends (DuckDuckGo, Marginalia, arXiv) |
| `source_classification.py` | URL classification (blocked, academic, relevance) |
| `text_scoring.py` | Pure text scoring (keyterms, sentence scoring) |
| `autonomous_researcher.py` | Background gap-filling, curriculum ranking |