# Overview
This script is used for the breakable tiles in some levels. It determines the "hit points" of the breakable tiles, updates the goal for the level upon destruction of the breakable tile, and an unused interaction that causes the breakable tiles with 2 or more hit points to become more opaque the more it takes damage.
# Requirements
The BreakableTile, Lock Tile, and Tile Background prefabs use this script because you need to match over them in order to destroy them (Except for Tile Background).

![image](https://github.com/user-attachments/assets/e6665329-0590-4bbf-ba59-98116e1d0d65)
![image](https://github.com/user-attachments/assets/90ef7ebf-a1a9-4b66-95f3-02c136c05801)
![image](https://github.com/user-attachments/assets/43436bac-dcbc-483f-909e-44c7f9637f73)

![image](https://github.com/user-attachments/assets/92e9078b-d50f-4298-9309-21481bb5e37c)

# Logic
## Variables
### `hitPoints`
The `hitPoints` variable is a public variable that stores an integer value and determines how much damage for the breakable tiles to be destroyed. It’s public, which means that the amount of health can be changed within the unity editor.
### `sprite`
The `sprite` variable is private and is used to reference the `SpriteRenderer` component that allows the background tiles to be changed visually, like changing the color, or changing the alpha values of the breakable tiles (unused).
### `goalManager`
The `goalManager` variable is private and is used to reference the `GoalManager.cs` file and allows the game to update the goal requirements if the level has a goal to destroy breakable tiles.

![image](https://github.com/user-attachments/assets/a63b1dc4-e594-4009-9e10-d20f283a5eea)

## Methods
### `TakeDamage(int damage)`
This method is called once a match is made over a breakable tile. The amount of damage taken is passed by the `damage` parameter in the method. The tile’s health, which is the `hitPoints` variable, is reduced by the `damage` value from the parameter. The `MakeLighter()` method is called to make the breakable tile appear lighter after taking damage. (unused)

![image](https://github.com/user-attachments/assets/4c3b2c68-d6f9-4c90-aeb3-a1dc9bd42682)

### `Start()`
This method is called before the first frame, and searches for an instance of the `GoalManager.cs` script in the scene, and the `SpriteRenderer` component. It notifies the `GoalManager` if a breakable tile is destroyed and the `SpriteRenderer` component allows the breakable tile to be visually changed.

![image](https://github.com/user-attachments/assets/3caa5427-e47d-4476-aab4-81720640e3e0)

### `Update()`
This method is called every frame update. It checks if the hit points of the breakable tile is less than or equal to zero, indicating that the tile should be destroyed. Then, it makes sure that `goalManager` is properly assigned and doesn’t return a `null` reference exception. Next, the `GoalManager` gets notified of the destruction of the tile, and updates the level’s objective by comparing tags. The goal for the level gets updated and the UI is changed for the level. The breakable tile game object is removed from the scene.

![image](https://github.com/user-attachments/assets/68095113-041c-41d0-b29a-25bd92a1678b)

### `MakeLighter()` (unused)
First, it retrieves the current color of the tile's sprite. The color includes the tile's RGB (red, green, blue) values as well as its alpha (transparency). Next, the method calculates a new alpha value for the color. The alpha value controls the transparency of the tile. By multiplying the current alpha value `color.a` by 0.5, the method reduces the transparency, which causes the tile to appear lighter. This gives the visual effect of the tile being affected, such as showing damage. This line sets the tile's sprite color to a new color that has the same red, green, and blue (RGB) values as the original color but with the new reduced alpha `newAlpha`. This effectively changes the transparency of the tile while maintaining its original color, creating a "lighter" effect.

![image](https://github.com/user-attachments/assets/a63317cb-b4be-4af3-96e1-bb611279a765)
