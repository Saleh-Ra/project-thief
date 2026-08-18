# Strategy, scent, and language

## Why a separate strategy module

The runtime already handles messages, signature locking, and turns. That is not intelligence.

The **brain** must be a separate module, plugged into `PeerRuntime` **after** incoming-hint decode and **before** outgoing Commit.

Inside that window:

1. Update belief (Bayes)
2. Choose a **legal** physical move (and for the cop, maybe a barrier)
3. Attach bluff text

Never let the LLM do step 2 by default. LLMs hallucinate coordinates, directions, and distances.

In the reference code, private TOML `[strategy]` points at your class:

```
thief_class  = "package.module:Class"
police_class = "package.module:Class"
```

Your class inherits `BrainBase` / `ThiefBrain` and overrides `_pick_move`. Cop also overrides `_decide_move` (barrier choice). Empty section → shipped heuristic runs. **This is where the grade for “smart agent” lives.**

## Three equal movement tracks

The course did **not** teach RL. A strong agent can be built with heuristics only.

| Track | What it is | Notes |
|---|---|---|
| 1. Pure heuristics | Bayes belief + Manhattan | Default in the reference implementation. Simple, debuggable, often competitive |
| 2. Your algorithm | Belief + scent + barriers + lookahead (minimax / expectimax, …) | Still deterministic Python. No training |
| 3. Optional RL | Q-learning / Bellman on the finite (but huge) grid | Optional extra. Multi-agent RL if you go there, because the opponent learns too |

All three: **spatial decision is algorithmic**. LLM is the verbal layer.

### Default heuristic

Cop minimizes Manhattan to `arg max b(s)`. Thief maximizes it.

If two moves tie on D, a Q-value (if you have one) can break the tie.

Epsilon-greedy is suggested for RL to avoid loops.

Bellman (only if you choose RL):

```
Q(s,a) ← Q(s,a) + α [ r + γ max_a' Q(s',a') − Q(s,a) ]
```

If you train RL, the academic README must include **learning curves**.

## Belief map

Same size as the board. Each cell is P(opponent is here | evidence).

Evidence:

- Opponent scent (cannot lie)
- Opponent hint (can lie) with a reliability coefficient

Barriers get belief 0 (impassable). The peak `arg max b(s)` is the target, **not** the true opponent.

If a new hint contradicts the old one, mass can split into two modes; the cop must choose which peak to hunt first.

## Using scent tactically

Scent is a short film of recent movement, not a snapshot.

Worked lie-detection example from the book:

- Fresh scent τ ≈ 0.81 in the south-east, 0.00 in the north
- Hint: “I moved north”
- If that were true, north should show about `(1-ρ)*0.9 ≈ 0.81`
- Conclusion: lie. Lower language trust, chase the scent mass

The same procedure is available to the thief watching the cop.

## LLM: verbal game only

The strategy module may call MCP tools to gather stats/scent, build a rich prompt, and ask the LLM to:

- write a calculated bluff
- classify whether the opponent is bluffing
- profile the opponent’s language

Four providers (private TOML `[trash_talk] provider`):

| Mode | Where it runs | Token cost | Need |
|---|---|---|---|
| `template` | In-process canned sentences | **0** — **default, recommended** | Nothing |
| `ollama` | Local `localhost:11434` | 0 API tokens | Install Ollama + pull a model |
| `claude_api` | Small cloud model (e.g. Haiku) | Counts against ~200k series budget | Anthropic API key (paid) |
| `claude_cli` | `claude -p` via Claude Code CLI | Highest | Claude CLI subscription |

`every_n_steps` can call the model only every N turns.

A team can play the entire 6-game series at **zero tokens** (template or Ollama) and compete purely on movement quality.

Hint length is capped by `[hint word limit]` (default 15), injected into the system prompt for LLM modes.

## Exception

Both teams may **pre-agree in writing** to let an LLM propose the move. Still:

- local algorithm **must** reject illegal moves
- spatial hallucination risk stays on the team that chose this
- book default remains algorithmic

## Reference-repo layout (for study)

Layers described in Appendix ד:

- Interface: CLI / Tkinter GUI + Replay
- `SimulationSdk` — business entry
- `PeerRuntime` — one peer: negotiate → turn loop → audit
- `domain` — board, scent, belief, state, rules, crypto, negotiation, protocol, brain
- `infra` — LLM providers, MCP traffic, email sender
- `shared` — config manager, rate limiter, system info, version

Python files kept short (~150 lines). Tests with pytest. Config fully external.

Student extension points: `[strategy]` and `[trash_talk]`. The move is **always** computed in Python in the intended design.
