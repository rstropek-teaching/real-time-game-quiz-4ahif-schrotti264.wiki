Game of Dyeing is a multiplayer game for 2-4 players. It is based on Conway's Game Of Life. The rules are very similar to the original. One specialty is that there are differently coloured cells: one colour for each cell. Cells dye the areas they have been on.
# Initialization
At the start of a game, every player must place exactly `startCellCount` cells into the `gridSize` by `gridSize` grid. They place them at the same time. Once a cell was placed, it cannot be removed.

# Gameplay
Once all players placed `startCellCount` cells, the game starts and plays `generationCount` generations.  After that, players can again place `restoreCellCount`. Once all players placed `resotreCellCount` cells, the game continues and plays `generationCount` generations. ...
The game ends after `roundCount` rounds.

## Death
The colours of cells don't affect the dying rules of the Game of life. They work according to [the original Conway's Game of Life rules](https://en.wikipedia.org/wiki/Conway's_Game_of_Life#Rules).

 * Any live cell with fewer than two live neighbours dies, as if caused by **underpopulation**.
 * Any live cell with **two or three** live neighbours **lives on** to the next generation.
 * Any live cell with more than three live neighbours dies, as if caused by **overpupulation**.

## Reproduction

* Any dead cell with **exactly three** live neighbours becomes  live cell, as if by reproduction.

### Which colour will this new cell have? 

The colour of the new cell depends on chance and the colour of it's neighbours. Every neighbour has a ⅓ chance that the new cell will become it's colour.

#### Example: Block

![](https://imgur.com/I3aOIoC.jpg)

There is a ⅔-chance that the next generation looks like this:

![](https://imgur.com/dvIhMS2.jpg)

and a ⅓-chance that it looks like this:

![](https://imgur.com/j6fvQl7.jpg)

#### Example: Blinker

This additional colour-ruleset results in all kinds of special characteristics.  
For example a blinker with 3 colours

![](https://imgur.com/OPEVx0S.jpg)

could look possibly like this in the next generation

![](https://imgur.com/ToslVtt.jpg)

but after enough generations it will likely end up consisting only of the middle colour only.

![](https://imgur.com/qfpcGy7.jpg)

# Dyeing

A dead cell leaves a *coloured floor behind*.

![](https://imgur.com/Lbf7dTJ.jpg)

These *coloured floors* can be repopulated like every other empty cells. They always have the colour of the cell that has been on it most recently.

![](https://imgur.com/SeydBqS.jpg)

# Goal

The player whose colour covers the biggest area wins. If a cell is populated it has the colour of the cell sitting above it.  
So in this example

![](https://imgur.com/Xspl3tc.jpg)

orange has a score of 9 and not 5.