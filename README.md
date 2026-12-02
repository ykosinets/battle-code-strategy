# Battle Code — team strategy

Fork this repository. Your team controls one tank using `strategy.js`.

1. Keep your fork **public** and give its URL to the event host.
2. Edit `strategy.js` at the repository root. Keep the function named `strategy(state)`.
3. Test at [Team practice](https://codegames.ykosinets.duckdns.org/event/). Paste your code into the editor and try several seeds.
4. Commit your best working version and **push it to `main` before the timer reaches zero**. No pull request to this repository is needed.
5. Watch [the projector](https://codegames.ykosinets.duckdns.org/event/projector.html). The server fetches each fork at round start and freezes that commit for all battles in the round. Late pushes apply to a later round.

[Full rules and instructions](https://codegames.ykosinets.duckdns.org/event/instructions.html)

## Actions

Return one action per turn:

```js
{ type: 'move' }
{ type: 'shoot' }
{ type: 'wait' }
{ type: 'turn', direction: 'north' } // north, east, south or west
```

Turning takes one action. Decisions use the start-of-turn state; movement resolves before shots. Three hits destroy a tank. One hit on an exposed HQ eliminates its team. Brick is destructible, concrete blocks movement and shooting, greenery is decorative. A match draws at 400 turns if no winner exists. Code complexity weighting is disabled.

State includes `self`, `enemies`, `players`, `base`, `enemyBases`, `bases`, `map`, `directions`, `sensors.ahead`, `sensors.shot` and `memory`. `self.dir` is numeric: 0 north, 1 east, 2 south, 3 west. Turn actions use direction strings. `state.memory` resets between battles.

Use synchronous JavaScript. No imports, files or network access. The source limit is 60 KB; memory is 30 KB; each decision has a 100 ms computation limit. Errors, invalid actions and timeouts forfeit that tank. Keep a known working commit and revert if an experiment fails.

One point per win; zero for a draw. Every team stays in the event. Each round uses new maps and cyclic player-order assignments. Most points after the final round wins; ties share first place.

Before changing code, identify one failure and make one hypothesis. Compare the old and new versions on the same seeds.
