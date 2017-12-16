# Game of Dy*e*ing

## rules
* multiplayer game for 2-4 players
* based on Conway's Game Of Life
* every player has a differently coloured cells
### initialization
At the start of a game, every player must place exactly `startCellCount` cells into the `gridSize` by `gridSize` grid. They place them at the same time. Once a cell was placed, it cannot be removed.

### gameplay
Once all players placed `startCellCount` cells, the game starts and plays `generationCount` generations.  After that, players can again place `restoreCellCount`. Once all players placed `resotreCellCount` cells, the game continues and plays `generationCount` generations. ...
The game ends after `roundCount` rounds.

#### death
The colours of cells don't affect the dying rules of the Game of life. They work according to [the original Conway's Game of Life rules](https://en.wikipedia.org/wiki/Conway's_Game_of_Life#Rules).

 * Any live cell with fewer than two live neighbours dies, as if caused by **underpopulation**.
 * Any live cell with **two or three** live neighbours **lives on** to the next generation.
 * Any live cell with more than three live neighbours dies, as if caused by **overpupulation**.

#### reproduction

* Any dead cell with **exactly three** live neighbours becomes  live cell, as if by reproduction.

##### Which colour will this new cell have? 

The colour of the new cell depends on chance and the colour of it's neighbours. Every neighbour has a ⅓ chance that the new cell will become it's colour.

###### Example: Block

![](https://imgur.com/I3aOIoC.jpg)

There is a ⅔-chance that the next generation looks like this:

![](https://imgur.com/dvIhMS2.jpg)

and a ⅓-chance that it looks like this:

![](https://imgur.com/j6fvQl7.jpg)

###### Example: Blinker

This additional colour-ruleset results in all kinds of special characteristics.  
For example a blinker with 3 colours

![](https://imgur.com/OPEVx0S.jpg)

could look possibly like this in the next generation

![](https://imgur.com/ToslVtt.jpg)

but after enough generations it will likely end up consisting only of the middle colour only.

![](https://imgur.com/qfpcGy7.jpg)

### dying

A dead cell leaves a *coloured floor behind*.

![](https://imgur.com/Lbf7dTJ.jpg)

These *coloured floors* can be repopulated like every other empty cells. They always have the colour of the cell that has been on it most recently.

![](https://imgur.com/SeydBqS.jpg)

### goal

The player whose colour covers the biggest area wins. If a cell is populated it has the colour of the cell sitting above it.  
So in this example

![](https://imgur.com/Xspl3tc.jpg)

orange has a score of 9 and not 5.

### options

> values that can be changed at the start of every game

-----

#### `gridSize` 
The width and length of the game area. It can be set at the start of the game. If the `gridSize` was 10×10, players can place cells at strategic places (e.g. build [gliders](https://en.wikipedia.org/wiki/Conway's_Game_of_Life#Examples_of_patterns)). If the `gridSize` was 100×100, players can just paint cells on the touch screen.

Default value is `30`

----

#### `playerCount`

Number of game participants.

Default value is `2`

----

#### `generationCount`

The number of generations that are being skipped between each **round**.

Default value is `10`

----

#### `roundCount`

The number of rounds until the game ends and the winner is determined.

Default value is `5`

----

#### `startCellCount`

The number of cells players can place at the start of the game.

Default value is `15`

----

#### `restoreCellCount`

The number of cells players can place between rounds.

Default value is `10`

----

#### `generationDelay`

The pause in milliseconds between generations. Should be adjusted if `generationCount` changes significantly.

Default value is `100`

----

## Websocket communication

### Example with 2 players
[PlantUML Generator/Viewer](https://www.planttext.com)
```sequence
P1     --> Server:    request initialization site
Server --> P1:        respond with initialization site

note left of P1:      configure options

P1     --> Server:    start game (options)
Server --> P1:        change protocol

note over P1:         wait for other\nplayers to join

P2     --> Server:    join game
Server --> P2:        change protocol

Server  -> P1:        start game (rules)
Server  -> P2:        start game (rules)

note over P1, P2:     placing phase
P1      -> Server:    place cell (x,y)
P2      -> Server:    place cell (x,y)
Server  -> P2:        P1 placed cell (x,y)
Server  -> P2:        error: P1 already placed (x,y)
P1      -> Server:    ...
Server  -> P1:        ...
P2      -> Server:    ...
Server  -> P2:        ...
note over P1, P2:     end of placing phase

note over P1:         compute grid
note over Server:     compute grid
note over P2:         compute grid

Server  -> P1:        checksum of grid (checksum)
Server  -> P2:        checksum of grid (ckecksum)

note over P1:         checksums don't match
note over P2:         checksums match

P1      -> Server:    request grid
Server  -> P1:        send grid (grid,rules,state)

note over P1, P2:     if game not over: goto placing phase

Server  -> P2:        You won/You placed 1st
Server  -> P1:        You lost/You placed 2nd

note over P1, P2:     game over

```