# Safety and Security

VaultBot runs entirely on your machine. It does not phone home, send
telemetry, or share your data unless you explicitly configure a cloud
LLM.

## Defense in depth

VaultBot stacks multiple independent safety layers. No single layer is
the last line of defense — each one catches what the others miss.

### Safe Mode (default-on)

13 dangerous tools (code execution, self-editing, file deletion, git
operations) are blocked unless you explicitly opt into Developer Mode.
`safe_mode.py` is the gate.

### Self-edit verification

When self-modification is enabled, every code change goes through a
4-stage gate: AST syntax check → import-graph verification → pytest →
automatic rollback on failure. See [[Self-Improvement]].

### Authenticated API

A 256-bit shared secret guards all sensitive endpoints. The token is
generated on first run and stored locally with restricted permissions.
`auth.py` enforces it — other local processes can't hijack the API.

### Secret scrubbing

`subprocess_utils.scrubbed_env()` strips API keys and tokens from any
subprocess the agent spawns. LLM-authored code cannot read or
exfiltrate them.

### Session audit trail

`session_logger.py` logs all agent actions to an append-only JSONL trail
with automatic secret redaction. You can replay any session to see
exactly what the agent did and when.

### Sandboxed verifiers

Plan verification expressions are evaluated in an AST-walking
interpreter — no `eval()`, no attribute-chain escapes. The verifier
can't be tricked into running arbitrary code.

### Rate limiting

`rate_limit.py` is a token-bucket limiter on all endpoints. It prevents
runaway loops or abuse from exhausting the LLM budget.

### Localhost-only

The backend binds to `127.0.0.1`. CORS is restricted to Obsidian and
localhost origins. It is not designed for multi-user or networked
deployment.

### Vault guard

`vault_guard.py` blocks writes to:
- **Sacred journals** — notes with date-only filenames (e.g.
  `2026-08-18.md`)
- **LOCKED notes** — notes with a `locked: true` frontmatter field

### No silent fallbacks

VaultBot follows a **fail-loud principle**: all code must fail loudly.
No fallbacks, no silent degradation. When you write an `except` block,
choose one of:

1. **Raise** — remove the try/except entirely.
2. **Surface** — call `notify_problem()` so the user gets a `Diagnosis`
   card.
3. **Narrow** — catch only the specific exception type.
4. **Keep** — if genuinely best-effort, add `# noqa: BLE001 — <reason>`.

Never `except Exception: pass`. The ruff config selects `BLE001`
(blind-except) and `tests/test_no_silent_swallow.py` AST-scans for
silent-swallow patterns. Both will catch new violations in CI.

## Reporting a vulnerability

If you find a security vulnerability, please **do not** open a public
GitHub issue. Report it privately:

- **GitHub Security Advisory**: Go to the
  [Security tab](https://github.com/ziggibot-uni/vaultbot/security/advisories)
  and click "Report a vulnerability."
- **Alternative**: Open a regular issue with the title
  `[SECURITY] <short summary>` and the maintainer will convert it to a
  private advisory.

Please include a description, steps to reproduce, and affected versions.

### What to expect

- Acknowledgement within 7 days, usually sooner.
- An assessment and fix timeline based on severity.
- Coordinated disclosure: a fixed release and credit (if you'd like)
  once the issue is resolved.

### Scope

This policy covers the backend (`vaultbot_backend/`), the Obsidian
plugin (`.obsidian/plugins/vaultbot/`), and the standard `baseline/`
directive templates. It does **not** cover dependency bugs (report
upstream), user modifications to their vault, or exposure of private
data from a user committing their `.env` against guidance.

## Key files

| File | Role |
|------|------|
| `safe_mode.py` | Safe Mode / Developer Mode gate |
| `vault_guard.py` | Sacred/locked note protection |
| `auth.py` | Plugin-backend shared-secret auth |
| `rate_limit.py` | Token-bucket rate limiter |
| `subprocess_utils.py` | Console-free subprocess + secret scrubbing |
| `session_logger.py` | JSONL audit trail with secret redaction |
| `safe_writer.py` | `safe_write` + `js_safe_write` gates |
| `code_verify.py` | Subprocess verification |
| `error_types.py` | `Diagnosis` dataclass + `ProblemCategory` enum |
| `diagnostics.py` | `classify_error(exc, context)` |
| `chat_helpers.py` | `notify_problem()` — typed WS event to user |