# What we must build

This is the product list. If a box is missing, the project is incomplete.

## Two agents, two processes, two repos

- Cop agent (full system)
- Thief agent (full system, symmetric)
- Separate processes, separate config trees, separate GitHub repositories
- Cross-links in READMEs

## Shared physics and private settings

- Signed shared `config/game.json` (byte-identical, hashed)
- Private `config/game.toml` per peer
- Pre-match negotiation + cryptographic lock of scent formula
- Distinct config filename per match, committed to GitHub

## Game engine

- 7×7+ discrete board, orthogonal moves + stay
- Barrier placement with quota, truthful announcement, capture-by-overlap and capture-by-entrapment
- Scoring table enforcement
- Survival / move cap (35)
- Natural-language hints only (word cap)
- Scent emission 5×5, peak 0.9, decay 0.10, both sides emit, each side reads **opponent** scent only
- Bayesian belief heatmap used for decisions

## Networking

- FastMCP server + client in each agent
- Tools for exchanging signed commits/reveals
- Public tunneling (ngrok / Localtonet) for league
- Timeouts, retries, no infinite wait

## Integrity

- Commit–Reveal SHA-256 every step
- Cryptographic nonce, hidden until final audit
- Mutual log audit at end
- Tamper → technical loss
- Step-0 signed hardware + commit-hash declaration
- Token-use accounting

## Agent architecture

- Orchestrator as single gateway
- Legal state machine
- Deadline Tracker
- Watchdog with heartbeat + state persistence
- Gatekeeper on outgoing Gmail (quota, token bucket, DOS lock)

## Strategy module (the “brain”)

- Separate from transport
- One of: Manhattan+Bayes, custom heuristic, optional RL
- Cop barrier policy
- Verbal layer via template / Ollama / cloud / CLI
- LLM not used as the legal move oracle (unless both teams pre-agree)

## UI

- Live GUI per agent: local-truth heatmap + turn banner
- Replay Viewer: step through log, Verified OK / TAMPERED
- Screenshots for submission

## Reporting

- OAuth send-only Gmail
- Four JSON artifacts per match; result JSON emailed automatically **by each side**
- Destination: `rmisegal+uoh26finalgame@gmail.com`
- Secrets never in git

## Process / documentation (graded)

- Seven PRD files (one per build layer) recommended and expected in the repo
- PLAN + TODOs
- Academic README in both repos
- Annotated tag `v1.0-submission`
- Moodle PDF from official template
- 8-character group id
- At least 2 counted league matches vs different teams (max 10)

## What we should *not* do

- Start from the example repo as if it were the homework
- Share memory between cop and thief “just for debugging” and leave it in
- Show both real positions in the live GUI
- Send coordinates on the wire
- Skip localhost proof and jump to crypto+cloud
- Push `credentials.json` / `token.json`
- Let the LLM drive the grid
- Play the same opponent repeatedly for points
- Self-grade based on league wins
