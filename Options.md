 `options` are the values that can be changed at the start of every game.

-----

# `gridSize` 
The width and length of the game area. It can be set at the start of the game. If the `gridSize` was 10×10, players can place cells at strategic places (e.g. build [gliders](https://en.wikipedia.org/wiki/Conway's_Game_of_Life#Examples_of_patterns)). If the `gridSize` was 100×100, players can just paint cells on the touch screen.

Default value is `30`

----

# `playerCount`

Number of game participants.

Default value is `2`

----

# `generationCount`

The number of generations that are being skipped between each **round**.

Default value is `10`

----

# `roundCount`

The number of rounds until the game ends and the winner is determined.

Default value is `5`

----

# `startCellCount`

The number of cells players can place at the start of the game.

Default value is `15`

----

# `restoreCellCount`

The number of cells players can place between rounds.

Default value is `10`

----

# `generationDelay`

The pause in milliseconds between generations. Should be adjusted if `generationCount` changes significantly.

Default value is `100`

----