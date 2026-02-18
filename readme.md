# 🔍 AI Pathfinder Visualizer

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green.svg)
![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)

A modern, interactive Python application that visualizes various pathfinding and graph traversal algorithms. Built with **Tkinter**, this tool allows users to draw obstacles, set start/target nodes, and watch step-by-step how AI algorithms explore a grid to find a path.

![App Screenshot](https://via.placeholder.com/800x400?text=Place+Screenshot+Here)

## ✨ Features

* **Interactive Grid:** Click and drag to draw walls, place start nodes, and set target targets.
* **Modern UI:** Dark-themed interface with distinct colors for frontiers, explored nodes, and final paths.
* **Real-time Animation:** Visualizes the search process node-by-node.
* **Multiple Algorithms:** Compare how different logic approaches the same maze.
* **Control Panel:**
    * Start/Stop search controls.
    * Adjustable Depth Limit (for DLS/IDDFS).
    * Clear Grid / Clear Path functions.

## 🧠 Algorithms Implemented

| Algorithm | Description | Characteristics |
| :--- | :--- | :--- |
| **BFS** (Breadth-First Search) | Explores neighbors layer by layer. | Guarantees shortest path in unweighted grids. |
| **DFS** (Depth-First Search) | Explores as far as possible along each branch before backtracking. | Not guaranteed to find the shortest path; can get lost in open spaces. |
| **UCS** (Uniform Cost Search) | Explores paths based on lowest cost. | Equivalent to BFS on this grid (uniform edge weights). |
| **DLS** (Depth-Limited Search) | DFS with a specific depth limit. | Prevents infinite loops but may miss targets beyond the limit. |
| **IDDFS** (Iterative Deepening) | Repeatedly runs DLS with increasing depth limits. | Combines completeness of BFS with space efficiency of DFS. |
| **Bidirectional** | Runs two searches simultaneously: one from Start and one from Target. | Fast; meets in the middle. |

## 🛠️ Installation & Usage

### Prerequisites
* Python 3.x installed on your system.
* `tkinter` (Usually comes pre-installed with Python. On Linux, you might need `sudo apt-get install python3-tk`).

### Running the App

1.  Clone the repository or download the source code.
2.  Navigate to the directory containing the file.
3.  Run the script:

```bash
python main.py