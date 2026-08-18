# Mandatory rules (do / don't)

Compiled from book Appendix ה plus the extra items found when cross-checking the book. Sanctions are the book’s, not ours.

Action types: **MUST** / **MUST NOT** / **SHOULD**.

## A. Network, decentralization, local epistemology

| # | Action | Rule | If you break it |
|---|---|---|---|
| 1 | MUST | Run cop and thief as **two completely separate processes** | Total failure; Zero-Trust model broken |
| 2 | MUST NOT | Share memory or variables between the two sides | Immediate disqualification (information leak) |
| 3 | MUST | Orchestrator is the **single gateway** into subsystems | Instability / technical loss |
| 4 | MUST | Drive the match with a proper **state machine** | Deadlock → technical loss |
| 5 | MUST | Reject illegal state transitions | Logic error → loss |
| 6 | MUST | Deadline tracker so you never wait forever for the opponent | Timeout loss |
| 7 | MUST | Watchdog to detect frozen processes and persist state | Crash and lost official log |
| 8 | MUST | Live GUI shows **local truth only** | Illegal information leak |
| 9 | MUST NOT | Show the full objective board (both positions) in the live GUI | Project disqualification |
| 10 | MUST | Tunnel the local server to the **public internet** for league play | Cannot compete |

Also from the architecture chapter (binding):

- Cop code and thief code under **separate config dirs** (`config/police/` vs `config/thief/`).
- Do not import a shared module that holds **live state**.
- Localhost-only FastMCP is allowed **only in early coding**. League matches use public URLs.

## B. Board physics

| # | Action | Rule | If you break it |
|---|---|---|---|
| 11 | MUST | Shared config file is **byte-identical** on both sides | Match void (broken symmetry) |
| 12 | MUST | Raise minima only by agreement; **never lower** them | Score void |
| 13 | MUST | Move only orthogonally | Illegal move / technical loss |
| 14 | MUST NOT | Diagonal moves | Opponent rejects the move / loss |
| 15 | MUST | Announce every barrier placement **openly** | Board forgery; auto-loss at audit |
| 16 | MUST NOT | Lie about barrier location | Severe disqualification |
| 46 | MUST | Barrier on the thief’s **current** cell is a capture (cop wins) | — |
| 47 | MUST | Thief with no legal move is also captured | — |
| 48 | MUST | Score every ending from the scoring table (20/5, 5/10, 0/0) | — |

## C. Cryptography, logs, zero-knowledge

| # | Action | Rule | If you break it |
|---|---|---|---|
| 17 | MUST | Commit–Reveal over **SHA-256** | Solution is illegal |
| 18 | MUST | Keep the **nonce secret until the match ends** | Dictionary-attack risk; protection void |
| 19 | MUST | Technical-loss any hash mismatch at audit | Forging team gets **0** |
| 20 | MUST | Build a Replay Viewer that verifies the log | Submission requirement |
| 21 | MUST | Tell the truth on a capture claim | Immediate DQ for denying reality |
| 22 | MUST NOT | Fake a capture claim | Score 0, technical loss, no appeal |
| 23 | MUST | Cryptographically lock the scent model before play | Wrong decay formula voids the match |
| 24 | MUST | Signed hardware declaration (Step-0) before move 1 | No computational-fairness bonus |
| 53 | MUST | Step-0 includes the **Git commit hash** actually running | — |
| 54 | MUST | Report total LLM tokens used in the final JSON | — |

One `TAMPERED` result in Replay **voids the match immediately**. No appeal.

## D. Strategy, language, public network

| # | Action | Rule | If you break it |
|---|---|---|---|
| 25 | SHOULD | Do **not** let the LLM pick the physical move; use it for text and profiling only | Not a hard DQ, but hallucinations cause illegal/suicidal moves |
| 26 | MUST | Communicate in **free natural language** only | Preserves the psychological challenge |
| 27 | MUST NOT | Use a protocol of raw numeric positions | Disqualifies the character of the game |
| 28 | MUST | Token-bucket rate limiter on Gmail reports | Avoid HTTP 429 / account lock |
| 29 | MUST | DOS detector that can hard-lock sending | Protects the reporting account |
| 30 | MUST | Gmail OAuth scope **send-only** | Security fail → code DQ |

LLM-propose-moves is allowed **only** if both teams agree in writing before the match. Local code must still reject illegal moves.

## E. League, admin, competition integrity

| # | Action | Rule | If you break it |
|---|---|---|---|
| 31 | MUST | Play the **minimum counted matches vs different teams** (2) | No passing grade |
| 32 | MUST | Auto-report results via Gmail API | Missing report = no points for that match |
| 33 | MUST | Report is structured **JSON** | Free text cannot be processed; report rejected |
| 34 | MUST NOT | Send the end report as plaintext | Rejected → 0 for that round |
| 35 | MUST | Agree on the result; **each team sends its own report**. Missing or conflicting reports can zero **both** | Main anti-fraud rule |
| 36 | MUST | Full mutual log audit before agreeing the JSON result | Required before shared result |
| 37 | MUST | Declare the true counted-game count at the start of each match | Needed for diversity weighting |
| 38 | MUST NOT | Lie about game count | **Whole project disqualified** |
| 39 | MUST NOT | Push secrets/credentials to GitHub, even a private repo shared with the lecturer | Security fail / project fail |
| 40 | MUST | Put secrets in `.gitignore` | Required Gmail-API protection |
| 41 | MUST | Annotated Git tag on the submission version | Lecturer must be able to check the frozen version |
| 42 | MUST | Academic README (model, dilemmas, strategy, screenshots, RL curves if any) | Incomplete academically |
| 43 | MUST | Download Moodle Word template, fill it, save as PDF; do not move fields | Admin condition for a grade |
| 44 | MUST | **Every teammate** submits on Moodle separately | No personal grade otherwise |
| 45 | MUST | Unique 8-character group id, no spaces | Reports cannot be attributed |
| 49 | MUST | **Two GitHub repos** (cop + thief), cross-link in README, both links in Moodle, four links in the two teams’ JSON | — |
| 50 | MUST | Each repo contains at least: README, `config/`, PRD files, PLAN, TODOs | — |
| 51 | MUST | Auto reports go to **[agent report address]** | — |
| 52 | MUST | **One counted match per opponent** (warm-ups OK, not counted) | — |
| 55 | MUST | Self-grade **code quality only**, not league result | — |

## Contract / negotiation (physics chapter)

The shared contract is negotiated **pair by pair**. It is a **floor, not a ceiling**:

- Must not weaken book rules.
- Teams **may** upgrade rules and legally exploit any loophole **not** defined here, if both sides agree.

## Three different “tokens” — do not mix them

1. **Rate-limit tokens** — Token Bucket units for Gmail sending
2. **LLM tokens** — text units consumed by the language model (budget ~200k, locked at Step-0)
3. **OAuth tokens** — Access / Refresh for Gmail API
