# Minesweeper AI — Unity (C#)

A modular 3D/2.5D implementation of classic Minesweeper built in **Unity (C#)** featuring both a playable human mode and an autonomous **AI Bot** with three distinct decision-making levels, including constraint satisfaction and backtracking probability analysis.

> *Academic coursework project developed to explore game architecture decoupling and applied Artificial Intelligence algorithms in Unity.*

---

## 🎮 Play & Demo
* **Play in Browser (WebGL):** [Play on Itch.io](https://malakai-vi.itch.io/minesweeper-ai-unity-tech-demo) 
* **Engine:** Unity (URP) | **Language:** C#

---

## ✨ Key Features
* **Customizable Board:** Configure custom rows, columns, and mine counts with input validation before starting a match.
* **Dual Game Modes:** Play manually or let the autonomous bot solve the board at a configurable move interval (`delayBetweenMoves`).
* **3-Tier AI Bot (`BotDifficulty`):**
  1. **Random:** Selects available unrevealed cells at random.
  2. **Logical:** Applies deterministic deductive rules to flag guaranteed mines and reveal guaranteed safe cells, falling back to random moves when uncertain.
  3. **Probabilistic:** Uses a dedicated backtracking solver (`MinesweeperProbabilitySolver`) to evaluate frontier constraints, discard invalid mine configurations, and compute exact risk percentages to pick the safest move.
* **Dynamic Orthographic Camera:** Automatically adjusts camera position and size in `LateUpdate` based on grid dimensions, cell size, and screen aspect ratio.
* **Decoupled Event-Driven UI:** Uses C# events (`StateChanged`, `CountersChanged`) so UI elements react to board updates without polling.

---

## 🏗️ Software Architecture

The project separates core game state, player input, and AI decision-making across **7 main scripts** inside `Assets/Scripts/`:

| Folder | Script | Responsibility |
| :--- | :--- | :--- |
| `Game/` | `MinesweeperGame.cs` | Coordinates menus, match configuration, game mode switching, UI updates, and bot lifecycle. |
| `Game/` | `MinesweeperCameraController.cs` | Dynamically frames the board using an orthographic camera with configurable margins. |
| `Board/` | `MinesweeperBoard.cs` | Manages the 2D `MinesweeperCell` grid, mine placement, flood-fill/reveal logic, win/loss states (`MinesweeperState`), and state events. |
| `Cell/` | `MinesweeperCell.cs` | Stores individual cell coordinates and state (`IsMine`, `IsRevealed`, `IsFlagged`, `AdjacentMines`) and updates cell visuals. |
| `Input/` | `MinesweeperInput.cs` | Handles mouse actions (`OnInteract`, `OnFlag`) via Unity's **New Input System** and `Physics.Raycast`. |
| `Bot/` | `MinesweeperBot.cs` | Executes autonomous bot turns via Coroutines across `Random`, `Logical`, and `Probabilistic` modes. |
| `Bot/` | `MinesweeperProbabilitySolver.cs` | Pure C# class (non-`MonoBehaviour`) that builds frontier constraints, runs bounded backtracking search via `TryGetSafestCell()`, and calculates cell mine probabilities. |

### How the AI Solver Works
1. **Environment Query:** Reads revealed cells and their adjacent mine counts from `MinesweeperBoard`.
2. **Constraint Building:** Maps hidden frontier cells surrounding numbered tiles to form local mine-count constraints.
3. **Backtracking Search:** Explores valid mine assignments across frontier variables (with node/variable safety caps to guarantee real-time frame performance).
4. **Risk Estimation:** Aggregates valid board configurations to identify 0% risk cells (guaranteed safe), 100% risk cells (guaranteed mines), or selects the cell with the lowest mine probability under uncertainty.

---

## 🕹️ Controls (Player Mode)
* **Left Click (`OnInteract`):** Reveal cell.
* **Right Click (`OnFlag`):** Place / remove flag.

---

## 📁 Project Structure
```text
Assets/
├── Input/          # Unity Input System Action Assets
├── Materials/      # Board and cell materials
├── Prefabs/        # Cell and board prefabs
├── Scenes/         # Main game scene
└── Scripts/
    ├── Board/      # Grid logic & state machine
    ├── Bot/        # Autonomous bot & backtracking probability solver
    ├── Cell/       # Individual cell data & visuals
    ├── Game/       # Game coordinator & dynamic camera controller
    └── Input/      # Raycast & Input System handler

````

## 🎨 Credits & Third-Party Assets
* **Typography:** *X Typewriter Font* by [GGBotNet](https://ggbot.itch.io/x-typewriter-font).
* **3D Models / Gems:** *BTM Items Gems* asset pack (located in `Assets/BTM_Assets`).

---

## 👤 Author
**Malakai Villegas Pérez** — Unity Developer (C#)  
[Itch.io](https://malakai-vi.itch.io) · [LinkedIn](https://www.linkedin.com/in/malakai-villegas-pérez-8239b1339) · [GitHub](https://github.com/Malakai-vi)
