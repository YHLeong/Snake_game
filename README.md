# 🐍 NEON SNAKE // Python + HTML5 Canvas

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

A dependency-free, retro-futuristic **Neon Snake** arcade game powered by a **CPython engine running natively in the browser via Pyodide (WebAssembly)** and rendered on an **HTML5 `<canvas>`**.

![Neon Snake Victory Screen](images/Main.jpeg)

---

## ✨ Features

* **True Python Game Engine:** Core state management, movement vectors, collision detection, scoring, and path generation run in pure Python (`NeonSnake` class) inside a single self-contained HTML file—no backend server required.
* **Classic & Zen Modes:**
  * **Classic Mode:** Standard arcade rules—colliding with the glowing cyan perimeter walls or your own trail ends the run.
  * **Zen Mode (Immortal):** Seamless wrap-around portal walls and self-overlap immunity for stress-free play.
* **Square Grid Presets:** Choose between **10 × 10**, **20 × 20** (default), and **30 × 30** square arenas with a toggleable tactical grid overlay.
* **Dynamic Speed Presets & Scaling:** Select **Slow**, **Medium**, or **Fast** base speeds. Speed level starts at `01` and increases by `+1` for every `10` apples eaten.
* **1:1 Score-to-Length Progression:** The snake spawns as a single gold diamond head (`length = 1`, `score = 1`), ensuring your final score always matches your snake's exact length.
* **100% Grid Victory Condition:** Filling every square in the arena triggers the **ARENA CLEARED!** victory state. Includes an `O` key auto-win shortcut for testing and demonstration.

---

## 🎮 Controls

| Key | Action |
| :--- | :--- |
| **`W` `A` `S` `D`** or **Arrow Keys** | Steer the snake (`UP`, `LEFT`, `DOWN`, `RIGHT`) |
| **`O`** | **Auto-Win:** Fill the entire grid and trigger victory |
| **`Q`** | End the current session |
| **`ESC`** | Close the Settings overlay |

---

## 🚀 Getting Started

Because the Python runtime loads via WebAssembly (`Pyodide`), no Python installation, `pip` packages, or build steps are needed.

1. **Clone the repository:**

   ```bash
   git clone [https://github.com/YHLeong/neon-snake.git](https://github.com/YHLeong/neon-snake.git)
   cd neon-snake
