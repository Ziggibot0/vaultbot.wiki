# Directives

Directives are how you shape VaultBot's behavior. VaultBot ships
**curious, not opinionated** — it doesn't assume you want autonomy, or
that you hate certain sources, or that you like bullet points.

## Two ways to set a directive

### 1. Copy a template from `baseline/`

The `baseline/` folder contains starter directive templates you can
copy into your vault root to activate:

- `Autonomy-Directive.md` — act on its own, report after the fact
- `Vault-Knowledge-Only-Directive.md` — never reference training data
- `IDK-Fallback-Directive.md` — say "I don't know" when stuck
- `Communication-Preferences.md` — how you like to be talked to (template)
- `No-Wikipedia-Directive.md` — block Wikipedia at every layer (research
  engine enforces this in `source_classification.py`)

Copy the file, edit it to taste, and VaultBot picks it up on the next
turn.

### 2. Just tell it in chat

Or just tell VaultBot in chat ("keep your answers short", "don't use
Wikipedia", "ask before you write notes") and it will store that as a
directive note itself. The directive note is gitignored (personal), so
it stays in your vault and ships to no one else.

## How directives are enforced

Directives are **boot-injected into the system prompt every turn**. The
agent's system prompt is assembled from:

1. Identity (`IDENTITY.md` + `SELF_MODEL.md`)
2. Active directives (every directive note in your vault root)
3. Vault context (retrieved subgraph for the current turn)
4. Procedure hints (if the turn matches a procedure trigger)

This means directives are **architectural**, not advisory — the model
sees them as part of its identity, not as a suggestion it can ignore.

## The baseline membrane

`baseline/` templates are shipped to everyone (committed, `baseline:
true`). Your **active** directives live at the vault root and are
gitignored — they're personal. You can share a directive you've found
useful by promoting it to `baseline/` in a PR (see [[Contributing]]).