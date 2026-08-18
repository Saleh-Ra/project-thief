# League, Gmail, GitHub, Moodle

## The league

The project is not graded only in a closed lab. Agents from different teams play **live** on the public internet, no central judge, no pre-set timetable.

- Success vs a changing population of unknown opponents, not vs a fixed test script
- Educational goal: **robust** systems, not overfit demos

### Counted matches

- Minimum to pass: **2** counted matches vs **different** teams
- Maximum counted: **10** per team
- **One counted match per opponent**. Warm-ups allowed, not counted
- After the counted match and both sides agree, they send the end-of-match message. Do not play another counted match vs the same team for points
- **Diversity reward +10** for beating an opponent you have not played (counted) before
- At match start, declare how many counted games you already played. The lecturer sees the true count from previous emails. **A false declaration disqualifies the project**
- Computational fairness: scoring favors efficient algorithms on modest hardware over raw cloud spend
- Series of **6** mini-games vs that opponent; if totals tie, each gets **2**

## Automatic Gmail report

After every **legal counted** match, **both** teams’ agents send a summary **themselves**. One side sending is not enough.

**Only destination for agent reports:**

`rmisegal+uoh26finalgame@gmail.com`

This is a public, quota-managed API. A bug loop can flood Gmail and lock the account. Hence Gatekeeper (quota + token bucket + DOS lock). Honor HTTP 429 with backoff.

### Four JSON files (shared `game_uid` / `game_id`)

| Variable | Role | Filename pattern |
|---|---|---|
| `[declaration file]` | Pre-match constants: teams, members, repos, MCP URLs, hardware, LLM, token cap, start/end times. Signed. | `declaration_<game_id>.json` |
| `[config file]` | Agreed quantitative parameters for the mini-game, crypto-locked, identical | `config_<game_id>_g<NN>.json` |
| `[log file]` | Step-by-step Commit–Reveal, moves, hints, LLM fields, nonce, hash — for Replay | `log_<game_id>_g<NN>.json` |
| `[result file]` | Final report: scores per mini-game and series total. **This is the email attachment.** | `result_<game_id>.json` |

Mandatory fields include both teams’ GitHub links, per-mini-game `github_commit`, and total tokens consumed.

Plaintext body instead of attached JSON → report **rejected** → possible lost league points.

### Agreement rule

Both teams must agree the result. Each sends its own report. If one report is missing, **that team is not credited**, even if it won on the board. Missing agreement / conflicting reports can zero **both**.

## OAuth / Gmail setup (Appendix א)

1. Google Cloud project, enable Gmail API
2. OAuth consent screen (External or Internal); add students as Test Users while in Testing
3. Scope **only** `https://www.googleapis.com/auth/gmail.send`
4. Create Desktop Application OAuth client; download `credentials.json`; **gitignore it immediately**
5. First run: browser consent → `token.json` (short-lived Access + long-lived Refresh)

Never push secrets. If leaked in any commit, **rotate** credentials.

## GitHub submission (two repos)

Each team submits:

1. Cop agent repository
2. Thief agent repository

Each must be **public**, or **private and shared** with `rmisegal@gmail.com`.

**Cross-link:** cop README links to thief repo and vice versa.

Moodle submission contains **both** links. End-of-match JSON contains **four** links (A-cop, A-thief, B-cop, B-thief).

### Each repo must contain at least

- `README.md` — academic report (see below)
- `config/`
- PRD markdown files used to build the code
- `PLAN`
- TODO files

Development on feature branches; merge when stable. Freeze submission with an **annotated tag**:

```
git tag -a v1.0-submission -m "Final submission: Police-Thief P2P, group N"
git push origin v1.0-submission
```

### Academic README (required in BOTH repos)

1. Chosen **Dec-POMDP** model (states, observations, uncertainty)
2. FastMCP orchestration dilemmas (turns, network faults, Gatekeeper, Orchestrator)
3. Strategies implemented (heuristics / custom / optional Q-learning)
4. **Learning curves** if RL was used
5. **Screenshots** — Live GUI belief map + Replay **Verified OK**
6. Link to the **other** repo of the same team

No secrets in the repo. Root `.gitignore` must exclude `credentials.json`, `token.json`, and any other keys.

## Moodle (every teammate)

- Part of the assignment is knowing how to **specify PRDs** for an AI coding agent. Attach the markdown PRD folder. Root README must be readable. Whole project is checked against the course intro “Recommendations for writing and submitting software with AI agents”.
- Submit software via GitHub, shared with the lecturer.
- **Each group member** submits the assignment on Moodle separately.
- Unique **8-character** group id, no spaces.
- Moodle provides a **Word template** for the PDF. Fill fields only; do not move them; export PDF; submit.
- Self-score **code quality only**, not league outcome.

## Example repo (study only)

https://github.com/rmisegal/Game-P2P-Cop-Chase

```
uv sync
uv run python -m police_thief peer --role police
uv run python -m police_thief peer --role thief
uv run python -m police_thief replay --log logs/police_match.json
```

Do not treat this as the submission skeleton. Your solution is judged against the **full** spec. Where the example disagrees with the book, the book + parameter table win.
