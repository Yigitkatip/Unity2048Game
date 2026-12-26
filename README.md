# 2048

A version of the 2048 puzzle game made with Unity and C#. Slide the tiles, merge matching numbers and keep going until no moves are left.

## How to play

Move the tiles with **W / A / S / D** or the **arrow keys**. Two tiles with the same number merge into one, and the new value is added to your score.

## Features

- Tile movement and merging, with one merge per tile in each move
- A new tile after every valid move
- Score, and a high score saved between sessions with `PlayerPrefs`
- Game over detection when the board is full and no merge is possible

## How it works

- **`GameManager`** controls new games, scoring and the game over screen.
- **`TileBoard`** reads input and handles movement, merging and game over checks.
- **`TileGrid`**, **`TileRow`** and **`TileCell`** represent the board.
- **`Tile`** and **`TileState`** control the number and colors of each tile.

## Run it

1. Clone the repository.
2. Open the folder in Unity Hub with Unity **2022.3.55f1**.
3. Open `Assets/Scenes/SampleScene.unity` and press Play.
