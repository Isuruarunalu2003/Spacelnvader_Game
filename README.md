# Space Invader

![Space Invader Banner](banner.png)

A classic arcade-style shooter game developed in Python using Pygame. Defend your territory against waves of alien invaders!

## Description

Space Invader is a 2D shooter where the player controls a spaceship at the bottom of the screen. The objective is to shoot down enemy UFOs that move back and forth, slowly descending towards the player. The game features score tracking, sound effects, and a game-over condition if the enemies get too close.

## Features

- **Player Control:** Move the spaceship left and right using keyboard controls.
- **Shooting Mechanics:** Fire lasers to destroy enemies.
- **Enemy AI:** Enemies move horizontally and descend upon reaching the screen edges.
- **Scoring System:** Earn points for every enemy destroyed.
- **Audio:** Background music and sound effects for shooting and explosions.
- **Game Over:** The game ends if an enemy reaches the player's defense line.

## Code Snippet

Here is a simple look at the main game loop structure:

```python
# Game Loop
running = True
while running:
    screen.fill((0, 0, 0))
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
```

## Prerequisites

To run this game, you need to have Python installed along with the `pygame` library.

- Python 3.x
- Pygame

## Installation

1.  **Clone the repository** or download the source code.
2.  **Install dependencies:**
    Open your terminal or command prompt and run:
    ```bash
    pip install pygame
    ```
3.  **Verify Assets:**
    Ensure the `mon` folder is present in the project directory and contains the following files:
    - Images: `background.png`, `ufo.png`, `player.png`, `enemy.png`, `bullet.png`
    - Sounds: `background.wav`, `laser.wav`, `explosion.wav`

## How to Play

1.  Navigate to the project directory.
2.  Run the game:
    ```bash
    python main.py
    ```

## Controls

| Key | Action |
| :--- | :--- |
| **Left Arrow** | Move Spaceship Left |
| **Right Arrow** | Move Spaceship Right |
| **Spacebar** | Fire Bullet |

## License

This project is open source.