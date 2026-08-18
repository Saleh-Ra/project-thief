# Police–Thief P2P — Project Knowledge Base

This folder is the working brief for the University of Haifa final project
**Distributed Cops-and-Robbers over a Peer-to-Peer Network**
(course: Orchestration of AI Agents, Dr. Yoram Reuven Segal, book 3.0.0, 2026).

Source of truth for numbers: `parameters.md` (from Appendix ו of the book).
Source of truth for do / don't: `rules.md` (from Appendix ה).
Software-engineering bar (150-line files, uv, Ruff, 85% tests, docs-first):
[software-quality-guidelines.md](software-quality-guidelines.md)
(Guidelines V3; only **new** rules live there — duplicates are omitted).

**Working agreement:** the game book is the actual project. Quality V3 is the
coding bar. The two PDFs are treated as compatible. **150 code lines per file
is a hard cap.** If a quality extra ever fights a game rule, the game book wins.

This workspace is the **thief repo**. Shared engine code lives in `src/common/`
and will later be **copied** into a separate police repo. The two sides never
share a process, memory, or a live import.

## Read in this order

| File | What it contains |
|---|---|
| [overview.md](overview.md) | What the project is, why it exists, how you are graded |
| [gameplay.md](gameplay.md) | How a match is actually played, turn by turn |
| [parameters.md](parameters.md) | Every mandatory numeric value |
| [rules.md](rules.md) | Mandatory do / don't / recommendations, with sanctions |
| [architecture.md](architecture.md) | P2P, FastMCP, config files, isolation, crypto, orchestrator |
| [strategy.md](strategy.md) | Belief maps, scent, movement brains, LLM trash-talk |
| [ui-and-replay.md](ui-and-replay.md) | Live GUI, local truth, Replay Viewer |
| [league-and-submission.md](league-and-submission.md) | League, Gmail reports, two GitHub repos, Moodle |
| [what-we-must-build.md](what-we-must-build.md) | Concrete deliverables we have to implement |
| [development-plan.md](development-plan.md) | Seven-stage build order and milestones |
| [software-quality-guidelines.md](software-quality-guidelines.md) | Extra excellence rules from the submission-guidelines PDF |
| [checklist.md](checklist.md) | Pre-submission checklist |
| [reference.md](reference.md) | Emails, repo URL, JSON filenames, LLM modes |

## One-line summary

Build **two separate autonomous agents** (cop and thief) that play each other
over a **public P2P network** with **no central server and no judge**, using
FastMCP, scent + verbal hints under partial observability, SHA-256 Commit–Reveal,
a live GUI, a cryptographic replay viewer, and automatic signed Gmail reports.
