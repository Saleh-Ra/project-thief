# Architecture and protocol

## Paradigm

Classic games have a central **game server** that holds ground truth. This project **removes the judge**. Each peer holds only **local truth**. Trust is built from signatures and verification, not from a third party.

Each agent is:

- **Server** — exposes FastMCP tools (e.g. receive a signed move)
- **Client** — calls the opponent’s tools over the network

There is no “strong” side. The topology is fully symmetric.

## Three internal parts of an agent

| Part | Job | Integration |
|---|---|---|
| Local FastMCP server | Resources, expose actions, async replies | `@mcp.tool` for crypto-signed payloads |
| Client engine | Game logic, call strategy module, time turns | Connect to opponent URL, invoke their tools |
| LLM | Produce / parse natural-language hints | Local Ollama or cloud API / CLI |

The LLM never decides legal physics. The client engine + crypto verification do.

## FastMCP sketch (illustration, not law)

```python
from fastmcp import FastMCP

mcp = FastMCP("police_thief_peer")

@mcp.tool
def receive_move(signed_move: str, signature: str) -> dict:
    is_valid = verify_signature(signed_move, signature)
    return {"accepted": is_valid, "move": signed_move if is_valid else None}

if __name__ == "__main__":
    mcp.run(transport="http", host="0.0.0.0", port=8000)
```

League play: expose this through **ngrok** or **Localtonet** so the opponent can reach a public URL. If a tunnel dies, the other side cannot verify moves → deadlock. Tunnel robustness is part of game robustness.

Complementary protocols **A2A** and **ACP** are recommended reading only. **MCP is mandatory and must not be replaced.**

## Isolation (binding)

During local development you will run cop and thief on **one machine**. That is the dangerous case.

- Two **processes**
- Two config trees: `config/police/` vs `config/thief/`
- Two GitHub repositories at submission
- No shared live state, no shared-memory shortcut

A “it works on my laptop because they share a dict” solution is an **architecture fail**, even if the match looks playable.

## Config: JSON vs TOML

Ask: *must the opponent agree on this value, or depend on it?*

- **Yes → JSON** (shared, signed, exchanged)
- **No → TOML** (private, local, not sent, not hashed)

### Shared signed file — `config/game.json`

The constitution: board, starts, barriers, scoring, pheromones, league numbers, rate-limiter. Both peers load **byte-identical** copies. Pre-match signature exchange **refuses to play** on mismatch.

Also JSON: the four lifecycle files (declaration, config, log, result) and `rate_limits.json`. Canonical serialization (sorted keys) so `config_sha256` matches.

### Private file — `config/game.toml`

Group identity, my port, opponent URL, `[strategy]`, `[trash_talk]`, `[llm]`, email, GUI. Example skeleton from the book:

```toml
version = "1.10"

[game]
group_name = "My-Team"
group_id   = "my-team"
sub_game_number = 1
members = ["id-1001", "id-1002"]
repos = { cop = "https://github.com/you/repo", thief = "https://github.com/you/repo" }

[network]
my_port = 8802
opponent_url = "http://127.0.0.1:8801/mcp"
turn_timeout_seconds = 180

# [strategy]
# thief_class  = "my_team.strategy:MyThiefBrain"
# police_class = "my_team.strategy:MyPoliceBrain"

# [trash_talk]
# provider = "template"   # template | ollama | claude_api | claude_cli

[llm]
model = "claude-opus-4-8[1m]"
step_deadline_seconds = 30

[email]
recipient = "rmisegal+uoh26finalgame@gmail.com"
mode = "draft"
```

If `game.json` exists, it **overrides** overlapping TOML keys.

## Commit–Reveal (SHA-256)

Core hash (illustration; real record is richer):

```
H_commit = SHA256( State ∥ Move ∥ Intent ∥ Nonce )
```

Implemented as canonical JSON, then SHA-256 hex digest. Compare with `secrets.compare_digest`.

Sequence:

1. Commit — send hash only
2. Acknowledge — both locked
3. Reveal — Move + Hint; nonce still hidden
4. Final Reveal — all nonces at **end of match**; mutual audit

This is the “coin-flipping over the phone” idea: commit while sealed, reveal only after the opponent is also locked. Prevents time-travel, changing a move after seeing the opponent, and denying past statements.

## Step-0 (computational fairness)

Before move 1, sign a JSON blob of:

- OS, CPU cores/freq, RAM, GPU/VRAM, LLM name
- code version, group name, mini-game number
- **GitHub commit hash** of the running code

LLM token use is also monitored and locked so it cannot be denied later. League scoring **normalizes** for hardware: a clever light algorithm on a modest laptop can beat a heavy model on a supercomputer.

Code **may** change between matches. Each match **must** declare the exact commit that ran. That commit also goes in the email JSON field `github_commit`.

## Orchestrator and reliability

**Orchestrator** = single gateway. It starts MCP connections, runs the decision module, talks to log managers and commit machinery. It coordinates; it does not contain low-level comms or the brain.

Subsystems behind it:

- MCP Connector
- Decision Module
- Log Manager
- Deadline Tracker
- Watchdog

No module talks to another module directly.

**Deadline Tracker:** every FastMCP request has a timestamp and expiry. On timeout: controlled retry or technical loss. A hanging request with no deadline is the recipe for deadlock.

**Watchdog:** independent background process. If the main loop emits no heartbeat for too long (example sketch used 180s; parameter table default watchdog threshold is **60s**), persist state and controlled shutdown.

Typical legal transitions:

```
WAITING_FOR_OPPONENT → {COMPUTING_MOVE}
COMPUTING_MOVE       → {COMMITTING, TECHNICAL_LOSS}
COMMITTING           → {AWAITING_REVEAL}
AWAITING_REVEAL      → {VERIFYING, TECHNICAL_LOSS}
VERIFYING            → {WAITING_FOR_OPPONENT}
TECHNICAL_LOSS       → {}   # terminal
```

## Gatekeeper (outgoing mail)

Three stacked gates before Gmail API:

1. **Quota Manager** — daily safety cap
2. **Token Bucket** — smooth send rate
3. **DOS Detector** — lock the pipe on loop/spam pattern (circuit breaker)

Token-bucket update:

```
tokens ← min(C, tokens + r · Δt)
allow  ⇔ tokens ≥ 1
```

Honor HTTP **429** with backoff. Blind retry can suspend the Google account.

OAuth 2.0, scope **only**:

`https://www.googleapis.com/auth/gmail.send`

Never commit `credentials.json` or `token.json`. Put both in `.gitignore` **before the first commit**. If a secret is pushed even once, deleting it later is not enough — rotate credentials in Google Cloud Console.

See `league-and-submission.md` for the report JSON files and `reference.md` for addresses.
