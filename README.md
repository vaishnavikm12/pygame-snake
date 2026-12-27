# Snake in Python with Pygame

Guide the snake around a 600 × 400 playfield. Each piece of food adds one segment and one point. The round ends when the snake crosses a boundary or hits its own body.

[Read the game source](code)

## Play locally

Use Python 3 in a desktop environment. Open a terminal in this folder and run the following commands.

```sh
python -m pip install pygame
python code
```

| Key | Action |
| --- | --- |
| Arrow keys | Start moving or change direction |
| C | Restart after a game ends |
| Q | Quit from the game-over screen |

## Inside the game loop

The snake moves in 10-pixel steps. Each update appends the new head position and trims the tail to the current length. The score is the length minus one, so a new game starts at zero.

To adjust the pace, change `snake_speed`, initially 15. Food positions are rounded to a 10-pixel grid, so changing the movement step also requires updating the food placement logic.

[Play terminal Hangman](https://github.com/vaishnavikm12/python-hangman)

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
