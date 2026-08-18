# What this project is

## Course and book

- **Course:** Orchestration of AI Agents (אורקסטרציה של סוכני AI)
- **Department:** Computer Science, University of Haifa
- **Instructor:** Dr. Yoram Reuven Segal
- **Book:** *Distributed Cops-and-Robbers over a Peer-to-Peer Network*, version **3.0.0**
- **Example-code version:** 3.0.0 (learning only, not a submission skeleton)

This is the **final project** of the course. It is framed as a full-semester
**systems-development** task, not a classroom coding exercise.

## The idea in one paragraph

Two **symmetric autonomous entities** — a cop and a thief — chase each other
on a discrete board. There is **no central game server** and **no judge**.
Neither agent sees the true world state. Each agent builds a belief about the
opponent from a decaying **scent map** plus a **verbal hint that may be a lie**.
They talk over a **peer-to-peer** network where every agent is both MCP server
and MCP client (FastMCP). Honesty is enforced by **Commit–Reveal over SHA-256**,
not by trust. The finished system must survive a **live academic league** against
other teams on the public internet, then **email a signed JSON report** to the
lecturer automatically.

## Formal model

The match is a **Dec-POMDP** (Decentralized Partially Observable Markov Decision Process):

```
⟨ n, S, {Ai}, P, R, {Ωi}, O, γ ⟩
```

| Symbol | Meaning here |
|---|---|
| `n` | 2 agents (cop, thief) |
| `S` | Full world: both positions, static barriers, dynamic scent field |
| `{Ai}` | Physical moves, barrier placement (cop), verbal hints (may be false) |
| `P` | Transition function — encoded in the shared signed `config/game.json` |
| `R` | Reward from the scoring table |
| `{Ωi}, O` | What each agent actually sees: opponent scent + verbal hint, never the true position |
| `γ` | Discount factor — high γ encourages long-horizon tactics (barrier traps) |

There is **no central observer**. The true state `S` is never shown to either agent.

## What this is *not*

- Not prompt chaining. Prompt chaining is a one-way pipe. This project is
  **multi-agent orchestration**: shared context, state, and parallel agents.
- Not a single-agent pathfinding homework.
- Not “use an LLM to pick the next cell”. Spatial decisions stay in Python.
- Not a lab demo on localhost only. The league is **public-network**.

## How success is measured

Four metrics, all required:

1. **Coordination** — turn protocol, P2P over FastMCP, no judge
2. **Adaptation** — both sides build a belief map from scent + (possibly false) hints
3. **Integrity** — Commit–Reveal + SHA-256 + full log audit
4. **Architecture** — Orchestrator, Gatekeeper, Watchdog, layered build

The Moodle grade also follows the course intro file
“Recommendations for writing and submitting software with AI agents”.

## Hard principle from the book

**Nothing is mandatory unless the book says it is a binding rule.**
Figures, code sketches, and scenarios are illustrations unless marked as law.

**The only source of numeric truth is the mandatory parameter table**
(`parameters.md`). Those values are a **minimum**: teams may raise them by
agreement, never lower them. Values marked **fixed** cannot change.

If two places in the book contradict each other, you may pick one, but you
must document the contradiction, the choice, and why, in the academic report.
The parameter table still wins for numbers.

## Reference implementation

https://github.com/rmisegal/Game-P2P-Cop-Chase

Use it to **learn** the pipeline. Do **not** start the graded project from it.
It is a reduced demo. The book and the parameter table override it wherever
they disagree.
