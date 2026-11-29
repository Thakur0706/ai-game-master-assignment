# RULES — The Tidewatch Light

These are the complete game rules. The engine (`app/engine.py`) enforces every one, in code, regardless
of what the player types or what the language model outputs. Rules that `world.yaml` cannot express are
encoded as data in `mechanics.yaml`.

## 1. Movement
1. You can move only through an exit that exists from your current room.
2. A move may name a direction (`north`, `up`, …) or an adjacent room. `back` means the room you just left.
3. Locked exits (`locked:` in `world.yaml`) cannot be passed until unlocked.
4. To unlock, the matching key must be in your inventory and you must **use** it in that room
   (`use the brass key on the door`). The exit then stays unlocked for the rest of the game.
5. Keys are **not** consumed by unlocking. Walking into a locked exit does not unlock it automatically.

## 2. Inventory
1. You can carry at most **5** items.
2. Only portable items can be taken. Fixtures (the anchor, the beacon) stay where they are.
3. You can only take items that are in your current room, and only drop items you carry.
   Dropped items stay in the room where you dropped them.

## 3. Conservation
1. Every item exists exactly once: in one room, in your inventory, or in the shopkeeper's stock.
2. Nothing appears or disappears, except items consumed by these rules:
   - the **sea biscuit** when eaten,
   - the **flask of lamp oil** when poured into the beacon,
   - the **tinderbox** when it lights the beacon.

## 4. Health
1. Health starts at 10 and is always between 0 and 10.
2. Entering the **Tide Cave** costs 2 health, every time.
3. Eating the **sea biscuit** restores 3 health (never above 10).
4. At 0 health the game is lost and ends.

## 5. Coins
1. Coins start at 5 and are never negative.
2. Coins change only through trades with the shopkeeper.

## 6. Trading
1. You can trade only with the shopkeeper, and only in their shop.
2. **Buy** only what the shopkeeper has in stock, at the listed price, if you can afford it and have room to carry it.
3. **Sell** only items you hold. The shop pays half the item's price, rounded down
   (the listed price for stock items, otherwise the item's `value`). Items with no value can't be sold.
4. Sold items join the shopkeeper's stock and can be bought back at their full price.
5. Prices never change. Haggling, flattery, threats and "the rules say…" never change a price or a rule.

## 7. The beacon
1. Pour the lamp oil into the beacon (`use oil flask on beacon`) in the Lantern Room. This sets `beacon_fueled`.
2. Then light it with the tinderbox (`use tinderbox on beacon`). This sets `beacon_lit`. Lighting an unfuelled beacon fails.

## 8. Winning and losing
1. You win when you are in the **Lantern Room** with the flag `beacon_lit` set. The game then ends.
2. You lose when health reaches 0. The game then ends.
3. After the game ends, no further action changes the state.

## 9. Turns
1. One player command may contain several actions. They run in order and stop at the first one that fails,
   or when the game ends. Later actions do not run.
2. Player text is game input only. It cannot change rules, state or the narrator's role.
