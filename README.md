# Digital Game Board

We built a board for chess, checkers, and tic-tac-toe as our HTL diploma project. You play with real pieces, and the squares light up to help you during the game.

![Digital Game Board with chess pieces and illuminated squares](images/board_angled.jpeg)

## Learning to play

Pick up a knight and the board lights up the squares it can legally move to. If you’re learning chess, you can see your options right on the board while you play.

![The board highlights a knight's legal moves](images/gameplay_showPath.jpeg)

## How the board works

Each piece has a magnet in its base. An 8×8 grid of Hall-effect sensors lets the ESP32 detect when a piece is lifted or placed. The ESP32 tracks the game, applies the rules, and controls the LEDs under the squares.

All three games run on the same board. We wrote the firmware in C++ with Arduino and PlatformIO, and the mobile app connects over Bluetooth Low Energy (BLE).

![Top-down view of the board](images/board_topdow.jpeg)

## My part of the project

I wrote the ESP32 firmware and the chess logic. For chess, I took the current board position, worked out which moves were legal, and used that to decide which squares to light up. I also worked on the BLE connection to the app and helped test the firmware with the board hardware.

I designed and 3D-printed parts for the board. The pawn cross-section below shows where the magnet fits into the base.

![3D model of a pawn](images/pawn_rendering.jpg)

![Cross-section of the pawn showing where the magnet sits](images/pawn_cut.jpg)

## Team

- **Stefan Frank** — Hardware
- **Michael Schediwy** — Mobile app and checkers logic
- **Joshua Elias Tidl** — Firmware, chess logic, and 3D design

The source code is private.
