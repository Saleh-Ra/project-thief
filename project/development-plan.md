# Development plan (recommended order)

Build **in layers**. Each layer must run **end-to-end** before the next. Skipping foundations (especially jumping from MCP to crypto/cloud) multiplies debug time.

Recommended: **one PRD file per layer**, implement, test, then add the next PRD. That matches the course “vibe-coding” SDLC: narrow natural-language goal → implement → verify → expand.

The example repo demonstrates local stages 1–4 and 6–7; stage 5 (public tunnel) you must prove yourselves.

## The seven stages

### Stage 1 — Base logic (Chapter 3)

**Build:** grid, movement rules, barrier quota, capture by coordinate overlap. Single process is OK **only** as a stepping stone; aim for two processes early.

**Done when:**

- Both agents move legally on the board
- A barrier beyond the quota is rejected
- Overlapping cells trigger capture

### Stage 2 — Basic FastMCP (Chapter 2)

**Build:** split into two processes; FastMCP servers; tools that send/receive **pure geometry** on localhost.

**Done when:** a geometric message from A is received and decoded correctly by B.

### Stage 3 — Blind strategy (Chapter 6)

**Build:** first brain with **full information** (no scent, no language, no lying). Heuristic, optional LLM-mapped-to-step (not recommended), or optional Q-learning.

**Done when:** given a known target, the agent computes and executes a shortest path with no manual help.

### Stage 4 — Language and scent (Chapters 4 and 6)

**Build:** replace raw coordinates on the wire with natural language; implement pheromone emit/decay; LLM or template for inference and lies; belief map.

**Done when:**

- Free-text reports are turned into inference
- Scent map updates and decays every full turn
- LLM/template produces a true or false hint

This is the most fragile stage. Do it only after 1–3 are solid.

### Stage 5 — Cloud and tunneling (Chapter 2)

**Build:** public URLs via ngrok or Localtonet; play from two machines.

**Done when:** a remote agent completes a full round against the local agent through the tunnel.

### Stage 6 — Security (Chapter 5)

**Build:** Commit–Reveal, nonce generator, Step-0 hardware declaration.

**Done when:** a move is committed then revealed with a valid nonce; Step-0 verifies hardware/commit.

### Stage 7 — Reporting and visualization (Chapters 7, 9, Appendix א)

**Build:** Gmail API + OAuth, finish GUI, polish Replay App.

**Done when:** match summary is emailed; GUI shows state; Replay restores a recorded round with Verified OK.

## Milestone discipline

A milestone is **not** “the code was written”. It is **“the behavior was observed end-to-end”**.

Do **not** start cryptography or the cloud before base logic and localhost MCP work.

## Suggested repo work while coding

Keep these in git from the start (required at submission anyway):

```
project/                 # this knowledge base (already here)
src/common/              # engine copied later into the police repo
src/thief/               # thief brain / identity only
docs/PRD.md, PLAN.md, TODO.md, PRD_<layer>.md
config/                  # this repo's thief config (game.json + game.toml)
```

Police is a **new repo later**, with a copy of `src/common/`. Do not put
`config/police/` in this tree.

We have not created the code PRDs yet. Next implementation step after you say go:
`docs/PRD.md` + Stage 1 engine in this thief repo.
