# Stone age hex map

A browser prototype of a turn-based stone age strategy game on a hexagonal map, somewhere between a grand strategy economy game and a hex board game.

## Play

Open `index.html` in any browser. There is no build step.

## What's in it

- A step-by-step tutorial that opens on first play and can be reopened from the Tutorial button.
- A Help menu that explains production, consumption, population, industries and transport. It is generated from the model tables, so it stays in sync with the rules.

- A random 24×16 hex map with 7 terrain types. Each tile has a richness of 0 to 3 for grain, game, stone and timber.
- Terrain sets each tile's travel cost. Population is housed in huts built from wood and stone: a level 1 hut houses 5, up to 20 huts per tile, and the starting camp has 10. Huts can't be shipped.
- Citizens work as farmers (grain), hunters (pelts), miners (stone) or lumberjacks (wood), and they all need grain, hut space and clothing.
- People make their own clothing from pelts when they are fed.
- A camp that stays fully supplied for 2 turns can build industries: a flint knapper (tools), a spear maker (weapons) and a tannery.
- Goods and settlers travel between tiles along the cheapest route. Rough terrain makes trips slower and loses more cargo.
- Regular deliveries send goods or people every N turns, keeping a reserve at home.

## Code layout

- **Model:** the first `<script>` block in `index.html` (`MODEL`). It holds the data tables (`TERRAIN`, `GOODS`, `JOBS`, `CRAFT`, `IND`, `HUTS`, `RULES`) and the pure turn rules, and it never touches the DOM. Add content or rebalance the game there.
- **View:** the second `<script>` block. It draws the canvas and the side panel.
