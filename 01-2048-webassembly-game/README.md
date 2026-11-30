# 2048 WebAssembly Game (Qt 6 & C++17)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![C++17](https://img.shields.io/badge/Language-C%2B%2B17-00599C?logo=c%2B%2B&logoColor=white)](#how-it-works--design-decisions)
[![Qt 6 / WebAssembly](https://img.shields.io/badge/Target-Qt%206%20%7C%20WebAssembly-654FF0?logo=webassembly&logoColor=white)](#live-demo)

A cross-platform implementation of the **2048** puzzle game built with **C++17** and **Qt 6 Widgets**, cross-compiled to **WebAssembly** with **Emscripten**. Developed as part of the **CMPE 230 (Systems Programming)** curriculum at **Boğaziçi University**, it separates the Qt-free game engine (`GameEngine`) from the Qt GUI (`MainWindow`) so core rules can be unit-tested with any C++17 compiler.

---

## Live Demo

**Play in your browser:** [https://yigitsarpavci.github.io/cross-platform-game-lab/](https://yigitsarpavci.github.io/cross-platform-game-lab/)

---

## Features

- **Three Game Modes:**
  - **Normal (`1`):** Standard 2048 goal with configurable target tile $K$ (default `2048`).
  - **Unlimited (`2`):** Endless play past the target tile.
  - **Hard Mode (`3`):** 5-second countdown timer that executes a random valid move if the player does not act in time.
- **Deep Undo History (`U`):** Reverts to prior board states using a `std::deque<GameSnapshot>` history (capped at 100,001 snapshots) while preserving the session best score.
- **Grid Mechanics:** Deterministic $O(N \times M)$ shifting and merging supporting both square and non-square grids.
- **Qt 6 GUI & Animations:** Programmatically constructed Qt Widgets layout (`420×420` grid, `QPropertyAnimation` slide/pop/shake effects), styled for browser viewports with `src/style.css`.
- **Automated Web Deployment:** GitHub Actions workflow (`.github/workflows/deploy-2048.yml`) cross-compiles the project with Qt 6.6.1 WASM + Emscripten 3.1.37 and deploys to GitHub Pages.

---

## How It Works & Design Decisions

- **Decoupled Engine (`src/gameengine.h`, `src/gameengine.cpp`):** `GameEngine` has zero Qt dependencies. It represents the board as `std::vector<std::vector<Tile>>`, stores undo snapshots in `std::deque<GameSnapshot>`, and emits `TileMove` records for UI slide/merge animations.
- **Canonical Directional Normalization:** Inside `GameEngine::move(Direction)`, a coordinate-transform lambda maps `Down` (row flip), `Left` (transpose), and `Right` (transpose + column reversal) onto the canonical `Direction::Up` axis so all four directions share one compaction and merge pass.
- **Input Handling & Browser Focus (`src/mainwindow.cpp`, `.github/workflows/deploy-2048.yml`):** `MainWindow` handles `WASD`/arrow keys, `U` (undo), `R` (restart), and `1`/`2`/`3` (mode switching) in `keyPressEvent()`, queues up to one pending move during slide animations, and reclaims focus on mouse clicks; the GitHub Pages deployment also injects a canvas focus-forwarding script for browser keyboard reliability.

---

## Known Limitations

- The Qt desktop window uses a fixed `420×420` board (`4×4` UI layout in `MainWindow`), even though `GameEngine` itself supports arbitrary $N \times M$ dimensions.
- Best score is kept in memory for the current session and resets on page reload or restart of the executable.
- Local WebAssembly builds require both host and `wasm_singlethread` Qt 6 kits matching the Emscripten SDK version (`3.1.37` for Qt `6.6.1`).

---

## Project Structure

```text
01-2048-webassembly-game/
├── CMakeLists.txt           # CMake build configuration (Native Qt 6 & Emscripten WASM)
├── Makefile                 # Qt-free C++17 unit test build target (`make test`)
├── src/
│   ├── main.cpp             # Application entry point
│   ├── gameengine.h         # Core 2048 state machine & snapshot history interface
│   ├── gameengine.cpp       # Coordinate normalization, tile merging, and RNG implementation
│   ├── mainwindow.h         # Qt 6 GUI window and widget declarations
│   ├── mainwindow.cpp       # Programmatic UI layout, animations, keyboard input, and Hard Mode timers
│   └── style.css            # Mobile/desktop WebAssembly page stylesheet
├── tests/
│   └── test_engine.cpp      # Dependency-free C++17 engine tests (372 checks)
├── report.pdf               # Technical documentation and architecture report
├── report.tex               # LaTeX source for the technical report
├── LICENSE                  # MIT License
└── README.md                # Project documentation
```

---

## Building from Source

```bash
git clone https://github.com/yigitsarpavci/cross-platform-game-lab.git
cd cross-platform-game-lab/01-2048-webassembly-game

# Native Desktop Build (requires Qt 6 & CMake)
mkdir build && cd build
cmake ..
cmake --build .
./2048

# WebAssembly Build (requires Emscripten SDK + Qt 6 WASM and host kits; see ../.github/workflows/deploy-2048.yml)
$QT_WASM_PATH/bin/qt-cmake -B build-wasm -DQT_HOST_PATH=$QT_HOST_PATH -DCMAKE_BUILD_TYPE=Release
cmake --build build-wasm
python3 -m http.server 8080 --directory build-wasm
```

---

## Testing

Run the Qt-free C++17 engine test suite (372 checks; requires only a C++17 compiler such as `g++` or `clang++`):

```bash
make test
```

---

## Documentation

Technical architecture notes and implementation details are available in the [Project Report (PDF)](./report.pdf).

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Related Projects

Part of the **[Cross-Platform & WebAssembly Game Lab](../README.md)** suite:
- **[02-react-native-minesweeper](../02-react-native-minesweeper)**: Cross-platform mobile Minesweeper built with React Native, Expo, and TypeScript featuring iterative BFS flood-fill and synthesized `.wav` audio.

---

*Developed by Yiğit Sarp Avcı and Doğukan Süngü*
