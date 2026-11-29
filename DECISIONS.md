# Key decisions

## 1. The model proposes, code decides
**Choice:** The model only turns text into actions and turns results into prose. A pure Python rule engine is the
only thing that changes state. It runs on a copy, and an independent invariant checker inspects the result before
it is saved.
**Alternatives:** Let the model return the new state; let the model call tools that mutate state.
**Why:** A 4B model cannot be trusted with rules. In testing the model misbehaved often (empty replies, leaked
reasoning, copied actions) and the eval still recorded 0 rule violations. The engine is testable without a model,
including a fuzz test of 18,000 random actions.

## 2. Two calls per turn, with no framework
**Choice:** Parser call, then one narration call. A turn with `talk` uses the shopkeeper prompt *instead of* the
narrator, so there are never more than two (a schema retry is the one exception). Direct `httpx` calls to the
OpenAI-compatible API.
**Alternatives:** One combined call; a third call for dialogue; LangChain or an agent loop.
**Why:** One call would have to narrate before knowing the rules' verdict, so it could claim success that never
happens. A framework adds nothing to two fixed calls and hides the exact request, which mattered when debugging
decisions 6 and 7.

## 3. The model extracts words; code resolves names and detects ambiguity
**Choice:** The parser may answer with the player's own words. `resolver.py` maps them to IDs against what is in
scope. If the player's words fit two items, we ask, **even if the model confidently picked one**. If one command
needs a question part-way through, nothing runs. The answer ("the tin one", "second") is applied in code with no
model call. Each action is resolved against the state left by the previous one.
**Alternatives:** Let the model decide when to ask; resolve everything before running anything.
**Why:** Small models guess instead of asking. Code makes the behaviour repeatable and unit-testable.

## 4. Validate, repair, retry once, then fall back
**Choice:** JSON mode, then a strict schema check with gentle repair (`grab` → `take`, `buy` → `trade` with
`mode`), unknown fields dropped (so a model-supplied `price` has no effect), one retry that includes the error,
then the rule-based parser.
**Alternatives:** Fail the turn; retry several times; JSON-schema constrained decoding.
**Why:** Retries cost latency. I measured schema-constrained output: with it the model often omitted `item`, and
parser accuracy fell to 85–87%.

## 5. A grounding veto against hallucinated actions
**Choice:** A move or item action runs only if the player's words support it (a direction, a movement word, a room
name, an item name or a pronoun). Otherwise the rule parser is used, and if it finds nothing the earlier grounded
actions are kept or nothing happens. The veto can only remove actions.
**Alternatives:** Trust the parser; ask the model to self-check; use the rule parser as primary.
**Why:** The model turned gibberish into `move north`. That is a *legal* action, so the rule engine alone cannot
catch it. Trade-off: unusual phrasing with no recognised cue is vetoed and handled by the fallback.

## 6. Turning off Qwen3 thinking: `reasoning_effort: "none"` plus JSON mode
**Choice:** Thinking is **off** through `reasoning_effort: "none"`; every call uses JSON mode; `<think>` blocks are
also stripped. `/no_think` is appended only if the server rejects `reasoning_effort`.
**Alternatives:** `/no_think` alone; leave thinking on and strip it; Ollama's native API.
**Why (measured with Ollama 0.17.1):** `/no_think` alone produced 200 tokens of reasoning and empty `content`
(7.2 s against 0.6 s). With `reasoning_effort: "none"`, free-text calls wrote their reasoning *into* `content`;
JSON mode gave clean prose in about 1 s instead of about 4 s. Leaving thinking on breaks the latency budget. The
native API would break the "OpenAI-compatible only" requirement. If a server rejects the optional fields, the
client drops them and retries once.

## 7. Prompt design chosen by benchmark
**Choice:** A compact system prompt with a few inline examples that use made-up items, a bounded scene summary
(exits, items here, inventory, shop stock, last item, previous command), temperature 0 for parsing, and no
`/no_think` suffix.
**Alternatives:** Examples as chat turns (11.5%), no examples with a schema (85.2%), reworded examples (88.5%).
**Why:** `eval/parser_bench.py` parses each labelled turn from its correct state, so one mistake can't cascade.
Qwen3 with thinking off is very sensitive to example wording, so guessing was unreliable. The shipped setup scored
100% on the sample turns.

## 8. Keeping narration truthful in two layers
**Choice:** (a) The narrator never sees the player's text, only engine facts, with failures marked `FAILED`.
(b) A code guard checks the reply against the real state. If it fails, the deterministic template (built from the
same facts) is shown. `look` and `inventory` always use engine text.
**Alternatives:** Trust the prompt; a second model as judge; templates only.
**Why:** (a) removes the main source of false claims and the main injection route. A judge model adds a third call
with the same weaknesses. Templates alone are truthful but dull. Cost: no token streaming, because the whole
reply must be checked first. The shopkeeper needs the player's words, so that path gets stricter checks, and trades
are still executed only by the engine.

## 9. SQLite, one row per session, commit last
**Choice:** State and transcript are stored as JSON in SQLite (WAL). The turn works on a copy and writes once, after
narration succeeds. A model failure in *either* call returns 503 and writes nothing.
**Alternatives:** JSON files; commit after the engine and use template text if narration fails.
**Why:** The contract says state must not change when the model is unavailable. One write means no half-applied
turns. The exception: if less than 4 s of the 28 s turn budget is left, narration is skipped and the template is
used, so a slow but working model still gives a valid reply within 30 s.

## 10. World rules as data, and assumptions made
**Choice:** `world.yaml` holds content; `mechanics.yaml` encodes the prose rules (damage rooms, item effects, flags,
lock behaviour, limits, sell ratio). The loader validates both at startup.
**Alternatives:** Hard-code rules in the engine; parse `RULES.md` with the model.
**Why:** Swapping a world should not mean editing code, and a model must not interpret rules.
**Assumptions in this world:** keys aren't consumed; walking into a locked door doesn't unlock it; items without a
shop price sell for half their `value`; an item whose half price rounds to 0 can't be sold; sold items can be
bought back at full price.
