# Apple Catcher

A Scratch game for CS50x Problem Set 0.

## How to play

1. Open `Apple_Catcher.sb3` in the [Scratch editor](https://scratch.mit.edu/projects/editor/) (File > Load from your computer).
2. Click the green flag.
3. Move the mouse left and right to move the bowl.
4. Catch the falling apples. Each apple you catch is worth one point.

## Sprites

- **Bowl**: follows the mouse horizontally and stays inside the stage.
- **Apple**: creates a clone every second, and each clone falls from a random position at the top.

## Custom blocks

- `track mouse horizontally`: moves the bowl with the mouse.
- `drop apples`: resets the score and keeps creating apple clones.
- `clone behav (speed)`: makes one apple fall at the given speed and adds a point when it touches the bowl.
