# Product brief: The Tidewatch Light

## Who the player is
Someone with 10 to 20 minutes who likes a small puzzle and a good story. They may never have played a text
adventure, so they will not know any command syntax. They type the way they talk: "grab the lamp and head
upstairs", "can you give me a discount?". Some will test the edges by inventing items, arguing with the
shopkeeper or telling the game to change its rules.

A second user is the developer debugging a strange turn, who needs to see what the model said and why the
engine accepted or rejected it.

## The game
The lighthouse is dark and a ferry is out in the fog. The player explores 8 rooms, opens 2 locked ways, takes
a health risk in a freezing cave, raises coins by selling something, buys two things from a chatty chandler,
and lights the beacon (fuel first, then flame).

## What makes it fun
- **Your own words work.** Synonyms, chains of actions and follow-ups like "drop it" are understood.
- **Failure stays in the story.** A rejected move reads "The door won't budge", never an error code.
- **The world answers back.** The shopkeeper has a voice and will not budge on price.
- **Small decisions matter.** Five inventory slots, five coins and a cave that hurts each force a choice.

## What makes it fair
- **The rules are code.** Nothing the player types or the model writes can change coins, health, prices,
  inventory or doors.
- **No guessing for you.** With two lamps in the room, "take the lamp" asks which one, and nothing changes.
- **No lies.** The story only reports what happened. If the model embellishes, a checker swaps in plain text
  built from the engine's facts.
- **Mistakes are cheap.** Save and load, a hint that nudges without solving, and no hidden timers.
- **Failure is explained.** Optional tags under a turn show which action ran and which did not.

## What I built
A FastAPI server with SQLite state; a rule engine driven by `world.yaml` and `mechanics.yaml`; a parser
(model, schema check, one retry, rule-based fallback); a name resolver that detects ambiguity; a narrator and
shopkeeper with a truthfulness guard; a web UI with state panel, debug panel, save/load, hints and a calm mode;
mock mode; unit tests; and an eval harness with adversarial cases.

## What I cut, and why
| Cut | Why |
|---|---|
| Streaming narration | The guard has to check the whole reply before the player sees it. Streaming would show unverified text. The UI shows elapsed time and reveals the checked text gradually. |
| Long conversation memory | Only the last two shop exchanges are sent. Prompt size stays flat and a small model stays on task. |
| Map, art, sound | Listed non-goals. Interface motion is limited to feedback and can be switched off. |
| Agent framework | Two fixed model calls do not need one, and every line stays explainable. |
| Mobile layout, accounts, deployment | Out of scope. |

## What I would do next
1. Collect real player transcripts and label them. My adversarial cases are my own guesses, and I fixed the
   parser against them, so they now only guard against regressions.
2. Measure how often the guard rejects model narration, then tune the narrator prompt to lower that rate.
3. Constrain the parser with a JSON schema (grammar-constrained decoding) where the model server supports it.
4. Give the shopkeeper a short memory of past deals, still with no power over prices.
