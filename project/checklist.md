# Checklists

Software-quality extras (150 lines, uv, Ruff, 85% coverage, docs-first) are in
[software-quality-guidelines.md](software-quality-guidelines.md), not duplicated here.

## Before calling a layer “done”

See `development-plan.md` milestones for stages 1–7.

## Final pre-submission (Chapter 11)

- [ ] Base engine runs a full race without crashing; scoring rules enforced
- [ ] FastMCP over a **public URL**, not only localhost
- [ ] Commit–Reveal active; audit finishes with no tamper
- [ ] Scent map and belief map are computed and **actually change decisions**
- [ ] Live GUI + Replay App with **Verified OK**
- [ ] Gmail JSON report from **both** sides after a match; secrets not in git
- [ ] Two GitHub repos, annotated tag `v1.0-submission`, academic README in both
- [ ] At least **2** counted matches vs **different** teams (max 10; one counted per opponent)

## GitHub / Moodle packing list

- [ ] Cop repo accessible to lecturer (`rmisegal@gmail.com` if private)
- [ ] Thief repo accessible the same way
- [ ] Cross-link in each README
- [ ] Both links on Moodle; four links in match JSON when playing others
- [ ] Tag `v1.0-submission` pushed
- [ ] README: Dec-POMDP, FastMCP dilemmas, strategies, RL curves if any, screenshots, sibling-repo link
- [ ] `config/`, PRDs, PLAN, TODOs in each repo
- [ ] Belief-map screenshot
- [ ] Replay Verified OK screenshot
- [ ] `.gitignore` blocks `credentials.json`, `token.json`
- [ ] Each teammate submitted on Moodle
- [ ] 8-character group id, no spaces
- [ ] Official Word template → PDF, fields not moved
- [ ] Self-grade is code quality, not league score

## Binding “don’t ship this” list

- [ ] No shared memory between cop and thief
- [ ] No bird’s-eye live GUI
- [ ] No diagonal moves
- [ ] No numeric location protocol on the wire
- [ ] No unsigned / plaintext result email
- [ ] No secrets in git history
- [ ] No lying on capture claims, barrier locations, or counted-game declarations
