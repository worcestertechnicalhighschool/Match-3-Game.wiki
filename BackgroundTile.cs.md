# Overview
This script is used for the breakable tiles in some levels. It determines the "hit points" of the breakable tiles, updates the goal for the level upon destruction of the breakable tile, and an unused interaction that causes the breakable tiles with 2 or more hit points to become more opaque the more it takes damage.
# Requirements
This script requires...
# Logic
## Variables
### `hitPoints`
The `hitPoints` variable is a public variable that stores an integer value and determines how much damage for the breakable tiles to be destroyed. It’s public, which means that the amount of health can be changed within the unity editor.
### `sprite`
The `sprite` variable is private and is used to reference the `SpriteRenderer` component that allows the background tiles to be changed visually, like changing the color, or changing the alpha values of the breakable tiles (unused).
### goalManager
The `goalManager` variable is private and is used to reference the `GoalManager` component and allows the game to update the goal requirements if the level has a goal to destroy breakable tiles.
## Methods
### `TakeDamage(int damage)`
This method is called once a match is made over a breakable tile. The amount of damage taken is passed by the `damage` parameter in the method. The tile’s health, which is the `hitPoints` variable, is reduced by the `damage` value from the parameter. The `MakeLighter()` method is called to make the breakable tile appear lighter after taking damage. (unused)

![image](https://github.com/user-attachments/assets/4c3b2c68-d6f9-4c90-aeb3-a1dc9bd42682)