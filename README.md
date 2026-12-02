# Battle Code — team strategy

Fork this repository. Your team controls one tank using `strategy.js`.

1. Keep your fork **public**. Teams are discovered automatically; your GitHub owner name becomes your team name.
2. Edit `strategy.js` at the repository root. Keep the function named `strategy(state)`.
3. Commit your best working version and **push it to `main` before the timer reaches zero**. No pull request to this repository is needed.
4. Watch [the projector](https://codegames.ykosinets.duckdns.org/). By default, sessions start every half hour at :00 and :30. The server fetches main from each fork and freezes that commit for all rounds in the session (first to ten wins by default). Unchanged code plays again. Late pushes apply to the next session.

[Full rules and instructions](https://codegames.ykosinets.duckdns.org/instructions.html)

## Actions

Return one action per turn:

```js
{ type: 'move' }
{ type: 'shoot' }
{ type: 'wait' }
{ type: 'turn', direction: 'north' } // north, east, south or west
```

Turning takes one action. Decisions use the start-of-turn state; movement resolves before shots. Three hits destroy a tank. One hit on an exposed HQ eliminates its team. Brick is destructible, concrete blocks movement and shooting, greenery is decorative. A match draws at 400 turns if no winner exists. Code complexity weighting is disabled by default.

State includes `self`, `enemies`, `players`, `base`, `enemyBases`, `bases`, `map`, `directions`, `sensors.ahead`, `sensors.shot` and `memory`. `self.dir` is numeric: 0 north, 1 east, 2 south, 3 west. Turn actions use direction strings. `state.memory` resets between battles.

Use synchronous JavaScript. No imports, files or network access. The source limit is 60 KB; memory is 30 KB; each decision has a 100 ms computation limit. Errors, invalid actions and timeouts forfeit that tank. Keep a known working commit and revert if an experiment fails.

By default all teams play together, with cyclic player-order assignments. A configured player limit creates balanced championship groups. W/D/L circles show wins, draws and losses for the latest session. Eliminated teams record a loss; survivors at the turn limit draw. The first team to reach the required number of wins wins the series. Draws do not count as wins; a bounded round limit prevents endless series. The admin can set the interval, player limit, required wins and algorithm complexity.

Before changing code, identify one failure and make one hypothesis. Compare the old and new versions on the same seeds.
