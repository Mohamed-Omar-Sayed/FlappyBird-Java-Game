## FlappyBird-Java-Game

A classic 2D arcade Flappy Bird clone developed in Java utilizing the Swing framework for GUI rendering and dynamic graphics processing. This project demonstrates core desktop game loop design, user input handling, and object-oriented architectures.

---

##  Key Features

* **Dynamic GUI Rendering:** Built entirely using Java Swing and AWT for smooth component painting.
* **OOP Architecture:** Implemented strong Object-Oriented principles for game entities (Bird, Pipes, Background).
* **Collision Detection:** Custom-engineered real-time geometric collision logic to monitor game-over states.
* **Score Tracking Subsystem:** Real-time persistence and high-score monitoring during runtime.

---

##  Technical Implementation Details

| Component | Architecture Role | Technology / Concept Used |
| :--- | :--- | :--- |
| **Game Loop** | Manages frame rates and action updates | `javax.swing.Timer` |
| **Graphics** | Renders 2D sprites and columns | `Graphics` & `Graphics2D` |
| **Controls** | Handles spacebar/mouse jump triggers | `KeyAdapter` / `KeyListener` |
| **Physics** | Simulates realistic gravity and lift impulses | Custom Delta-Y acceleration math |

---

## 🛠️ Installation & Execution

### 1. Clone the Repository
```bash
git clone [https://github.com/Mohamed-Omar-Sayed/FlappyBird-Java-Game.git](https://github.com/Mohamed-Omar-Sayed/FlappyBird-Java-Game.git)
cd FlappyBird-Java-Game
```
