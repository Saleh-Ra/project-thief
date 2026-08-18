# Software quality & submission guidelines (V3)

Source: *Guidelines for Writing Professional Software at the Highest Level of Excellence*,
Dr. Yoram Segal, version **3.00**, 2026-03-26.

This file is **additive**. Game physics, league, crypto, two-repo submission, and
Gmail reporting stay in `rules.md`, `parameters.md`, `league-and-submission.md`.
Those are not repeated here.

**Working agreement (locked):** the two PDFs are treated as compatible, not in
conflict. The **game book is the actual project** and wins on gameplay, league,
and architecture. This quality PDF is the coding/submission bar. **150 code
lines per file is a hard cap** (blanks and comments do not count).

Chapter 19 of this PDF says: **not every section is fully mandatory**, but the more
criteria you meet, the higher the quality grade. Checking may itself use AI agents.
The **quick-card rules** in §19.1 (SDK, 150 lines, Ruff=0, coverage ≥85%, uv, no
secrets, TDD, Gatekeeper, no hardcoded config) are the ones that will actually be
enforced in review.

---

## Already covered in the game spec — do not re-read as new law

These appear in both PDFs. Follow the game-spec versions we already wrote:

- README exists; academic sections; screenshots of live GUI + Replay
- `PRD` / `PLAN` / `TODO` in the repo; per-layer PRDs
- Two GitHub repos, feature branches, annotated submission tag
- External config; never commit secrets (`credentials.json`, `token.json`)
- API Gatekeeper + rate limits for reporting
- Short Python files (~150 lines) as the example-repo style
- Orchestrator / SDK-style single entry (example repo: `SimulationSdk`)
- Token accounting in the match JSON
- Cop and thief as separate processes (this is **stricter** than generic multiprocessing)

---

## Conflicts and tensions with the first PDF

Resolve them this way unless the lecturer says otherwise.

### 1. File length: “about 150” vs hard cap 150

- **Game book (Appendix ד):** example repo files are “up to about 150 lines”.
- **This PDF:** **maximum 150 lines of code** per file. Blank lines and comments
  **do not count**. Never squeeze code to fit; **split** the file.

**We follow this PDF:** hard cap 150 code lines. Split by extracting helpers,
mixins, 50/50 read/write, `constants.py`, or model files. **Test files count too.**

### 2. `uv run python -m` vs “no `python -m`”

- **Game book example:** `uv run python -m police_thief peer --role police`
- **This PDF:** do not use `pip`, `pip install`, `python -m`, `venv`, or
  `virtualenv` in code, scripts, CI, **or documentation**. Everything through `uv`.

**We follow this PDF for our repos:** define console scripts in `pyproject.toml`
and document `uv run <entry> ...`, not `python -m`. The example repo’s command
is for studying their code, not our submission docs.

### 3. Rate-limit numbers

| Field | Game constitution (`parameters.md`) | Guidelines example |
|---|---|---|
| requests/minute | 30 (minimum) | 30 |
| concurrent | **2** (minimum) | **5** |
| retry wait | **5 s** (minimum) | **30 s** |
| max retries | 3 (minimum) | 3 |
| extra | `queue_depth` 100 | `requests_per_hour` 500 |

For **match / league Gatekeeper values**, `parameters.md` wins (never go below
those minima; concurrent 2 is already the floor). You may add extra fields
(`requests_per_hour`) in `rate_limits.json` without weakening the game minima.

### 4. Overflow: block vs queue

- **Game book:** token bucket **blocks** when empty; DOS detector can **LOCK**.
- **This PDF:** when the rate limit is hit, **queue** the request (FIFO), do not
  reject or crash; backpressure when the queue is full; drain when the window resets.

**Reconcile:** normal overflow → **queue** (game already has `queue_depth` 100).
Anomaly / infinite loop → **DOS lock** (game rule). Do not crash.

### 5. README: user manual vs academic report

Not a contradiction. **Both** go in the same `README.md`:

- Game book: Dec-POMDP, FastMCP dilemmas, strategy, RL curves, sibling-repo link,
  belief-map + Verified OK screenshots
- This PDF: install, run, CLI/GUI flags, config guide, contribution, license, credits

### 6. Config filenames

- **Game book:** signed `config/game.json` + private `config/game.toml`
- **This PDF:** `setup.json`, `rate_limits.json`, `logging_config.json`, `.env`

Keep the game files. Add the guidelines files beside them. Do not replace
`game.json` with a generic `setup.json`.

### 7. One project tree vs two repos

Guidelines describe one `project-root/`. The game book **requires two repos**.
Each of cop and thief is its own package that follows this tree.

### 8. “Not every section is mandatory” vs game iron rules

Guidelines Chapter 19 is about **software-quality excellence**. It does **not**
relax capture rules, Commit–Reveal, isolation, or league reporting. Game
`rules.md` still binds.

---

## New rules (not already in our other files)

### A. Docs-first workflow (mandatory process)

Do this **before the first line of product code**:

1. Write `docs/PRD.md` and get it accepted
2. Write `docs/PLAN.md` (architecture)
3. Write `docs/TODO.md` (tasks)
4. Write a **dedicated PRD per major algorithm/mechanism**
5. Only then start coding
6. Update `TODO.md` as you go
7. Save results, visualizations, and keep `README.md` current

Put PRD/PLAN/TODO under **`docs/`**, not the repo root (game book asked for
those files; this PDF fixes the location).

### B. `docs/PRD.md` must contain

- Project context, user problem, audience
- Measurable goals, KPIs, acceptance criteria
- Functional and non-functional requirements, user stories
- Assumptions, dependencies, out-of-scope
- Timeline and milestones

### C. `docs/PLAN.md` must contain

- C4 diagrams (Context, Container, Component, Code)
- UML for complex flows; deployment diagram
- ADRs (decision, rationale, trade-offs, alternatives)
- API / interface docs, data schemas, contracts

### D. `docs/TODO.md` must contain

- Tasks with priority and status (not started / in progress / done)
- Phases and milestones
- Owner per task
- Definition of done per task

### E. Per-mechanism PRDs

One extra file per non-trivial engine, for example:

- `docs/PRD_scent.md`
- `docs/PRD_commit_reveal.md`
- `docs/PRD_belief.md`
- `docs/PRD_gatekeeper.md`

Each includes theory, I/O, metrics, constraints, alternatives considered,
success criteria, and specific test scenarios.

### F. Prompt book

Keep a **prompt-engineering log**: significant prompts, context, sample outputs,
iterations, lessons. Required on the final quality checklist.

### G. Required tree (each repo)

```
<repo>/
  src/<package>/
    __init__.py          # export public API via __all__, set __version__
    sdk/sdk.py           # ONLY entry for business logic
    services/            # domain, orchestrators
    shared/
      gatekeeper.py
      config.py
      version.py         # start at 1.00
    constants.py
  tests/
    unit/                # mirrors src/
    integration/
    conftest.py
  docs/
    PRD.md
    PLAN.md
    TODO.md
    PRD_<mechanism>.md
  config/
    game.json            # game constitution (first PDF)
    game.toml            # private peer (first PDF)
    setup.json           # versioned app config
    rate_limits.json     # versioned
    logging_config.json
  data/
  results/
  assets/
  notebooks/             # analysis
  README.md
  pyproject.toml         # ONLY dependency source — no requirements.txt
  uv.lock                # committed
  .env-example           # dummy secrets, committed
  .gitignore             # .env, *.pem, *.key, credentials.json, token.json
```

Every package folder needs `__init__.py`. Imports and file I/O are **relative
to the package**, never absolute machine paths.

### H. 150-line split strategies

When a file would exceed 150 **code** lines:

- extract helpers
- extract a mixin (one concern per mixin; mixins must not override each other;
  each mixin independently testable)
- split 50/50 (e.g. read vs write)
- extract constants / models

### I. Code comments

- Comments explain **why**, not what
- Docstrings on **every** function, class, and module
- Descriptive names; short single-responsibility functions; DRY
- Update comments when code changes

### J. SDK layer (enforced)

- Every business function is reachable **only** through an SDK class
- GUI, CLI, and controllers contain **no** business logic — they delegate
- An external consumer can `import` the SDK and run the system without touching internals

### K. OOP / DRY (enforced)

- Same function body in 2+ files → shared module
- Same try/except in 3+ files → wrapper
- Same method on 3+ classes → base class or mixin
- Copied logic with small variations → Template Method

### L. API Gatekeeper (broader than Gmail)

**All** external API calls (Gmail, cloud LLM, anything else) go through one
gatekeeper. No direct bypass.

Must: check limits first, **queue** overflow, retry transients, **log every call**,
`get_queue_status()`. Limits live only in config, never in source.

Example schema (add fields; do not undercut `parameters.md` minima):

```json
{
  "rate_limits": {
    "version": "1.00",
    "services": {
      "default": {
        "requests_per_minute": 30,
        "requests_per_hour": 500,
        "concurrent_max": 2,
        "retry_after_seconds": 5,
        "max_retries": 3
      }
    }
  }
}
```

(`concurrent_max` 2 and `retry_after_seconds` 5 are the game minima. 30s / 5
from the guidelines example would also be legal because they are stricter.)

### M. TDD and tests (enforced)

- Red → Green → Refactor
- Every module has a matching test file; every public function has ≥1 test
- Happy path **and** error path
- Tests written before or with the code, not after
- Shared fixtures in `conftest.py`
- **Mock** DB / files / APIs — **no tests that need live external services**
- Test files also ≤150 code lines
- Coverage **≥ 85%**; suite **fails** below that

`pyproject.toml`:

```toml
[tool.coverage.run]
source = ["src"]
omit = ["src/main.py", "*/tests/*", "src/**/gui/*"]

[tool.coverage.report]
fail_under = 85
```

Need statement coverage, branch coverage, and path coverage on critical paths.
Document expected results; keep automated pass/fail reports and logs of runs.
Identify edge cases in writing (input + expected reaction); defensive checks;
clear errors; logs; graceful degradation.

### N. Ruff — zero violations (enforced)

`ruff check` must be clean.

```toml
[tool.ruff]
line-length = 100
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "C4", "SIM"]
ignore = ["E501"]
```

### O. No magic numbers in source (enforced)

Configurable values come from config files. Allowed in code: physical/math
constants, parameter defaults, `constants.py`, Enums.

Wrong: `"https://api.example.com"`, `rate_limit = 10`, `timeout=60`,
`api_key = "abc123"`.  
Right: `cfg.get(...)` or `os.environ.get("API_KEY")`.

### P. Secrets extras (beyond game `.gitignore`)

- Committed `.env-example` with **dummy** values
- Ignore `.env`, `*.pem`, `*.key`, `credentials.json`
- Secrets only via environment variables
- Least privilege; rotate keys; monitor use
- If a secret ever lands in git history, rotate it (already in game spec)

### Q. Versioning

Start at **1.00** and bump on meaningful changes. Required locations:

| What | Where | Start |
|---|---|---|
| Code | `src/<pkg>/shared/version.py` | 1.00 |
| App config | `"version"` in JSON | 1.00 |
| Rate limits | `"rate_limits.version"` | 1.00 |

App must **validate config compatibility at startup**.

Git: meaningful commits, feature branches, PRs/reviews, tags (submission tag
already required by the game book).

### R. `uv` only (enforced)

| Task | Use | Never |
|---|---|---|
| Install | `uv sync` | `pip install` |
| Add dep | `uv add <pkg>` | `pip install <pkg>` |
| Run | `uv run ...` | `python script.py` |
| Tests | `uv run pytest tests/` | `python -m pytest` |
| Lock | `uv lock` | `pip freeze` |

`pyproject.toml` is the only dependency source. Commit `uv.lock`.

### S. Research / analysis (excellence — raises grade)

- Sensitivity analysis (OAT or variance-based), documented effect of each parameter
- Jupyter (or similar) results notebook; compare algorithms/configs; LaTeX math;
  academic citations
- Charts: bar, line, scatter, heatmap, box, waterfall — labeled, accessible colors,
  high resolution; store under `assets/` / `results/`
- If RL is used, learning curves are already required by the game README

### T. UI extras

Nielsen’s 10 heuristics. Screenshot **every** screen and state (game book already
requires belief map + Verified OK; this asks for the rest). Document typical
workflow, interaction/feedback, accessibility.

### U. Token cost write-up

Table of input tokens, output tokens, cost per million, total, per model.
Optimization: fewer tokens, batching, cheaper models. Forecast, live monitor,
budget alerts. Fits next to the game’s ~200k series budget and emailed token totals.

### V. Extensibility

Document extension points / plugin hooks (`beforeCreate`, `afterUpdate`,
middleware). Building-block style: each unit declares Input / Output / Setup,
single responsibility, injectable for tests.

### W. Parallelism (inside one agent only)

- CPU-bound → multiprocessing (separate memory)
- I/O-bound → multithreading
- Locks / `queue.Queue` / context managers; no deadlocks; clean shutdown

**Do not** use this as an excuse to share live state between cop and thief.
Game isolation still wins.

### X. Package metadata

`pyproject.toml` (preferred) with name, version, description, author, license,
pinned dependencies. `__init__.py` exports public API (`__all__`) and
`__version__`.

### Y. ISO/IEC 25010 quality attributes (excellence)

Functional suitability, performance, compatibility, usability, reliability,
security, maintainability, portability. Mention in PLAN/README that the design
targets these.

---

## Quick enforcement card (from the PDF)

| Rule | Threshold | How they check |
|---|---|---|
| SDK architecture | all logic through SDK | code review |
| OOP / no duplication | extract at 2+ copies | code review |
| API Gatekeeper | every external call | review + tests |
| Rate limits | from config only | config check |
| Overflow | queue, don’t crash | integration test |
| Versioning | starts 1.00 | version module |
| TDD | red–green–refactor | process |
| File size | ≤ 150 code lines | automated |
| Linter | 0 Ruff violations | `ruff check` |
| Coverage | ≥ 85% | `pytest --cov` |
| Hardcoded config | 0 in source | code review |
| Secrets | 0 + `.env-example` | scan |
| Package manager | everything via `uv` | automated |

---

## Quality checklist items that are *new* (game checklist stays in `checklist.md`)

- [ ] `docs/PRD.md`, `docs/PLAN.md`, `docs/TODO.md` accepted before coding
- [ ] Per-mechanism PRDs
- [ ] Prompt book
- [ ] README also has install / run / config / license / contribution
- [ ] `src/` package + `__init__.py` + relative imports
- [ ] SDK is the only business entry; GUI/CLI have no domain logic
- [ ] Files ≤ 150 code lines; Ruff clean; coverage ≥ 85% with `fail_under`
- [ ] TDD; mocks; no live-network unit tests
- [ ] `pyproject.toml` + `uv.lock`; no `requirements.txt`; no pip in docs
- [ ] `setup.json` / `rate_limits.json` / `logging_config.json` versioned at 1.00
- [ ] `.env-example` committed; `.env` ignored
- [ ] Results notebook + parameter study + token-cost table
- [ ] Screenshots of every UI state, not only heatmap / replay
