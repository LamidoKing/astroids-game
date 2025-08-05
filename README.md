# Asteroids

A classic arcade game of Asteroids implemented in Python using the Pygame library.

## Gameplay

- Use the arrow keys or **W, A, S, D** to control your spaceship.
- **W** moves the ship forward.
- **S** moves the ship backward.
- **A** and **D** rotates the ship.
- Press the **spacebar** to shoot at the asteroids.
- Avoid colliding with the asteroids, or the game is over!
- When an asteroid is shot, it will break into smaller pieces. Destroy all the pieces to clear the screen.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/LamidoKing/astroids-game.git
    cd astroids-game
    ```
2.  **Create a virtual environment and install dependencies:**
    This project uses `uv` for package management.
    ```bash
    # Create the virtual environment
    uv venv
    # Activate the environment
    source .venv/bin/activate
    # Install dependencies
    uv sync
    ```

## How to Play

To start the game, run the following command in your terminal:

```bash
python main.py
```

## Project Structure

- `main.py`: The main entry point of the game.
- `player.py`: Defines the `Player` class, which controls the spaceship.
- `asteroid.py`: Defines the `Asteroid` class.
- `shot.py`: Defines the `Shot` class for the player's projectiles.
- `constants.py`: Contains all the game constants, such as screen dimensions and game speed.
- `circleshape.py`: A base class for circular objects.
- `asteroidfield.py`: Manages the spawning of asteroids.

## Future Ideas

*   Add a scoring system
*   Implement multiple lives and respawning
*   Add an explosion effect for the asteroids
*   Add acceleration to the player movement
*   Make the objects wrap around the screen instead of disappearing
*   Add a background image
*   Create different weapon types
*   Make the asteroids lumpy instead of perfectly round
*   Make the ship have a triangular hit box instead of a circular one
*   Add a shield power-up
*   Add a speed power-up
*   Add bombs that can be dropped
*   Add different types of asteroids with different behaviors
*   Implement a high-score board
*   Add sound effects and music
*   Introduce enemy ships that shoot back
*   Create a multiplayer mode (local or online)