# Live GUI and Replay Viewer

Observability is part of the system, not decoration. Two different tools:

| Tool | Question it answers |
|---|---|
| Live GUI | What is happening **now**? |
| Replay Viewer | Did the past **actually happen** as claimed? |

## Local truth (binding)

Each agent’s UI may show **only** what that agent is allowed to know:

- its own position
- the scent **it** senses
- hints it received
- its own belief heatmap

**No bird’s-eye view** showing both real positions at once. That would leak `S` and break the Dec-POMDP.

## Live GUI

Each side runs its own GUI (book examples: Tkinter or PyQt).

### Belief heatmap

Grid the size of the board. Cells with high P(opponent here) go deeper red (cop window = belief about thief; thief window = belief about cop). You never see the opponent’s true cell, only a live probability cloud.

### Turn banner

- **Green `YOUR TURN`** — opponent MCP said it is your turn; input enabled
- **Gray `LOCKED`** — you already sent Commit; ignore clicks until the turn returns

This is the visual form of the async state machine. It prevents a race where both sides act on the same step.

### Screenshots required for submission

- Live GUI belief map
- Replay Viewer showing **Verified OK**

## Replay Viewer (mandatory deliverable)

Load the final log, e.g. `logs/police_match.json`. Step forward/back through time.

On **every** step:

1. Read nonce, move (and the rest of the sealed fields in the real protocol)
2. Recompute SHA-256 over the canonical payload
3. Compare to the stored commitment
4. Match → green **Verified OK**
5. Any mismatch → red **TAMPERED** and **immediate match disqualification**

One tampered step voids the whole match. No “almost matches”. No human appeal.

The book’s code sketch hashes `nonce|move` for teaching; the real seal covers State, Move, Intent, Nonce, hint, verdict, step, role, as in Chapter 5.

## Why this exists

History is stored in a **local** log on each machine. Without crypto, a player could rewrite the past. Commit–Reveal + Replay turns the log into an unforgeable witness.
