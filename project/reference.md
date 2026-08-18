# Reference card

## People and course

- Lecturer: Dr. Yoram Reuven Segal
- Course: Orchestration of AI Agents, CS, University of Haifa
- Book version: 3.0.0
- Example-code version: 3.0.0

## Addresses

| Use | Address |
|---|---|
| Share GitHub repos / general lecturer mail | `rmisegal@gmail.com` |
| **Only** destination for automatic agent JSON reports | `rmisegal+uoh26finalgame@gmail.com` |

## Example / reference code

https://github.com/rmisegal/Game-P2P-Cop-Chase

Learning only. Not a submission skeleton. Book + `parameters.md` override the example.

Useful paths mentioned there:

- `docs/STRATEGY.md` — how to plug in a brain
- `docs/RESEARCH-REPORT-Performance-Analysis.md` — token/rate-limit planning template

Run sketch:

```
uv sync
uv run python -m police_thief peer --role police
uv run python -m police_thief peer --role thief
uv run python -m police_thief replay --log logs/police_match.json
```

## JSON artifacts

| Role | Pattern |
|---|---|
| Pre-match declaration | `declaration_<game_id>.json` |
| Locked mini-game config | `config_<game_id>_g<NN>.json` |
| Step log for Replay | `log_<game_id>_g<NN>.json` |
| Series result (email attachment) | `result_<game_id>.json` |

All four share `game_uid`. Result email is machine-readable JSON, not plaintext.

## Config files

| File | Shared? | Format |
|---|---|---|
| `config/game.json` | Yes, signed, byte-identical | JSON |
| `config/game.toml` | No, per peer | TOML |
| `config/police/` vs `config/thief/` | Separate trees | both |
| `rate_limits.json` | Shared rate-limiter config | JSON |

## Strategy TOML keys

| Key | Role |
|---|---|
| `[strategy].thief_class` | Your thief brain `package.module:Class` |
| `[strategy].police_class` | Your cop brain; `_decide_move` also chooses barriers |
| `[trash_talk].provider` | `template` (default) / `ollama` / `claude_api` / `claude_cli` |
| `[trash_talk]` `every_n_steps` | Call LLM only every N turns |

Empty `[strategy]` → bundled heuristic.

## LLM providers (verbal only)

| Provider | Cost |
|---|---|
| `template` | 0 tokens, default |
| `ollama` | 0 API tokens, local |
| `claude_api` | counts toward ~200k series budget |
| `claude_cli` | highest, subscription |

Gmail OAuth scope:

`https://www.googleapis.com/auth/gmail.send`

Gitignore always:

- `credentials.json`
- `token.json`

## Git tag

```
git tag -a v1.0-submission -m "Final submission: Police-Thief P2P, group N"
git push origin v1.0-submission
```

## Scoring cheat sheet

| Ending | Cop | Thief |
|---|---|---|
| Capture | 20 | 5 |
| Thief survives 35 | 5 | 10 |
| Technical loss | 0 | 0 |
| Series tie vs that opponent | 2 | 2 |
| Diversity win vs new opponent | +10 | — |

## Physics cheat sheet

- Board ≥ 7×7, 2 agents
- Moves: N/S/E/W/STAY, no diagonals
- Cop barriers ≤ 14, stay-to-place, adjacent-or-here, announced, permanent
- Barrier-on-thief or no-legal-move = capture
- Scent 5×5, peak 0.9, decay 0.10
- Series = 6 mini-games, move/survival cap 35
- Pass floor = 2 counted matches vs different teams, cap 10, one counted per opponent

## Course lecture map (why the project looks like this)

| Lectures | What they feed |
|---|---|
| L01 | Incremental / vibe-coding SDLC, PRDs |
| L02–L04 | Deep learning + Transformer attention (language layer) |
| L05 | Orchestrator, sub-agents, token windows |
| L06 | Multi-agent teams / tools |
| L08 | Local LLM via Ollama |
| L09 / ex06 | Two agents over MCP + external tools (Gmail). Project upgrades that to **adversarial public** play |
| L10 | Distill cloud → local model |
| L11 | Swarm pheromones, fading, no central controller |

## Keyword index

Dec-POMDP · P2P · MCP · FastMCP · ngrok · stigmergy · pheromone decay · Commit–Reveal · SHA-256 · nonce · zero-knowledge spirit · Bayesian belief · Manhattan · optional Q-learning · Orchestrator · Watchdog · Gatekeeper · Token Bucket · Gmail API · OAuth 2.0 · computational fairness · Replay Viewer · local truth
