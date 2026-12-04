# Game Pathfinding Visualizer

An interactive grid-based maze game that demonstrates **Dijkstra’s shortest path algorithm**.

## Live Demo

[Click here to open Game Pathfinding Visualizer](https://mahmoud-ebied.github.io/Game-Pathfinding/)

## Project Idea

The player has a start cell and a destination cell on a grid. Walls act as obstacles. The application explores the grid and finds the shortest route around the obstacles.

## Features

- Interactive 15 × 15 grid.
- Click or drag to add and remove walls.
- Start and finish positions are clearly marked.
- Run Dijkstra’s algorithm to find the shortest route.
- Animated visited cells and highlighted final path.
- Generate a random maze.
- Clear walls or reset the board.
- Fast, normal, and slow visualization speeds.
- Detect when no route is available.

## How to Run

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Click or drag on the grid to create walls.
4. Click **Find shortest path** to start the visualization.
5. Use **Random maze**, **Clear walls**, or **Reset board** to try another layout.

No installation or external libraries are required.
[Play Game Pathfinding](https://mahmoud-ebied.github.io/Game-Pathfinding/)
## Algorithm: Dijkstra’s Shortest Path

1. Set the start cell's distance to zero and all other cells to infinity.
2. Select the unvisited cell with the smallest known distance.
3. Visit its neighboring cells and update their distances when a shorter route is found.
4. Repeat until the destination is reached or no reachable cells remain.
5. Follow the recorded previous cells backward to reconstruct the shortest path.

Every move between adjacent cells has a cost of 1, so Dijkstra finds a path with the minimum number of steps.

## Complexity

This educational implementation uses a linear scan to select the next closest cell. Its time complexity is **O(V² + E)** and space complexity is **O(V + E)**, where `V` is the number of grid cells and `E` is the number of neighbor connections.

## Technologies

- HTML
- CSS
- JavaScript

## Author

Created as an educational project for visualizing graph search and shortest path algorithms.
