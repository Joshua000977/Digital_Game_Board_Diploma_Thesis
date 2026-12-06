# Digital Game Board

We built a physical board for chess, checkers, and tic-tac-toe as our HTL
diploma project. You play with real pieces, and the board detects where
they are and uses LEDs under the squares to give feedback during the game.
This helps beginners learn as they play by showing them where a piece can
legally move in chess.

![Digital Game Board with chess pieces and illuminated squares](images/board_angled.jpeg)

## What it’s like to play

In chess, you can pick up a piece and see where it can legally move.
For example, picking up a knight lights up its available destination
squares. You can make your move directly on the board and see the feedback
where you’re already looking.

![The board highlights a knight's legal moves](images/gameplay_showPath.jpeg)

## How we built it

The board has an 8×8 grid of Hall-effect sensors. Each piece has a magnet
in its base, so the sensor under a square can tell whether a piece is
sitting on it. That gives the firmware a way to detect when a piece is
lifted or placed.

An ESP32 reads the sensors, runs the game logic, and updates the LEDs.
We wrote the firmware in C++ using the Arduino framework and PlatformIO.
The games share the same board hardware, with separate rules for each
game. A mobile app connects to the ESP32 over Bluetooth Low Energy (BLE).

![Top-down view of the board](images/board_topdow.jpeg)

## What I worked on

I developed the ESP32 firmware and worked on how the sensor readings, game
logic, and LED feedback fit together. I was responsible for the chess logic,
including working out which moves are legal from the current board position
and passing those moves to the LED display.

I also worked on the BLE communication between the board and the app,
designed and 3D-printed mechanical parts, and helped integrate and test
the hardware.

## Piece design

The chess pieces were designed in 3D and printed for the board. The
cross-section below shows the space in the base for the magnet that the
sensor detects.

![3D model of a pawn](images/pawn_rendering.jpg)

![Cross-section of the pawn showing where the magnet sits](images/pawn_cut.jpg)

## Team

- **Stefan Frank** — Hardware
- **Michael Schediwy** — Mobile app and checkers logic
- **Joshua Elias Tidl** — Firmware, chess logic, and 3D design

This repository showcases our HTL diploma project. The source code is private.
