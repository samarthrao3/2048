# 2048 Game

A simple implementation of the classic **2048 puzzle game**, built using **HTML**, **CSS**, and **JavaScript**
The goal is to combine matching tiles to reach the number **2048**.

## Demo
You can play the game locally by following the steps below or deploy it easily using GitHub Pages or any static web server.

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/2048-game.git
2. Navigate to the project folder
   ```bash
   cd 2048-game
   
3. Open the game
  Just open the file index.html in your browser


## Gameplay Instructions

| Action     | Key               |
| ---------- | ----------------- |
| Move Up    | ⬆️ Arrow Up       |
| Move Down  | ⬇️ Arrow Down     |
| Move Left  | ⬅️ Arrow Left     |
| Move Right | ➡️ Arrow Right    |
| Reset Game | 🔁 “Reset” Button |

## Implementation Details
| Function                                              | Description                                                      |
| ----------------------------------------------------- | ---------------------------------------------------------------- |
| `createBoard()`                                       | Creates a 4×4 grid dynamically and initializes two random tiles. |
| `generate()`                                          | Randomly adds a new tile (2 or 4) to an empty space.             |
| `moveLeft()`, `moveRight()`, `moveUp()`, `moveDown()` | Handles tile movement and zero filtering.                        |
| `combineRow()` / `combineColumn()`                    | Combines adjacent tiles with the same value.                     |
| `checkForWin()` / `checkForGameOver()`                | Detects game completion or failure.                              |
| `addColours()`                                        | Updates tile colors based on their values.                       |
| `resetGame()`                                         | Clears the grid, resets variables, and restarts the game.        |

