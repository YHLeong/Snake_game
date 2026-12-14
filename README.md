# 🐍 NEON SNAKE // Python + HTML5 Canvas

A dependency-free, retro-futuristic **Neon Snake** arcade game powered by a **CPython engine running natively in the browser via Pyodide (WebAssembly)** and rendered on an **HTML5 `<canvas>`**.

![Neon Snake Gameplay](C:\Users\leong\Downloads\Gemini_Generated_Image (1).jpeg)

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

## 🖼️ Screenshots

| Active Gameplay | Victory Screen (`100%` Arena Cleared) |
| :---: | :---: |
| ![Gameplay Screenshot](assets/gameplay.png) | ![Victory Screenshot](assets/victory.png) |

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
   git clone https://github.com/your-username/neon-snake.git
   cd neon-snake
   ```

2. **Launch the game:**

   * Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).
   * *(Optional)* Serve locally using Python's built-in HTTP server:

     ```bash
     python -m http.server 8000
     ```

     Then visit `http://localhost:8000`.

---

## 🏗️ Architecture Overview

```text
┌──────────────────────────────────────────────────────────┐
│                      Browser Tab                         │
│                                                          │
│  ┌────────────────────┐        ┌──────────────────────┐  │
│  │   HTML5 <canvas>   │◄──────►│  Pyodide (CPython)   │  │
│  │  & DOM Event Loop  │  JSON  │   NeonSnake Class    │  │
│  └────────────────────┘        └──────────────────────┘  │
│   • Renders grid & glow         • Snake coordinates      │
│   • Captures WASD/Arrows        • Collision & wrapping   │
│   • Manages Settings UI         • Speed & win state      │
└──────────────────────────────────────────────────────────┘
```

1. **Python State Layer (`<script type="text/python">`):** Holds the `NeonSnake` class, grid boundaries, collision logic, and speed calculations. Exposes serialized game snapshots via `get_state_json()`.
2. **HTML5 Canvas Presentation Layer:** Polls the Python engine on a fixed timestep (`delay_ms`) inside `requestAnimationFrame` and paints the neon grid, pulsing food nodes, gold diamond head, and neon green body segments.

---

## ⚙️ Game Mechanics & Formulas

* **Playable Area:** `(width - 2) × (height - 2)` interior cells surrounded by a 1-cell border wall.
* **Speed Level:**

  $$
  \text{Speed Level} = 1 + \left\lfloor \frac{\text{Score} - 1}{10} \right\rfloor
  $$
* **Tick Delay ($\text{ms}$):**

  $$
  \text{Delay} = \max\Big(30,\; \text{Base}_{\text{preset}} - (\text{Speed Level} - 1) \times \text{Step}_{\text{preset}}\Big)
  $$

---

## 📁 Suggested Repository Structure

```text
neon-snake/
├── index.html          # Complete single-file HTML5 + Python (Pyodide) game
├── neon_snake.py       # Original terminal-based Python version
├── assets/
│   ├── gameplay.png    # In-game screenshot
│   └── victory.png     # Arena Cleared screenshot
└── README.md           # Project documentation
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
