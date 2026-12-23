# Snake: A Grid Game

A playable Snake game with independent board rules and a local Pygame interface.

## How it works

1. Store the trail, direction, food, and end state as the board model.
2. Advance the board one step at a time, checking collision, growth, and food placement.
3. Use the optional Pygame window for keyboard-driven play.

## Run locally

**Stack:** Python, Jupyter Notebook, Python standard library, pygame-ce.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook pygame-ce
   jupyter notebook snake-game-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`snake-game-reimplementation.ipynb`](snake-game-reimplementation.ipynb): Project notebook.

## Scope

The notebook checks game rules without opening a window. Uncomment `launch()` in the last cell from a local graphical Python session to play. Use arrow keys to steer, R to restart, and Esc to exit.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
