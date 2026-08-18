# How the game is played

## Setup before a match

1. Two teams (or one team testing cop vs thief locally) negotiate a **shared contract**.
2. Both sides load the **same** signed `config/game.json` (byte-identical).
3. Each side keeps a **private** `config/game.toml` (ports, opponent URL, strategy class, LLM mode, email).
4. Both sides lock the **scent emission/decay formula** cryptographically (hash of the agreed formula + a numeric example).
5. **Step-0:** each side publishes a signed hardware/software declaration (OS, CPU, RAM, GPU, LLM name, code version, group name, mini-game number, **GitHub commit hash**).
6. Each team declares how many **counted** league matches it has already played (false declaration = project disqualification).
7. Agents expose FastMCP servers through a **public tunnel** (ngrok / Localtonet) for league play. Localhost is allowed only during early coding.

Default opening example (negotiable): thief at center `[3,3]`, cop at corner `[0,0]`, origin top-left, indices from 0.

## The board

- Square grid. Default / minimum size: **7×7**.
- Cell = `(row, col)`.
- Default origin: top-left `(0,0)`, row grows downward.
- Origin corner and start index are **negotiable**, but **must be identical** on both sides. If one team counts from 0 and the other from 1, the match collapses.
- Barriers occupy a cell and make it impassable for **both** players for the rest of the match. No undo.

## A turn

Each agent may do **one** action:

- Move one cell **N / S / E / W**, or **STAY**.
- **No diagonals.** An illegal move is rejected by the opponent (who enforces physics).

### Cop extra action

If the cop **stays**, it may place a barrier on:

- the cell it currently occupies, **or**
- one of the four orthogonally adjacent cells.

Rules:

- Max barriers: **14** (minimum; may raise by agreement).
- Must **announce every barrier placement and its exact cell truthfully**. Hidden barriers and lying about location are forbidden.
- Barrier on the thief’s **current** cell = **capture**.
- Thief with **no legal move** (blocked by barriers and/or board edge) = **capture**.

## What each agent can see (local truth)

Neither agent sees the opponent’s real cell.

Each agent receives:

1. **Opponent scent field** (not its own). Scent is a physical side-effect of being somewhere. You cannot plant a fake trail on a cell you are not on. Staying or returning only **strengthens** scent there, which helps the opponent find you.
2. **A verbal hint** in natural language (max **15** words by default). It may be true or a lie. This is the **only** deception channel.

Optional flavor: if `[game arena]` is set (example: `"New York"`), hints may use real landmarks (“slipping near Times Square”). Empty arena = generic wording.

**Forbidden on the wire:** sending raw numeric coordinates as the communication protocol. The match must be played in free natural language.

## Scent (stigmergy)

When an agent moves or stays, it emits a **5×5** scent field around itself.

- Center intensity: **0.9**
- Intensity falls radially with distance from the agent
- After **both** cop and thief have moved (one full turn), every cell decays:

```
τ_ij(t+1) = max(0, (1 − ρ) · τ_ij(t) + Δτ_ij)
```

- `ρ = 0.10` (so existing scent keeps 90% each full turn)
- `Δτ_ij` is the new emission at that cell (0.9 at the agent’s cell, less nearby, 0 far away)
- Values are clipped at 0. Practical range described in the book: `[0, 0.9]`

A single deposit stays “readable” about 6–7 turns. Re-emission while staying keeps the peak high.

**Before the series starts**, both teams must exchange the full emission/decay model plus a numeric example (e.g. center 0.9, after one decay `0.9 * (1-ρ)`), confirm they interpret the formula the same way, then lock it with SHA-256. Sharing the scent-engine code is allowed and recommended.

## Belief and movement

Each side keeps a **belief heatmap** the size of the board: `b(s) = P(opponent is in cell s | scent, hints)`.

On each incoming hint, update with Bayes and a **reliability weight** on the text (because text can lie). If scent contradicts the hint (“I went north” but all scent is south-east), lower trust in language and follow the scent.

Default movement policy:

- Cop: take a legal move that **minimizes Manhattan distance** to `arg max b(s)`
- Thief: take a legal move that **maximizes** that distance (run away from the believed cop)

Manhattan on this grid:

```
D = |x_self − x_target| + |y_self − y_target|
```

The LLM does **not** choose the cell. It only writes the bluff / reads the opponent’s language. Exception: both teams may **mutually agree in writing before the match** to let an LLM propose moves, but local code must still reject illegal ones. Default remains algorithmic.

## Cryptographic handshake of every move

Every step, both agents run Commit–Reveal:

1. **Commit** — choose physical move + hint + Intent flag (`truth` / `lie`) + fresh nonce. Hash canonical JSON with SHA-256. Send **only** `H_commit`.
2. **Acknowledge** — opponent confirms it locked the commitment. Neither side can back out.
3. **Reveal** — send Move + verbal hint. **Nonce stays hidden.**
4. **Audit / Final Reveal** — only at **end of the whole match** are all nonces revealed. Each side recomputes SHA-256 and compares to the original commits.

Any hash mismatch = **tampering** = **technical loss / disqualification**. No human judgment.

Canonical JSON: sorted keys, separators `(",", ":")`. The sealed record is richer than the four core fields and also includes hint text, verdict, step number, role, sub-game.

Nonce: cryptographic (`secrets.token_hex`, not `random`). Hidden until final audit so the opponent cannot dictionary-attack the small move set.

## Capture claim

When the cop claims capture (`Capture Claim`), the thief has a **cryptographic duty to answer truthfully**. Lying here is always caught at log-audit and causes total disqualification.

## How a mini-game ends

A mini-game lasts at most **35** moves (minimum / default). Survival threshold is also **35**.

| Event | Condition | Cop points | Thief points |
|---|---|---|---|
| Successful capture | Cop lands on thief’s cell and claims Capture | 20 | 5 |
| Long survival | Thief lasts 35 valid steps without capture | 5 | 10 |
| Technical loss | Crash, timeout, or crypto forgery | 0 | 0 |

A **series** vs one opponent is **6 mini-games**. If total points tie, each team gets **2** (tie score).

## After the match

1. Mutual **log audit** (nonces + re-hash).
2. Both teams **agree on the result**.
3. **Each team separately** emails a signed structured JSON report to the lecturer.
4. If one side does not send the report, **that side gets no league points**, even if it won on the board.
5. Conflicting reports / missing agreement can zero **both** teams.

Counted league rule: **one counted match per opponent**. Warm-ups are allowed and recommended. Repeating the same opponent for extra points is forbidden.

## Turn synchronization (no race)

Play is asynchronous. Typical state machine:

```
WAITING_FOR_OPPONENT
  → COMPUTING_MOVE
  → COMMITTING
  → AWAITING_REVEAL
  → VERIFYING
  → (back to WAITING_FOR_OPPONENT)
```

Any communication stage can go to `TECHNICAL_LOSS`. Illegal transitions are rejected. GUI turn banner is green on your turn, gray/locked after you send Commit.
