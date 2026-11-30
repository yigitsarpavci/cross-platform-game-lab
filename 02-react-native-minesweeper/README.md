# React Native Minesweeper

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![React Native](https://img.shields.io/badge/Mobile-React%20Native%20%7C%20Expo-61DAFB?logo=react&logoColor=black)](#code-structure-overview)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?logo=typescript&logoColor=white)](#code-structure-overview)

A cross-platform implementation of **Minesweeper** built with **React Native**, **Expo**, and **TypeScript**. It separates pure TypeScript board logic (iterative BFS flood-fill, safe first dig, chording) from React Native UI state (`useReducer`), and includes light/dark themes, haptic feedback, and `.wav` sound effects.

---

## Features & Mechanics

### Core Gameplay
- **Two Screens:** Home Screen (`/`) with three difficulty presets (Beginner `9×9` / 10 mines, Intermediate `12×12` / 20 mines, Expert `16×16` / 40 mines) and Game Screen (`/game`). Settings are presented as an in-app overlay on the Home Screen.
- **Dig & Flag Modes:** Supports toggling between `Dig` and `Flag` modes via a bottom toggle, plus long-press on hidden/flagged cells (and right-click on web) to toggle flags directly.
- **Flag Safety:** Flagged squares cannot be dug until unflagged; total flags are capped at the board's mine count.
- **Safe First Click:** Mines are placed after the first dig, protecting the clicked cell and its up to 8 neighbors so the opening move always reveals a `0`-adjacent cell.
- **Iterative Flood-Fill:** Uses an iterative Breadth-First Search (BFS) queue to reveal connected empty regions without hitting JavaScript call-stack limits.
- **Chording:** Tapping (or long-pressing) an already revealed numbered cell auto-digs its hidden neighbors when the adjacent flag count matches the cell's number.
- **Win & Loss Conditions:** Revealing all safe cells wins (and auto-flags remaining mines); revealing a mine ends the game and reveals all hidden mines.

### Additional UI & Sensory Features
- **Light & Dark Themes:** `expo-linear-gradient` backgrounds, `expo-blur` overlays, and persisted theme/sound preferences via `AsyncStorage` (`@minesweeper_prefs`).
- **Sound Effects:** Five `.wav` sound effects (`dig.wav`, `flag.wav`, `chord.wav`, `bomb.wav`, `win.wav`) played through `expo-audio` on native platforms and the Web Audio API on web.
- **Animations & Haptics:** Reanimated cell/overlay transitions, win confetti (100 particles) and loss spark (80 particles) emitters, and `expo-haptics` feedback on native devices.

---

## Setup and Run Instructions

### Prerequisites
- Node.js (>= 18.x; CI runs on Node 20)
- npm

### Installation
1. Clone the repository and navigate into the project directory:
   ```bash
   git clone https://github.com/yigitsarpavci/cross-platform-game-lab.git
   cd cross-platform-game-lab/02-react-native-minesweeper
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

### Running Locally
1. Start the Expo development server:
   ```bash
   npx expo start -c
   ```
2. Open the app:
   - **iOS:** Press `i` to open in the iOS Simulator.
   - **Android:** Press `a` to open in the Android Emulator.
   - **Web:** Press `w` to run in your local web browser.

---

## Testing

The pure TypeScript engine is tested with Vitest (14 tests; coverage thresholds set at 90% lines/statements/functions and 80% branches in `vitest.config.mts`):

```bash
npm run typecheck
npm test
npm run test:coverage
```

---

## Code Structure Overview

The project separates pure TypeScript game logic from React Native UI components:

- **`src/features/minesweeper/logic/minesweeper.ts`**: Pure TypeScript game engine decoupled from React. Handles board initialization, mine placement, iterative BFS flood-fill, flagging, chording, and win/loss evaluation.
- **`src/features/minesweeper/logic/__tests__/minesweeper.test.ts`**: Vitest unit test suite (14 tests, including a `300×300` flood-fill stress test).
- **`src/features/minesweeper/hooks/useMinesweeperGame.ts`**: State management hook using `useReducer` to bridge pure engine functions to React components.
- **`src/hooks/useSoundEffects.ts`**: Cross-platform audio hook using `expo-audio` on native and the Web Audio API on web.
- **`src/theme/PreferencesContext.tsx`**: Context provider persisting theme (`light`/`dark`/`system`) and sound preferences in `AsyncStorage`.
- **`src/app/`**: Expo Router screens (`_layout.tsx`, `index.tsx` for Home, `game.tsx` for Game).
- **`src/components/`**: UI components (`Cell`, `Board`, `GameHeader`, `ModeToggle`, `StatusBanner`, `FloatingOrb`, `ParticleEmitter`).

---

## Design Decisions & Challenges Solved

### 1. Pure Reducer-Driven Logic
All board transitions live in pure functions (`createInitialState`, `digCell`, `toggleFlag`, `chordCell`) invoked from a `useReducer` hook handling explicit actions (`START_GAME`, `RESET_GAME`, `PRESS_CELL`, `TOGGLE_FLAG`, `CHORD_CELL`, `TOGGLE_MODE`, `SET_MODE`). This makes the engine unit-testable in Node without mounting React Native components and avoids stale closures during rapid tapping.

### 2. Iterative BFS Flood-Fill
Recursive flood-fill can overflow the JavaScript call stack on large empty boards. `minesweeper.ts` uses an iterative BFS with a head index (`queueIndex++`, avoiding $O(n)$ `Array.shift()`) and marks each cell `'revealed'` before pushing it to the queue so no cell is enqueued twice.

### 3. Unconditional Settings Overlay
Using React Native's `<Modal>` abruptly unmounted the settings view and cut off `react-native-reanimated` exit animations. The Home Screen keeps an unconditional `Animated.View` overlay driven by `useSharedValue` opacity/scale/translateY with `pointerEvents={showSettings ? 'auto' : 'none'}` so open and close animations finish cleanly.

### 4. Drift-Free Elapsed Timer & Accessibility
Instead of incrementing a counter inside `setInterval`, `GameHeader.tsx` computes elapsed seconds from `Date.now() - startTimeRef.current` (polled every 250 ms, capped at 999 s) so OS backgrounding does not cause timer drift. `Cell.tsx` sets `accessibilityRole`, `accessibilityLabel`, and `accessibilityState` describing each cell's hidden, flagged, or revealed adjacent-mine status.

### 5. Cross-Platform Audio & Particle Effects
`useSoundEffects.ts` plays five `.wav` assets (`dig`, `flag`, `chord`, `bomb`, `win` — synthesized 44.1 kHz 16-bit PCM) via the Web Audio API on web (avoiding browser media-key interference) and `expo-audio` on native. Win and loss states trigger `ParticleEmitter` with 100 confetti particles on win and 80 spark particles on loss animated with Reanimated.

---

## Known Limitations

- **Large Board Layout:** While the BFS engine handles a `300×300` grid in tests ($O(V)$ time and memory), the UI renders all cells as mapped flex views without list virtualization, so very large boards (e.g., `50×50`) are constrained by screen space and React Native layout overhead.
- **No Pinch-to-Zoom:** Expert mode (`16×16`) has small tap targets on compact phone screens.
- **Android Navigation Bar Overlap:** On some Android devices, the bottom `Restart` / `Home` buttons can sit close to or overlap system navigation controls.
- **Hardcoded Cell Colors:** `Cell.tsx` defines color palettes inline based on `isDark` rather than reading from `PreferencesContext` theme tokens.
- **Audio Edge Cases:** Rapid taps can occasionally cause sound playback overlap or missed triggers on native audio players, and tapping a cell in `Flag` mode currently triggers the dig sound effect.

---

## Future Improvements

- Optional win condition when all mines are flagged accurately.
- Safe-area bottom padding adjustments for Android gesture/navigation bars.
- Move `Cell.tsx` colors into shared theme tokens in `src/theme/colors.ts`.
- Improve audio playback consistency across rapid interactions.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Related Projects

Part of the **[Cross-Platform & WebAssembly Game Lab](../README.md)** suite:
- **[01-2048-webassembly-game](../01-2048-webassembly-game)**: Cross-platform C++17 & Qt 6 implementation of 2048 compiled to WebAssembly via Emscripten ([Live Demo](https://yigitsarpavci.github.io/cross-platform-game-lab/)).

---

*Developed by Yiğit Sarp Avcı*
