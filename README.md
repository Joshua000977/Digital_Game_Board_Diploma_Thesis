# Digital Game Board

We built a physical board for chess, checkers, and tic-tac-toe as our HTL diploma project. You play with real pieces, and the board detects when you pick one up or put it down. LEDs under the squares give you feedback as you play.

One reason we wanted to build it was to make chess easier to learn. When you pick up a piece, the board highlights the squares it can legally move to. If you’re still learning how a knight moves, for example, you can pick it up and see your options right there on the board.

![Digital Game Board with chess pieces and illuminated squares](images/board_angled.jpeg)

![The board highlights a knight's legal moves](images/gameplay_showPath.jpeg)

## How the board works

Each piece has a small magnet in its base. Under the board is an 8×8 grid of Hall-effect sensors, one per square. The sensors tell the ESP32 which squares are occupied. When a piece is lifted or placed, the firmware can see which square changed.

The sensors detect the magnets, while the firmware keeps track of which piece is on each square. In chess, for example, the firmware can tell that the piece you just lifted was a knight because it already knew what was on that square. It then uses the current position and the chess rules to decide which squares to light up.

All three games use the same sensors and LEDs. The firmware runs on an ESP32 and was written in C++ using Arduino and PlatformIO. A mobile app connects to the board over Bluetooth Low Energy (BLE).

![Top-down view of the board](images/board_topdow.jpeg)

## What I worked on

I wrote the ESP32 firmware and the chess logic. A big part of my work was connecting the physical moves to what the game was doing in software. I had to take a change from the sensor grid, work out what it meant for the current game, and update the LEDs so the player could see the result.

I also worked on the BLE connection between the board and the app, helped integrate and test the hardware, and designed and 3D-printed mechanical parts.

## Piece design

We 3D-printed the chess pieces with space for a magnet in the base. The cross-section of the pawn below shows where the magnet sits, close to the sensor under the square.

![3D model of a pawn](images/pawn_rendering.jpg)

![Cross-section of the pawn showing the magnet slot](images/pawn_cut.jpg)

## Team

- **Stefan Frank** — Hardware
- **Michael Schediwy** — Mobile app and checkers logic
- **Joshua Elias Tidl** — Firmware, chess logic, and 3D design

The source code is private.
