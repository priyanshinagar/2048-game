# 2048 Game using Pygame

## Description

This is a Python implementation of the classic **2048 game** built using the **Pygame** library. Players combine tiles with the same value to create larger numbers and try to reach the 2048 tile.

## Features

* 4×4 game board
* Smooth tile movement animations
* Random generation of new tiles (2 or 4)
* Tile merging functionality
* Different colors for different tile values
* Keyboard controls using arrow keys
* Simple and user-friendly interface

## Technologies Used

* Python 3
* Pygame

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/2048-game.git
```

2. Navigate to the project folder:

```bash
cd 2048-game
```

3. Install Pygame:

```bash
pip install pygame
```

4. Run the game:

```bash
python main.py
```

## Controls

| Key | Action     |
| --- | ---------- |
| ↑   | Move Up    |
| ↓   | Move Down  |
| ←   | Move Left  |
| →   | Move Right |

## Project Structure

```text
2048-game/
│
├── main.py
├── README.md
└── screenshots/
```

## How the Game Works

* The game starts with two tiles containing the value **2**.
* Use the arrow keys to move tiles.
* When two tiles with the same value collide, they merge into one tile with double the value.
* After each move, a new tile (2 or 4) appears at a random empty position.
* The objective is to create the **2048 tile**.

## Future Improvements

* Score tracking
* Game Over screen
* Win screen when reaching 2048
* Restart button
* Save best score

## Screenshot

Add a screenshot of the game here:

```markdown
![2048 Game Screenshot](screenshot.png)
```

## Author

**Priyanshi Nagar**
