# Mandatory parameters

This is the **only source of numeric truth** (book Appendix ו).

Status meanings:

- **Minimum** — may negotiate **stricter** (usually larger). Never go below the example. If not negotiated, this example is the default.
- **Fixed** — cannot change. Deviation disqualifies the team.
- **Negotiation** — any mutually agreed value. If not negotiated, the example is the default.

## Board, axes, start positions

| # | Name | Meaning | Example | Status |
|---|---|---|---|---|
| 1 | `[board size]` | Side of the square grid | **7×7** | Minimum |
| 2 | `[number of agents]` | Players in the race | **2** | Fixed |
| 3 | `[axis origin]` | Corner of cell `(0,0)` | top-left | Negotiation |
| 4 | `[axis start index]` | First index on each axis | **0** | Negotiation |
| 5 | `[thief start]` | Thief opening cell | center `(3,3)` | Negotiation |
| 6 | `[cop start]` | Cop opening cell | corner `(0,0)` | Negotiation |

## Arena and verbal hints

| # | Name | Meaning | Example | Status |
|---|---|---|---|---|
| 1 | `[game arena]` | Real-world area that feeds landmark names into hints. Empty `""` = generic landmarks | `"New York"` | Negotiation |
| 2 | `[hint word limit]` | Max words per hint (template and LLM) | **15** | Negotiation |

## Movement and barriers

| # | Name | Meaning | Example | Status |
|---|---|---|---|---|
| 1 | `[move set]` | One orthogonal step or stay; no diagonals | **4 + stay** | Fixed |
| 2 | `[barrier quota]` | Max barriers the cop may place | **14** | Minimum |
| 3 | `[move cap]` | Max moves in a mini-game | **35** | Minimum |
| 4 | `[survival threshold]` | Steps the thief must last to win by survival | **35** | Minimum |

## Dynamic pheromones (fixed)

| # | Name | Meaning | Example | Status |
|---|---|---|---|---|
| 1 | `[scent peak]` | Pheromone at the emitting cell | **0.9** | Fixed |
| 2 | `[scent decay]` | Decay fraction per full turn | **0.10** | Fixed |
| 3 | `[scent field size]` | Emission window around the agent | **5×5** | Fixed |

Formula:

```
τ_ij(t+1) = max(0, (1 − ρ) · τ_ij(t) + Δτ_ij)
ρ = 0.10
Δτ at center = 0.9
```

## Scoring (fixed)

| # | Name | Meaning | Value | Status |
|---|---|---|---|---|
| 1 | `[capture score – cop]` | Cop on successful capture | **20** | Fixed |
| 2 | `[capture score – thief]` | Thief on being captured | **5** | Fixed |
| 3 | `[survival score – cop]` | Cop if thief survives | **5** | Fixed |
| 4 | `[survival score – thief]` | Thief on successful survival | **10** | Fixed |
| 5 | `[tie score]` | Each side if the series vs that opponent sums to a tie | **2** | Fixed |
| — | technical loss | Crash / timeout / forgery | **0 / 0** | Fixed |

## Network and league

| # | Name | Meaning | Example | Status |
|---|---|---|---|---|
| 1 | `[mini-games per series]` | Mini-games vs one opponent | **6** | Fixed |
| 2 | `[diversity reward]` | Points for beating a **new** opponent | **10** | Fixed |
| 3 | `[min matches to pass]` | Counted matches vs **different** teams required to pass | **2** | Fixed |
| 4 | `[token budget per series]` | LLM tokens a team may spend; actual use is emailed | **~200000** | Negotiation |
| 5 | `[max matches per team]` | Max counted league matches | **10** | Fixed |

## Rate limiter / Gatekeeper / timeouts

| # | Name | Meaning | Example | Status |
|---|---|---|---|---|
| 1 | `[requests per minute]` | Max outgoing API requests | **30** | Minimum |
| 2 | `[concurrent requests]` | Max parallel requests | **2** | Minimum |
| 3 | `[backoff after error]` | Wait before retry | **5 sec** | Minimum |
| 4 | `[retries]` | Attempts before failure | **3** | Minimum |
| 5 | `[queue depth]` | Request queue under load | **100** | Minimum |
| 6 | `[response timeout]` | Per network request | **30 sec** | Negotiation |
| 7 | `[watchdog threshold]` | Freeze time until Watchdog acts | **60 sec** | Negotiation |

## Shared `config/game.json` (book default)

Field names are **fixed and mandatory**. Values may change only as allowed above.

```json
{
  "schema_version": "1.2",
  "agreed_between": ["group-a", "group-b"],
  "board_and_agents": {
    "grid_size": 7,
    "num_agents": 2,
    "thief_start": [3, 3],
    "cop_start": [0, 0],
    "axis_origin_corner": "top-left",
    "axis_start_index": 0
  },
  "world": {
    "map_area": "New York",
    "hint_max_words": 15
  },
  "movement_and_barriers": {
    "move_set": ["N", "S", "E", "W", "STAY"],
    "max_barriers": 14,
    "max_moves": 35,
    "survival_threshold": 35
  },
  "scoring": {
    "capture_cop": 20,
    "capture_thief": 5,
    "survival_cop": 5,
    "survival_thief": 10,
    "tie_score": 2,
    "technical_loss": 0
  },
  "pheromones": {
    "pheromone_center_intensity": 0.9,
    "pheromone_decay": 0.10,
    "pheromone_grid_size": 5
  },
  "network_and_league": {
    "response_timeout_sec": 30,
    "watchdog_timeout_sec": 60,
    "num_games": 1,
    "diversity_reward": 10,
    "min_games_to_pass": 2,
    "max_games_per_team": 10,
    "token_budget_per_series": 200000
  },
  "rate_limiter_gatekeeper": {
    "requests_per_minute": 30,
    "concurrent_requests": 2,
    "retry_backoff_sec": 5,
    "max_retries": 3,
    "queue_depth": 100
  }
}
```

Note: `num_games` in the sample is `1` (a single demo mini-game). A full league series requires **6** mini-games (`[mini-games per series]`).

When `game.json` exists, its values **overlay** the same keys in private TOML. Private TOML cannot weaken a signed condition.

## Extra binding rules for parameters

1. Every team must define all of the above in config, keep them identical between the two sides, and lock them cryptographically.
2. Settings may change **between matches**, if the opponent agrees.
3. Give each match config a **distinct filename** so it can be reconstructed.
4. Attach every match config to the GitHub repo.
5. Code may change between matches; each match email must include the **Git commit** used.
