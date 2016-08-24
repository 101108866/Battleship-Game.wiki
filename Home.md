# Battleship Game
## Team Members:
Robert Harmer(101108866), Michael Nader(100596350), Jamie Palermo(100997775), Mitchell Reynolds(101109966).
## Overview of Gameplay:
### Grids:
10x10. one for the players placement of ships, the other for attempting to locate the opponents ships.
### Units:
1 aircraft carrier (5 units), 1 battleship(4 units), 1 submarine(3 units), 1 cruiser(3 units), and 1 destroyer(2 units).
### Basic Rules:
At the start of the game the players places their ships on the grid either horizontally or vertically. then take turns to pick a co-ordinate to “bombard”. The players both take note of whether the bombardment was a hit or miss by placing a marker on the coordinate, white for miss, red for hit. When a ship receives hits on every co-ordinate it occupies it is sunk. When all of a player’s ships are sunk they lose.
## Game Screens and Flow:
[[https://github.com/Jamie13/Battleship-Game/resources/images/mock-up-menu.png|alt=flow]]
## User Interface:
The standard user interface for most variations of Battleship involve a set of two grids; one is owned by the first player, while the other is owned by the second player. Our game will follow this tradition.

The enemy's grid will be visible to the player, however it will not display the location of the enemy's ships on the grid - rather, it will only show hits and misses of the player.

Additionally, the game will have a tally next to each of the grids, showing which ships are still alive, destroyed, or damaged. Destroyed ships will be greyed out, while ships still alive will be lit up and will show the player which of their ships have been damaged.

The game will also have a time counter which will display the current time elapsed since the start of the match. As well as this, there will be an indicator showing whose turn it is. ![](http://i.imgur.com/3XlacP4.png)
## Gameplay:
Battleship is a game of skill with a small element of luck. Each player is given 2 10x10 boards, one representing the player’s waters and the other symbolising the enemies, and a set of battleships. These include an aircraft carrier (5 spaces in length), a battleship (4 spaces in length), a submarine (3 spaces in length), a cruiser (3 spaces in length) and a destroyer (2 spaces in length). The game begins after each player has strategically placed their ships onto their board, which is hidden from the opposing player. From here, onto their other blank board, the players take turns placing a token onto a specific location on said board. If this location matches the location of an enemy ship that ship will take a hit. Each ship can take a certain amount of hits, specified by their size, once a ship has no hits left it is removed from the board. Once a player is left without ships the opposing player wins the game. 
## Assets:
* Top-down images of Units
     * Aircraft carrier
     * Battleship
     * Submarine
     * Cruiser
     * Destroyer
* Background image(s)
* Images to use as pegs (alternatively we could draw shapes)
* “hit” sound effect (explosions)
* “miss” sound effect (splashes)
* “sunk” sound effect
* (optional) “firing” sound effect