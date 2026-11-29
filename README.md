# The Tidewatch Light: an AI Game Master

A text adventure where you type anything you like. A small local model (`qwen3:4b`) reads your words and tells
the story. **Ordinary code decides what actually happens**, so the rules hold whatever you or the model say.

**Demo video (3 min):** [Watch Demo on Google Drive](https://drive.google.com/drive/folders/14iuoxgxjdySuPreSEjjV2dB0Jn7GuvL3?usp=sharing)

![Play screen with the debug panel](docs/screenshots/02-play-and-debug.png)

## Setup (5 commands or fewer)

You need Python 3.10+ and, for the real model, [Ollama](https://ollama.com).

```bash
ollama pull qwen3:4b          # 1. about 2.5 GB, once
cd ai-game-master-code         # 2.
make run                      # 3. creates .venv, installs, serves http://localhost:8000/
make test                     # 4. unit tests, no model needed
make eval                     # 5. writes eval_results.json
```

- **No `make` (Windows):** use `python tasks.py run`, `test` or `eval`.
- **No model:** `make mock` (or `python tasks.py mock`, or set `MOCK_LLM=1`) runs everything with a rule-based
  parser and template narration.
- **Docker:** `docker compose up --build` (see _Known limitations_).

All settings are in [.env.example](.env.example).

## Architecture

```
                 model call 1          code           code (RULES.md)        model call 2        code
 player text ──► PARSER ──────────► SCHEMA CHECK ──► RESOLVER ──► RULE ENGINE ──► NARRATOR ──► TRUTH GUARD ──► reply
                 (compact scene)    + GROUNDING      names → IDs   validate,       or SHOPKEEPER   falls back to
                                    retry/fallback   ambiguous?    apply on a      (sees only      template text
                                                     ask player    COPY of state   validated facts)
                                                                        │
                                   invariant check ◄────────────────────┘ ──► SQLite (one atomic write) + JSONL log
```

| Module | Job |
|---|---|
| [app/engine.py](app/engine.py) | Rule engine. The only code that changes state |
| [app/invariants.py](app/invariants.py) | Independent rule check after every turn, also used by the eval |
| [app/parser.py](app/parser.py) | Model parser, schema repair, retry, rule-based parser (mock and fallback) |
| [app/grounding.py](app/grounding.py) | Vetoes model actions nothing in the player's words supports |
| [app/resolver.py](app/resolver.py) | Words to world IDs, ambiguity and pronouns |
| [app/narrator.py](app/narrator.py), [app/guard.py](app/guard.py) | Narration, shopkeeper, truthfulness checks |
| [app/game.py](app/game.py) | Turn pipeline, atomic commit, time budget |
| [app/main.py](app/main.py) | HTTP API |
| [static/](static/) | Web UI (plain HTML, CSS and JavaScript, no build step) |

The world is data: [world.yaml](world.yaml) (rooms, items, shop, win) and [mechanics.yaml](mechanics.yaml)
(the prose rules of [RULES.md](RULES.md) as data). Full detail is in [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md);
reasoning is in [DECISIONS.md](DECISIONS.md).

> **About the world used here.** This build ships with a world, rules and sample sessions written for this
> project, because no candidate starter kit was available while building it. To use a kit, follow
> [docs/DOCUMENTATION.md §7](docs/DOCUMENTATION.md#7-swapping-in-your-starter-kit). Every number below was
> measured on the bundled world.

## Screenshots

| The real model, with the debug panel | Victory |
|---|---|
| ![Real model debug panel](docs/screenshots/06-real-model-debug.png) | ![Victory screen](docs/screenshots/05-victory.png) |

More in [docs/screenshots/](docs/screenshots/): first load, shopkeeper, error with retry.

## Eval results

`qwen3:4b`, Windows 11 laptop, 16 GB RAM, **NVIDIA RTX 4070 Laptop GPU** (not a CPU-only 8 GB machine).
Full per-turn data is in [eval_results.json](eval_results.json).

| Metric | Target | Measured |
|---|---|---|
| Rule violations (all sessions) | 0 | **0** |
| Action accuracy, 62 sample turns | ≥ 90% | **100%** |
| State match, 62 sample turns | | **100%** |
| Walkthrough reaches `won` | every run | **yes** (5 of 5 consecutive full runs after the prompt fix) |
| My adversarial set, 27 turns | | 96.3% actions, 100% state |
| Latency p50 / p90 | < 30 s | **1.57 s / 2.24 s** |
| 60-turn session, first 10 vs last 10 | about equal | 1.50 s vs 1.12 s |
| Parser prompt size over 60 turns | flat | 2450 → 2473 characters (max 2527) |

**How much to trust the 100%.** I wrote the sample sessions, and I tuned the prompt and rules against them and
against the adversarial set. Treat both scores as regression checks. Expect lower accuracy on unseen players.
Expected states are derived by running my hand-labelled actions through the engine, so state match measures
understanding; engine correctness is covered by the unit tests. The late-session average is lower because the
last 10 turns of that script need fewer model calls, so it shows no slowdown but is not a like-for-like speed
comparison.

In that run, 109 turns were parsed by the model, 60 by the fast path, 1 from a clarification answer and 1 by the
grounding fallback. The narration came from the model on 151 turns and fell back to template text on 3 because
the guard rejected it (all 3 were empty or non-narration replies).

## Failure types found, and what changed

| # | Failure | How often | Fix |
|---|---|---|---|
| 1 | `/no_think` did not stop thinking: the reply `content` was empty | the first direct probe; no later run used `/no_think` alone | send `reasoning_effort: "none"` |
| 2 | With thinking off, the narrator wrote its reasoning into the reply | 152 of ~155 narrator calls; **109 passed the first guard** | JSON mode on every call, reasoning pattern in the guard |
| 3 | Parser copied a prompt example (`grab the coil of rope` → `move north`). Two early copies cascaded: end-to-end accuracy 66.1%, walkthrough lost | 2 of 61 isolated turns | stop appending `/no_think` (96.7% → 100% on the parser benchmark) |
| 4 | Gibberish and `w` became `move north`, a legal action the engine would run | 2 of 27 extra turns (benchmark, fast path off) | grounding veto |
| 5 | Narration said "your sea biscuit" while it lay on the floor | seen once in review | possession check |
| 6 | Shopkeeper said "I don't buy things from customers" | seen once in review | clearer prompt context, guard check |
| 7 | Shopkeeper replied with raw stock JSON | occasional | prompt wording; guard falls back to template |
| 8 | Truncated JSON threw away good prose | occasional | salvage the complete string |
| 9 | Guard false alarm: "remains unlit" not seen as a failure | occasional | wider negation list |
| 10 | Rule parser (mock): filler words ("now", "could you", "northern door") | 8 of 27 extra turns, 70.4% | prefix and suffix cleanup, now 100% |

Prompt experiments on the isolated parser benchmark (`python eval/parser_bench.py`), samples / extra:

| Variant | Score |
|---|---|
| Inline examples + `/no_think` (first design) | 96.7% / 96.3% |
| Examples as chat turns | 11.5% / 22.2% |
| Reworded inline examples | 88.5% / 74.1% |
| No examples + JSON schema | 85.2% / 74.1% |
| Examples + JSON schema | 86.9% / 81.5% |
| Inline examples, no `/no_think` | 100% / 88.9% |
| **Same, plus grounding veto (shipped)** | **100% / 96.3%** |

The first two rows were measured before I added a "(shop)" label to the shop's exit. The later rows include it;
with the label, the original design scored 96.7% / 88.9%. The one remaining miss: "I now have the iron key in my inventory" shows the inventory.
It is harmless, but I expected no action.

## Known limitations

- **A clause can be dropped silently.** In "pick up the spyglass and swim to the moon", the model returned only
  the take, so the player isn't told the second part was ignored.
- **The guard is a filter, not a proof.** It checks items, possession, take and buy claims, win, death and unlock
  claims, numbers, hidden failures and shop promises. It does not catch invented scenery or lore (seen: an "iron
  gate" where there is a door, and "old forest spirits" from the shopkeeper). Set `LLM_NARRATION=0` for fully
  deterministic narration.
- Negated or subtle false sentences can get past pattern checks, and rare true sentences get rejected.
- Mock mode understands common phrasing only.
- The grounding word lists are English.
- Fast-path commands (`n`, `look`, `inventory`) skip the parser call; `look` and `inventory` need no model at all,
  so they still answer when the model server is down.
- One server process only (per-session locks live in memory). No accounts: anyone who knows a `session_id` can
  play it.
- **Not verified:** the Docker build and `make` itself (neither was installed here; `tasks.py`, which the Makefile
  calls, was tested from a fresh extract), CPU-only 8 GB hardware, macOS, Linux and Firefox. The UI was tested in
  Edge (Chromium) at 1280×800.
