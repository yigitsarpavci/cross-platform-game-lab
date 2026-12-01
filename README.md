# Cross-Platform & WebAssembly Game Lab

[![CI](https://github.com/yigitsarpavci/cross-platform-game-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/yigitsarpavci/cross-platform-game-lab/actions/workflows/ci.yml)
[![Security: CodeQL](https://img.shields.io/badge/security-CodeQL%20%7C%20Dependabot-success?logo=github)](https://github.com/yigitsarpavci/cross-platform-game-lab/security)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Two games built for different targets: a C++17/Qt 6 2048 whose engine is compiled to WebAssembly with Emscripten ([play it in the browser](https://yigitsarpavci.github.io/cross-platform-game-lab/)), and a React Native / Expo Minesweeper with an iterative BFS flood fill (no recursion, so large boards cannot overflow the call stack) and haptic feedback. The 2048 engine has 372 Qt-free test checks and undo history; Minesweeper has 14 engine tests, and CI also bundles it with `expo export`.

---

## Quick Start

Play the 2048 build in the browser: **https://yigitsarpavci.github.io/cross-platform-game-lab/**

```bash
make -C 01-2048-webassembly-game test                      # C++17 engine tests (no Qt needed)
cd 02-react-native-minesweeper && npm ci && npm test       # Minesweeper engine tests
```

---

## Screenshots

![Tour](docs/screenshots/tour.gif)

| | |
|---|---|
| ![2048 (C++ to WebAssembly): start](docs/screenshots/2048_start.jpg) | ![2048: mid-game, score 472](docs/screenshots/2048_play.jpg) |
| *2048 (C++ to WebAssembly): start* | *2048: mid-game, score 472* |
| ![Minesweeper (React Native): difficulty select](docs/screenshots/ms_home.jpg) | ![Minesweeper: opened board with flood-fill](docs/screenshots/ms_play.jpg) |
| *Minesweeper (React Native): difficulty select* | *Minesweeper: opened board with flood-fill* |

---

## Lab Modules Overview

| Module | Core Stack | Execution Target | Architectural & Algorithmic Highlights |
|---|---|---|---|
| **[01. 2048 WebAssembly Game](./01-2048-webassembly-game)** · [Live Demo](https://yigitsarpavci.github.io/cross-platform-game-lab/) | `C++17`, `Qt 6`, `Emscripten`, `CMake` | Browser (WASM Canvas) & Native Desktop | Canonical directional coordinate transform, snapshot undo history (`std::deque<GameSnapshot>`), input queuing & WASM canvas focus handling. |
| **[02. React Native Minesweeper](./02-react-native-minesweeper)** | `React Native`, `Expo`, `TypeScript` | iOS, Android & Mobile Web | Non-recursive iterative BFS flood-fill, pure reducer state architecture (`useReducer`), safe first-click, synthesized `.wav` audio, Expo haptics. |

---

## Architectural Deep Dive

### 1. 2048 WebAssembly Engine (`01-2048-webassembly-game`)
- **WebAssembly Compilation Pipeline:** Built in C++17 with Qt 6 Widgets and cross-compiled to WebAssembly via Emscripten and CMake (`qt-cmake`), sharing the same `GameEngine` and `MainWindow` code between native desktop and browser builds.
- **Canonical Directional Normalization:** `GameEngine::move(Direction)` transforms grid coordinates to a single canonical axis (`Direction::Up`) via row flips and transposes (`Down`, `Left`, `Right`) so shifting, merging, and animation metadata run through one code path.
- **Deep Undo History:** Uses `std::deque<GameSnapshot>` (`m_history`, capped at 100,001 snapshots) storing grid snapshots, score, and next tile ID on every valid move, with amortized $O(1)$ deque push/pop and $O(N \times M)$ grid copy per snapshot.
- **CI/CD Deployment:** Automated GitHub Actions workflow (`.github/workflows/deploy-2048.yml`) compiles the Qt 6 / C++17 sources with Emscripten and deploys static artifacts to GitHub Pages.

### 2. React Native Minesweeper (`02-react-native-minesweeper`)
- **Non-Recursive Iterative BFS Flood-Fill:** Uses an iterative Breadth-First Search with a head-index queue (`queueIndex++`, avoiding `Array.shift()`) that marks cells revealed on enqueue, avoiding JavaScript call-stack overflows on large open boards in $O(V)$ time and $O(V)$ memory.
- **Pure Reducer State Architecture:** Manages game state through an immutable reducer (`useReducer` in `useMinesweeperGame.ts`), decoupling touch interactions (digging, flagging, chording) from board evaluation and timer side effects.
- **Guaranteed Safe First-Click:** Places mines dynamically on the first dig, protecting the clicked cell and its up to 8 neighbors so the opening cell always has `0` adjacent mines.
- **Audio & Haptics:** Plays five `.wav` sound effects (`expo-audio` on native, Web Audio API on web) paired with Expo haptic feedback for reveals, flags, chording, and win/loss states.

---

## Scope & Limitations

- The 2048 native build requires Qt 6 (`Qt6::Widgets`); building the WebAssembly target locally requires both host and `wasm_singlethread` Qt 6 kits plus the matching Emscripten SDK (`3.1.37` in CI).
- Minesweeper renders board cells via mapped React Native views without virtualization or pinch-to-zoom, so very large custom boards are constrained by mobile layout size rather than engine BFS performance.

---

## Build & Run Instructions

### 1. 2048 WebAssembly Engine
```bash
cd 01-2048-webassembly-game

# Local Native Desktop Build (requires Qt 6 & CMake)
mkdir build && cd build
cmake ..
cmake --build .
./2048

# WebAssembly Build (requires Emscripten SDK + Qt 6 WASM and host kits; see .github/workflows/deploy-2048.yml)
$QT_WASM_PATH/bin/qt-cmake -B build-wasm -DQT_HOST_PATH=$QT_HOST_PATH -DCMAKE_BUILD_TYPE=Release
cmake --build build-wasm
python3 -m http.server 8080 --directory build-wasm
```

### 2. React Native Minesweeper
```bash
cd 02-react-native-minesweeper

# Install dependencies
npm install

# Start development server
npx expo start
```

---

## Testing

| Module | Command | What is covered |
| :--- | :--- | :--- |
| 01 2048 engine | `make test` (in `01-2048-webassembly-game`, needs only a C++17 compiler) | Slides and merges in all four directions (each tile merges at most once per move), no-op moves, spawn rules, deep undo history, win/game-over detection, non-square grids, animation metadata (372 checks) |
| 02 Minesweeper engine | `npm run test:coverage` (in `02-react-native-minesweeper`; 100% of engine lines, gate at 90%) | Safe first dig, mine placement, precomputed counts, iterative BFS flood-fill (300x300 board without stack overflow), flags, chording, win/loss states (14 tests) |

Both run in GitHub Actions on every push. The 2048 WebAssembly demo is built and deployed to GitHub Pages by `.github/workflows/deploy-2048.yml`.

## License

This repository is licensed under the [MIT License](LICENSE).

---

## Author

**Yiğit Sarp Avcı**  
Computer Engineering Student @ Boğaziçi University  
[GitHub Profile](https://github.com/yigitsarpavci) · [LinkedIn](https://www.linkedin.com/in/yigitsarpavci)
